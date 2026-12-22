---
title: Scientific Calculator (Part 3)
---

# Variables

The parser gives us a tree. Some of its leaves are numbers and constants, but others are `Node::Variable` nodes: names such as `x` or `b` whose values may not be known yet. Before the program can evaluate or solve an expression, it needs to know:

1. **Which distinct variables does this expression use?**
2. **What value, if any, has the user assigned to each one?**

Both questions are handled in `variables.rs` by one structure: `VariableValues`.

|Structure|Purpose|Each entry holds|
|---|---|---|
|`VariableValues`|The distinct variables in an expression and their current bindings|`(hash, Option<f64>)`|

A variable is identified by its FNV-1a `hash` (see Part 1), not by storing its name as text. The parser's `Node::Variable` still carries source offsets, but this module no longer stores those offsets. When the program needs to display a variable name, it must obtain the relevant source information from the expression/parser context.

```rust
use crate::parser::Node;
pub const VARIABLE_LIMIT: usize = 64;
```

`VARIABLE_LIMIT` is the maximum number of distinct variables that can be stored. `VariableValues` uses it as a fixed capacity.

## VariableValues

```rust
pub struct VariableValues {
    entries: [(u64, Option<f64>); VARIABLE_LIMIT],
    len: usize,
}
```

This is a small map from a hash to an optional value. Instead of a `HashMap`, it is a plain **inline array** with a length counter:

- Only the first `len` slots are in use. The remaining slots are not read.
- The array lives inside the struct, so the structure itself does not allocate heap memory.
- Each entry's `Option<f64>` represents whether the variable is bound: `Some(number)` means it has a value, while `None` means it is unbound.
- With at most 64 entries, a linear scan over a contiguous array is a simple fit for this calculator.

```rust
impl Default for VariableValues {
    fn default() -> Self {
        Self::new()
    }
}

impl VariableValues {
    pub fn new() -> Self {
        VariableValues {
            entries: [(0u64, None); VARIABLE_LIMIT],
            len: 0,
        }
    }
}
```

`new()` fills the array with `(0, None)` placeholders and sets `len` to 0. The placeholders are not visible to the methods because they only inspect `entries[..len]`. The `Default` implementation simply calls `new()`.

### `set()`

```rust
#[inline]
pub fn set(&mut self, hash: u64, value: Option<f64>) -> Result<(), String> {
    if let Some(entry) = self.entries[..self.len]
        .iter_mut()
        .find(|(h, _)| *h == hash)
    {
        entry.1 = value;
        return Ok(());
    }

    if self.len >= VARIABLE_LIMIT {
        return Err(variable_limit_reached_err());
    }

    self.entries[self.len] = (hash, value);
    self.len += 1;
    Ok(())
}
```

`set()` is an **insert or update** operation:

1. Search the filled portion of the array for `hash`. If it is already present, replace its `Option<f64>` and return.
2. If it is not present and the array is full, return an error.
3. Otherwise, append the new `(hash, value)` entry and increment `len`.

The update check happens before the capacity check. Therefore, even when all 64 slots are occupied, an existing variable can still be bound, unbound, or assigned a different value. Only a new variable is rejected.

The `value` parameter is an `Option<f64>`:

- `Some(2.5)` records a bound variable with value `2.5`.
- `None` records the variable but leaves it unbound.

```rust
#[cold]
#[inline(never)]
fn variable_limit_reached_err() -> String {
    format!("Variable limit ({VARIABLE_LIMIT}) reached. Type 'clear'.")
}
```

The error directs the user to the `clear` command, which empties the bank by resetting its length.

### `get()`

```rust
#[inline]
pub fn get(&self, hash: u64) -> Option<f64> {
    self.entries[..self.len]
        .iter()
        .find(|(h, _)| *h == hash)
        .and_then(|(_, v)| *v)
}
```

`get()` returns the numeric value when the hash is present and bound. It returns `None` when the hash is absent **or** when the hash is present but explicitly unbound.

That distinction is important: `get()` is a value lookup, not a membership test. To enumerate variables that are present but unbound, use `unbound()`.

### `clear()`

```rust
#[inline]
pub fn clear(&mut self) {
    self.len = 0;
}
```

`clear()` does not zero the array. It resets `len`, making every old entry invisible. Future calls to `set()` overwrite slots as new entries are added. This is the same reuse strategy as `Vec::clear()`: forget the contents while keeping the storage.

### `unbound()`

```rust
#[inline]
pub fn unbound(&self) -> impl Iterator<Item = u64> + '_ {
    self.entries[..self.len]
        .iter()
        .filter(|(_, v)| v.is_none())
        .map(|(h, _)| *h)
}
```

`unbound()` returns an iterator over the hashes whose values are `None`. It preserves insertion order and only considers entries inside the filled portion of the array.

```rust
let mut values = VariableValues::new();
values.set(1, Some(2.0))?;
values.set(2, None)?;

let unbound: Vec<u64> = values.unbound().collect();
assert_eq!(unbound, vec![2]);
```

This lets later code find the variables that still need values without confusing them with variables that already have a numeric binding.

### `iter()`, `len()`, and `is_empty()`

```rust
#[inline]
pub fn iter(&self) -> std::slice::Iter<'_, (u64, Option<f64>)> {
    self.entries[..self.len].iter()
}

#[inline]
pub fn len(&self) -> usize {
    self.len
}

#[inline]
pub fn is_empty(&self) -> bool {
    self.len == 0
}
```

These are read-only helpers:

|Method|What it does|
|---|---|
|`iter()`|Iterates over `(hash, Option<f64>)` entries in insertion order|
|`len()`|Returns the number of distinct entries|
|`is_empty()`|Returns `true` when there are no entries|
|`unbound()`|Iterates over hashes whose values are `None`|

`iter()` only exposes `entries[..len]`, so unused array slots are never visible.

## Collecting the variables

`collect_variables()` walks the parsed expression tree and builds a new `VariableValues` containing only the distinct variables that occur in that expression. It also looks up each variable in an existing bank so the returned entries carry the user's current bindings.

```rust
pub fn collect_variables(
    arena: &[Node],
    root: u32,
    bank: &VariableValues,
) -> Result<VariableValues, String> {
    let mut out = VariableValues::new();
    visit(arena, root, bank, &mut out)?;
    Ok(out)
}
```

The function takes three arguments:

- `arena` and `root` identify the parsed expression tree.
- `bank` is the user's current variable bank.
- The returned `VariableValues` contains the variables found in the expression, each paired with the value looked up in `bank`.

It returns a `Result` because collecting more than `VARIABLE_LIMIT` distinct variables causes `set()` to return the variable-limit error. That error is propagated by `?`.

### The tree walk

```rust
fn visit(
    arena: &[Node],
    idx: u32,
    bank: &VariableValues,
    out: &mut VariableValues,
) -> Result<(), String> {
    match &arena[idx as usize] {
        Node::Variable(_, _, hash) => out.set(*hash, bank.get(*hash))?,
        Node::Number(_) | Node::Constant(_) => {}
        // Every one-child node recursively visits its child.
        // Every two-child node recursively visits its left and right children.
    }
    Ok(())
}
```

The actual `match` lists every one-child and two-child `Node` variant explicitly. Its arms fall into three groups:

|Arm|Nodes|Action|
|---|---|---|
|Variable|`Variable`|Add its hash and the current bank lookup to `out`|
|Leaf|`Number`, `Constant`|Do nothing|
|One child|`Neg`, `Sin`, `Cos`, `Tan`, the other functions, `Factorial`, `Deg`, `Rad`|Visit the child|
|Two children|`Add`, `Sub`, `Mul`, `Div`, `Pow`, `LogBase`, `Root`, `Equation`|Visit the left child, then the right child|

For a variable node, `bank.get(*hash)` supplies either `Some(value)` or `None`. Passing that result to `out.set()` means the collected structure records both bound and unbound variables.

The recursive calls use `?`, so a capacity error from any descendant immediately propagates to `collect_variables()`.

The `match` has no catch-all arm. Every `Node` variant is listed, so if a new variant is added to the parser, this function will not compile until that variant is handled. This prevents a new node from silently hiding variables inside its children.

Because the left child is visited before the right child, entries are collected in the order their first occurrences are encountered in the expression. `set()` updates an existing hash instead of appending a duplicate, so each distinct variable appears once and keeps its original insertion position.

### The `log_` subscript

Subscripts need no special case. The parser represents the base of `log_b(k)` as a normal subtree in the same arena, as the first child of `LogBase`. The tree walk follows that child just like any other child.

```rust
#[test]
fn test_collect_variables() {
    let src = "log_b(k)";
    let mut tokens = Vec::new();
    let mut arena = Vec::new();
    let vars = VariableValues::new();

    Tokenizer::new(src).tokenize(&mut tokens).unwrap();
    let root = Parser::new(&tokens, src).parse(&mut arena).unwrap();

    let variables = collect_variables(&arena, root, &vars).unwrap();
    let mut iter = variables.iter();
    let &(h0, v0) = iter.next().unwrap();
    let &(h1, v1) = iter.next().unwrap();

    assert_eq!(variables.len(), 2);
    assert_eq!(v0, None);
    assert_eq!(v1, None);
    assert_eq!(h0, keyword_hash("b".as_bytes()));
    assert_eq!(h1, keyword_hash("k".as_bytes()));
}
```

The test confirms that the two variables are collected in the order `b`, then `k`. Since the input bank is empty, both collected values are `None`.

The arena for `log_b(k)` has the following shape:

|Index|Node|
|---|---|
|0|`Variable(4, 5, hash("b"))`|
|1|`Variable(6, 7, hash("k"))`|
|2|`LogBase(0, 1)`|

The walk reaches `LogBase(0, 1)`, visits child 0, then child 1. The `log_b` construct itself is not collected as a variable: the parser represents it as a `LogBase` node, while `b` is the variable used as its base.

## Putting it together

Take the expression:

```txt
x^2 + y*x + log_b(x)
```

The tree walk encounters these variable leaves from left to right:

|Leaf visited|Name|First time?|Effect|
|---|---|---|---|
|1st|`x`|yes|Append `x`|
|2nd|`y`|yes|Append `y`|
|3rd|`x`|no|Update the existing `x` entry|
|4th|`b`|yes|Append `b`|
|5th|`x`|no|Update the existing `x` entry|

The result contains three entries in the order `x`, `y`, `b`. Suppose the user's bank contains `x = 2` and `y = 3`, while `b` has no value:

```rust
let mut bank = VariableValues::new();
bank.set(keyword_hash(b"x"), Some(2.0))?;
bank.set(keyword_hash(b"y"), Some(3.0))?;

let variables = collect_variables(&arena, root, &bank)?;
```

The collected entries are conceptually:

|Variable|Collected value|
|---|---|
|`x`|`Some(2.0)`|
|`y`|`Some(3.0)`|
|`b`|`None`|

The unbound variables can then be obtained directly:

```rust
let unbound: Vec<u64> = variables.unbound().collect();
// Contains the hash for `b`.
```

If `unbound()` yields no hashes, every variable in the expression has a value. If it yields one or more hashes, those variables still need values before ordinary evaluation can proceed.

Notice that `collect_variables()` creates a separate result. It does not modify the user's `bank`, and variables in the bank that do not occur in the expression are not copied into the result.

## Things to know

- **Hashes, not names.** Entries are keyed by `u64` hashes, so they inherit the extremely unlikely collision risk from Part 1. Names are case-sensitive, so `x` and `X` are different variables.
- **Optional values.** `Some(f64)` means bound; `None` means unbound. `get()` returns `None` both for an absent hash and for a stored-but-unbound hash. Use `unbound()` when you need to enumerate stored unbound variables.
- **Linear scans.** `set()` and `get()` scan at most 64 entries, so their O(n) lookup cost is small for this calculator.
- **Fixed capacity.** The entries are stored inline in the struct. No heap allocation is needed for the storage itself. A 64-entry array of `(u64, Option<f64>)` has a fixed size determined by Rust's layout for those types.
- **Capacity errors.** A 65th distinct variable cannot be added. `set()` returns an error, and `collect_variables()` propagates that error instead of silently dropping the variable.
- **First-occurrence order.** The recursive walk visits left children before right children. Repeated hashes update their existing entry, so the output remains in the order of each variable's first occurrence.
- **Recursive traversal.** `visit()` recurses through the expression tree. A sufficiently deep tree can therefore consume stack space proportional to its depth.

## Summary

- `VariableValues` is a fixed-capacity inline array mapping variable hashes to `Option<f64>`.
- `Some(value)` represents a bound variable; `None` represents an unbound variable.
- `set()` inserts a new hash or updates an existing entry. Existing entries can still be updated when the array is full.
- `get()` returns a numeric value for a bound variable and `None` for either an absent or unbound hash.
- `unbound()` iterates over the hashes of stored variables whose values are `None`; `iter()`, `len()`, and `is_empty()` provide read-only access to the collection.
- `collect_variables()` walks the expression tree, gathers each distinct variable once, and copies its current binding from the supplied bank. It returns an error if the expression contains more than `VARIABLE_LIMIT` distinct variables.
- Subscripts such as the `b` in `log_b(k)` are collected through the ordinary `LogBase` tree structure.

In Part 4, we look at evaluation, which takes the tree from Part 2 and the variable bindings from this part and computes a number.
