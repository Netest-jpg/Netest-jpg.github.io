---
title: Scientific Calculator (Part 2)
---

# Parser:

The lexer gave us a list of tokens. That list says what the pieces of the input are, but not how they relate to each other. In `2 + 3 * 4`, the multiplication has to happen first, and nothing in the token list says so.

The **parser** works out that structure. It reads the tokens and builds a tree, where each node is an operation and its children are the operands:

```txt
2 + 3 * 4

      Add
     /   \
    2    Mul
        /   \
       3     4
```

Expression uses a **Pratt parser** (also known as top-down operator precedence parsing). Operators such as `+` and `-` are given a **binding power**, which describes how tightly they hold onto their operands. It has two sides: **LBP** (left binding power), how strongly an operator grabs what's on its left, and **RBP** (right binding power), how strongly it holds what's on its right. Tokens that can't continue an expression, such as numbers and `)`, get 0. A small recursive function then uses these values to shape the tree.

A tree is made of nodes. Each node in the tree is one of several kinds, called **variants**, which represent either a value or an operation.

## Node Variants:

```rust
#[derive(Clone, Debug, PartialEq)]
pub enum Node {
    Number(f64),
    Constant(f64),
    Variable(u32, u32, u64),

    Neg(u32),

    Add(u32, u32),
    Sub(u32, u32),
    Mul(u32, u32),
    Div(u32, u32),
    Pow(u32, u32),

    Deg(u32),
    Rad(u32),

    Sin(u32),
    Cos(u32),
    Tan(u32),

    Sec(u32),
    Csc(u32),
    Cot(u32),

    Asin(u32),
    Acos(u32),
    Atan(u32),

    Acsc(u32),
    Asec(u32),
    Acot(u32),

    Sinh(u32),
    Cosh(u32),
    Tanh(u32),

    Sech(u32),
    Csch(u32),
    Coth(u32),

    Asinh(u32),
    Acosh(u32),
    Atanh(u32),

    Asech(u32),
    Acsch(u32),
    Acoth(u32),

    Ln(u32),
    Log(u32),
    LogBase(u32, u32),

    Sqrt(u32),
    Cbrt(u32),
    Root(u32, u32),

    Factorial(u32),

    Equation(u32, u32),
}
```

The variants can be grouped by the number of children they have:

|Children|Variants|Meaning|
|---|---|---|
|0 (leaf nodes)|`Number`, `Constant`, `Variable`|Values|
|1|`Neg`, `Factorial`|Operations on one operand|
|1|`Sin` to `Acoth`, `Ln`, `Log`, `Sqrt`, `Cbrt`|Functions of one argument|
|1|`Deg`, `Rad`|Angle unit of a trig argument|
|2|`Add`, `Sub`, `Mul`, `Div`, `Pow`|`(left, right)`|
|2|`LogBase`|`(base, argument)`|
|2|`Root`|`(index, argument)`|
|2|`Equation`|The two sides of `=`|

_**(Note: `Variable` holds the same `start`, `end` and `hash` as the token it came from, so the name is still not copied.)**_

All nodes live in one `Vec<Node>`, called the **arena**, and a node refers to its children by their index in it. This has a few advantages over boxing each node:

- There is no separate heap allocation for every node.
- The nodes sit next to each other in memory.
- A `u32` is half the size of a pointer on a 64-bit machine.
- The whole tree is freed or reset at once, and the vector's memory can be reused for the next input.

A child is always pushed before its parent, so a child's index is always smaller than its parent's.

## The parser struct

```rust
pub struct Parser<'src> {
    tokens: &'src [Token],
    src: &'src str,
    position: usize,
    angle: AngleMode,
    depth: u8,
}
```

|Field|Purpose|
|---|---|
|`tokens`|The token stream from the lexer|
|`src`|The original input, used to read number text and names|
|`position`|Index of the current token|
|`angle`|The unit for trig arguments that don't name one|
|`depth`|How many levels of recursion are currently active|

```rust
impl<'src> Parser<'src> {
    pub fn new(tokens: &'src [Token], src: &'src str) -> Self {
        Parser {
            tokens,
            src,
            position: 0,
            angle: AngleMode::default(),
            depth: 0,
        }
    }

    pub fn set_angle(mut self, mode: AngleMode) -> Self {
        self.angle = mode;
        self
    }
}
```

`new()` starts at the first token with a depth of 0. `set_angle()` is a builder method: it takes the parser by value, changes the angle mode and returns it, so the call can be chained like this:

```rust
let mut arena = Vec::new();
let root = Parser::new(&tokens, src)
    .set_angle(AngleMode::Radians)
    .parse(&mut arena)?;
```

`AngleMode` comes from `angles.rs`:

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Default)]
pub enum AngleMode {
    #[default]
    Degrees,
    Radians,
}
```

Because `Degrees` is marked `#[default]`, a parser that never calls `set_angle()` works in degrees.

## Helper functions

```rust
impl<'src> Parser<'src> {
    #[inline]
    fn expect_right_parenthesis(&mut self) -> Result<(), String> {
        if !matches!(self.peek(), Token::RightParenthesis) {
            return Err(expected_right_parenthesis_error(self.peek()));
        }
        self.advance();
        Ok(())
    }

    #[inline]
    fn peek(&self) -> &Token {
        self.tokens.get(self.position).unwrap_or(&Token::EndOfFile)
    }

    #[inline]
    fn advance(&mut self) {
        self.position += 1;
    }
}

#[inline]
fn push_node(arena: &mut Vec<Node>, node: Node) -> u32 {
    let index = arena.len() as u32;
    arena.push(node);
    index
}
```

|Function|What it does|
|---|---|
|`push_node()`|Adds a node to the arena and returns its index|
|`expect_right_parenthesis()`|Consumes a `)`, or returns an error|
|`peek()`|Returns the current token without moving. Past the end, it returns `EndOfFile`|
|`advance()`|Moves past the current token|
|_**Note:**_||

1. _**`push_node()` is a free function and not a method, because it only needs the arena and nothing from the parser.**_
2. _**`expect_right_parenthesis()` errors via `expected_right_parenthesis_error()`:**_
    
    ```rust
    fn expected_right_parenthesis_error(found: &Token) -> String {
        if let Token::Variable { hash, .. } = found
            && (*hash == KW_DEG || *hash == KW_RAD)
        {
            return "Deg/Rad must appear once, at the end of a trig function's argument".to_string();
        }
        format!("Expected ')', found {:?}", found)
    }
    ```
    

## Hashed Keywords:

```rust
const KW_LN: u64 = keyword_hash(b"ln");
const KW_LOG: u64 = keyword_hash(b"log");

const KW_SIN: u64 = keyword_hash(b"sin");
const KW_COS: u64 = keyword_hash(b"cos");
const KW_TAN: u64 = keyword_hash(b"tan");

const KW_SEC: u64 = keyword_hash(b"sec");
const KW_CSC: u64 = keyword_hash(b"csc");
const KW_COT: u64 = keyword_hash(b"cot");

const KW_SQRT: u64 = keyword_hash(b"sqrt");
const KW_CBRT: u64 = keyword_hash(b"cbrt");

const KW_PI: u64 = keyword_hash(b"pi");
const KW_E: u64 = keyword_hash(b"e");

const KW_ASIN: u64 = keyword_hash(b"asin");
const KW_ACOS: u64 = keyword_hash(b"acos");
const KW_ATAN: u64 = keyword_hash(b"atan");

const KW_ACSC: u64 = keyword_hash(b"acsc");
const KW_ASEC: u64 = keyword_hash(b"asec");
const KW_ACOT: u64 = keyword_hash(b"acot");

const KW_SINH: u64 = keyword_hash(b"sinh");
const KW_COSH: u64 = keyword_hash(b"cosh");
const KW_TANH: u64 = keyword_hash(b"tanh");

const KW_SECH: u64 = keyword_hash(b"sech");
const KW_COTH: u64 = keyword_hash(b"coth");
const KW_CSCH: u64 = keyword_hash(b"csch");

const KW_ASINH: u64 = keyword_hash(b"asinh");
const KW_ACOSH: u64 = keyword_hash(b"acosh");
const KW_ATANH: u64 = keyword_hash(b"atanh");

const KW_ACOTH: u64 = keyword_hash(b"acoth");
const KW_ACSCH: u64 = keyword_hash(b"acsch");
const KW_ASECH: u64 = keyword_hash(b"asech");

```

hashed via `keyword_hash` from `hash.rs`.

`KW_DEG` and `KW_RAD` are defined in `lexer.rs`, so we use them from there:

```rust
// lexer.rs
pub const KW_DEG: u64 = keyword_hash(b"Deg");
pub const KW_RAD: u64 = keyword_hash(b"Rad");
```

```rust
// parser.rs
use crate::lexer::{KW_DEG, KW_RAD, Token, Tokenizer};
```

`keyword_hash` is case-sensitive, so `Deg` and `Rad` are reserved names, but `deg` and `rad` are ordinary variables.

## The entry point

```rust
impl<'src> Parser<'src> {
    pub fn parse(mut self, arena: &mut Vec<Node>) -> Result<u32, String> {
        let root = self.pratt_parse(arena, 0)?;
        if !matches!(self.peek(), Token::EndOfFile) {
            return Err(unexpected_trailing_error(self.peek(), self.src));
        }
        Ok(root)
    }
}
```

`parse()` parses one expression, appends its nodes to `arena` and returns the index of the root. The `0` passed to `pratt_parse()` means "accept any operator".

The expression must use up every token. In `2 3`, parsing stops after `2`, because no operator connects it to `3` and we error via `unexpected_trailing_error()`:

```rust
#[cold]
#[inline(never)]
fn unexpected_trailing_error(token: &Token, src: &str) -> String {
    match token {
        Token::Number { start, end } | Token::Variable { start, end, .. } => {
            format!(
                "Unexpected trailing token: '{}'",
                &src[*start as usize..*end as usize]
            )
        }
        other => format!("Unexpected trailing token: {:?}", other),
    }
}
```

Error constructors like this one are marked `#[cold]` and `#[inline(never)]` so that the error-building code stays out of the hot path. The same attributes appear on every error function below.

Without the `EndOfFile` check, the `3` would be silently ignored.

`parse()` takes `self` by value, so a parser can only be used once. Its position and depth never need to be reset.

The arena, on the other hand, can be used again. `parse()` only appends to it and never clears it, so to reuse its memory for the next input, call `arena.clear()` first. That removes the old nodes but keeps the capacity, even if the previous parse failed.

## Binding power

Every operator has a **binding power**: the higher it is, the tighter the operator holds its operands.

```rust
pub const BP_EQUALS: u8 = 5;
pub const BP_ADD: u8 = 10;
pub const BP_MUL: u8 = 20;
pub const BP_UNARY: u8 = 25;
pub const BP_EXP: u8 = 30;
pub const BP_FACTORIAL: u8 = 40;
```

An operator can pull differently on each side, so there are two functions. `lbp()` is the **left binding power**: how strongly an operator grabs the expression to its left.

```rust
const fn lbp(token: &Token) -> u8 {
    match token {
        Token::Equals => BP_EQUALS,
        Token::Plus | Token::Minus => BP_ADD,
        Token::Multiply | Token::Divide | Token::LeftParenthesis => BP_MUL,
        Token::Exponent => BP_EXP,
        Token::Factorial => BP_FACTORIAL,
        // Number, Variable, RightParenthesis, EndOfFile
        _ => 0,
    }
}
```

`rbp()` is the **right binding power**: the limit used while parsing the operand to its right.

```rust
const fn rbp(token: &Token) -> u8 {
    match token {
        Token::Equals => BP_EQUALS - 1,
        Token::Plus | Token::Minus => BP_ADD,
        Token::Multiply | Token::Divide => BP_MUL,
        Token::Exponent => BP_EXP - 1,
        // Number, Variable, Factorial, LeftParenthesis, RightParenthesis, EndOfFile
        _ => 0,
    }
}
```

The rule is simple. While parsing with a limit of `rbp`, an operator is taken only if its `lbp` is **greater than** that limit.

Comparing the two values for one operator gives its associativity:

- **Left-associative** (`+ - * /`): `rbp` equals `lbp`. In `8-3-2`, while parsing the right side of the first `-`, the second `-` is not greater than the limit, so it waits. The result is `(8-3)-2`.
- **Right-associative** (`^` and `=`): `rbp` is one less than `lbp`. In `2^3^2`, the second `^` is greater than the limit, so it is taken first. The result is `2^(3^2)`.

Two entries need a note, and there is one consequence worth knowing:

- `LeftParenthesis` has a left binding power equal to multiplication, because a `(` that follows an expression means implicit multiplication, as in `x(3)`.
- `BP_UNARY` (25) is used for negation. It sits between `*` (20) and `^` (30), so `-2^2` is `-(2^2)`, while `-2*3` is `(-2)*3`.
- Implicit multiplication has the same precedence as explicit multiplication, because both the lexer-inserted `*` and the `(` bind like `*`. So `1/2x` is `(1/2)*x`, not `1/(2x)`, and `a/b(c)` is `(a/b)*c`. Some calculators bind implicit multiplication tighter, so this is worth knowing when comparing results.

Tokens that can't continue an expression return 0, which is never greater than any limit, so they always stop the loop.

## The core loop

```rust
impl<'src> Parser<'src> {
    fn pratt_parse(&mut self, arena: &mut Vec<Node>, rbp: u8) -> Result<u32, String> {
        if self.depth >= MAX_DEPTH {
            return Err(too_deeply_nested_error());
        }
        self.depth += 1;
        let left = self.nud(arena)?;
        let expression = self.parse_infix(arena, left, rbp)?;
        self.depth -= 1;
        Ok(expression)
    }

    fn parse_infix(
        &mut self,
        arena: &mut Vec<Node>,
        mut left: u32,
        rbp: u8,
    ) -> Result<u32, String> {
        while lbp(self.peek()) > rbp {
            left = self.led(arena, left)?;
        }
        Ok(left)
    }
}
```

These two short functions are the whole Pratt algorithm. It has two kinds of steps:

- `nud()` (**null denotation**) parses something that can _start_ an expression: a number, a name, a `-` or a `(`.
- `led()` (**left denotation**) parses something that _continues_ an expression that is already on the left: `+`, `^`, `!` and so on.

`pratt_parse()` calls `nud()` once to get a left operand, then `parse_infix()` calls `led()` for as long as the next operator binds tighter than the limit. Each `led()` result becomes the new left operand.

The names explain why `-` can mean two things. In prefix position it reaches `nud()` and is negation. After an operand it reaches `led()` and is subtraction.

### Depth limit

```rust
const MAX_DEPTH: u8 = 128;
```

The parser is recursive, so input such as ten thousand `(` characters could overflow the call stack and crash the program. `depth` counts the active calls to `pratt_parse()`, and the parser returns an error once the limit is reached. This allows 127 levels of nesting, but not 128.

**This limit protects the parser's own recursion only.** Left-associative chains such as `1+1+1+…`, repeated calls such as `x(1)(2)(3)…`, and repeated postfix operators such as `a!!!!…` are handled by the loop in `parse_infix()`, not by recursion. They never reach the limit, but they produce a very deep, left-leaning tree. Any later stage that walks the tree recursively (evaluation, printing) needs its own protection. Because a child's index is always smaller than its parent's, a later stage can instead process the arena in index order in a single loop, with no recursion.

Every call to `pratt_parse()` uses one level, not just parentheses. Nested `(`, chains of unary `-`, function and subscript arguments all count, and so do right-associative chains: `2^2^2^…` and `a=a=a=…` recurse once per operator, so they hit the limit at about 128 terms. A left-associative chain does not, because each right operand is finished before the next operator is taken.

When an error is returned, `depth` isn't decreased. That is fine, because the error travels all the way out and the parser is discarded.

```rust
#[cold]
#[inline(never)]
fn too_deeply_nested_error() -> String {
    format!("Expression is nested too deeply (limit: {MAX_DEPTH})")
}
```

## `nud()` Breakdown:

```rust
impl<'src> Parser<'src> {
    fn nud(&mut self, arena: &mut Vec<Node>) -> Result<u32, String> {
        let token = *self.peek();
        self.advance();
        match token {
        ...
        }
    }
}
```

takes the token at the current `position`, advances the `position` by 1 and matches the token. `*self.peek()` copies the token out of the slice, which works because `Token` is `Copy` (see Part 1). `led()` does the same.

Each snippet below is an excerpt from this `match`.

### If the token is `Token::Number`:

```rust
            Token::Number { start, end } => {
                let raw = &self.src[start as usize..end as usize];
                let value: f64 = raw.parse().unwrap();
                if !value.is_finite() {
                    return Err(number_out_of_range(raw));
                }
                Ok(push_node(arena, Node::Number(value)))
            }
```

This is where the number's text finally becomes an `f64`. The `unwrap()` is safe because the lexer only produces `Number` tokens for well-formed numbers.

A well-formed number can still be out of range. Huge numbers like `1E999` become infinity, which we reject via `number_out_of_range()`:

```rust
#[cold]
#[inline(never)]
fn number_out_of_range(raw: &str) -> String {
    format!(
        "Number out of range: '{raw}'. Value must be within ±{:.16E}",
        f64::MAX
    )
}
```

### If the token is `Token::Variable`:

```rust
            Token::Variable { start, end, hash } => {
                if hash == KW_PI {
                    return Ok(push_node(arena, Node::Constant(std::f64::consts::PI)));
                }
                if hash == KW_E {
                    return Ok(push_node(arena, Node::Constant(std::f64::consts::E)));
                }
                if hash == KW_DEG || hash == KW_RAD {
                    return Err(
                        "Deg/Rad is only valid at the end of a trig function's argument"
                            .to_string(),
                    );
                }
```

Names are now told apart by their hash. `pi` and `e` become `Node::Constant` straight away. They are reserved even without parentheses, so `e(2)` is `e * 2`, not a function call.

`Deg` and `Rad` are not values, so finding one here means it is in the wrong place, as in `sin(Deg)`. A correctly placed unit never reaches `nud()`, because it is consumed by `parse_angle_unit()`.

The remaining names are only treated as calls if a `(` comes next:

```rust
                if matches!(self.peek(), Token::LeftParenthesis) {
                    let name = &self.src[start as usize..end as usize];

                    if name.starts_with("log_") {
                        let base = self.parse_subscript(arena, start, end, "log_", "base")?;
                        self.advance(); // eat '('
                        let arg = self.pratt_parse(arena, 0)?;
                        self.expect_right_parenthesis()?;
                        return Ok(push_node(arena, Node::LogBase(base, arg)));
                    }
                    if name.starts_with("root_") {
                        let index = self.parse_subscript(arena, start, end, "root_", "index")?;
                        self.advance(); // eat '('
                        let arg = self.pratt_parse(arena, 0)?;
                        self.expect_right_parenthesis()?;
                        return Ok(push_node(arena, Node::Root(index, arg)));
                    }
```

#### There are three kinds of calls:

##### **`log_` and `root_`.**

The base or index is part of the name, so these can't be recognized by one hash. The text of the name is checked with `starts_with()`, and `parse_subscript()` parses what comes after the prefix.

```rust
impl<'src> Parser<'src> {
    fn parse_subscript(
        &mut self,
        arena: &mut Vec<Node>,
        start: u32,
        end: u32,
        prefix: &str,
        label: &str,
    ) -> Result<u32, String> {
        let sub_start = start + prefix.len() as u32;
        if sub_start >= end {
            return Err(format!("Expected {label} after {prefix}"));
        }

        let sub_src = &self.src[sub_start as usize..end as usize];
        let mut tokens = Vec::new();
        Tokenizer::new(sub_src)
            .tokenize(&mut tokens)
            .map_err(|e| format!("Invalid {label}: {e}"))?;
        offset_tokens(&mut tokens, sub_start);

        let mut parser = Parser::new(&tokens, self.src).set_angle(self.angle);
        parser.depth = self.depth;
        parser.parse(arena)
    }
}
```

The lexer returns `log_2` as a single name, so the parser has to take it apart:

1. `sub_start` skips past the prefix. If nothing is left, as in `log_(8)`, that is an error.
2. The rest of the name is tokenized on its own.
3. The token offsets are corrected.
4. A second parser builds the subscript's tree. It is given **the same arena**, so its root index can be used directly as a child.

The new parser inherits the angle mode and the current `depth`. Without the depth, each nested subscript would start counting from 0 again.

The offsets need correcting because the second tokenizer only sees the slice, so its positions start at 0. The parser reads names and numbers from the full `src`, so every offset is shifted by where the slice begins:

```rust
#[inline]
fn offset_tokens(tokens: &mut [Token], offset: u32) {
    for token in tokens {
        match token {
            Token::Number { start, end } | Token::Variable { start, end, .. } => {
                *start += offset;
                *end += offset;
            }
            _ => {}
        }
    }
}
```

For `log_2(8)`, the slice is `2`, which lexes at offsets 0 to 1. Adding `sub_start` (4) gives 4 to 5, the position of `2` in the full input.

Because the subscript is parsed like any expression, `log_b(8)` has a variable base, `log_pi(8)` a constant one and `log_2x(8)` the base `2 * x`. Only characters that can be part of the name are possible, so `log_(2+1)(27)` is rejected.

##### **Built-in functions**

```rust
                    if function_node(hash, 0).is_some() {
                        self.advance(); // eat '('
                        let mut arg = self.pratt_parse(arena, 0)?;
                        if is_forward_trig(hash) {
                            arg = self.parse_angle_unit(arena, arg);
                        }
                        self.expect_right_parenthesis()?;
                        if let Some(node) = function_node(hash, arg) {
                            return Ok(push_node(arena, node));
                        }
                    }
                }
```

`function_node()` maps a hash to its node:

```rust
#[inline]
fn function_node(hash: u64, arg: u32) -> Option<Node> {
    Some(match hash {
        KW_SIN => Node::Sin(arg),
        KW_COS => Node::Cos(arg),
        KW_TAN => Node::Tan(arg),

        KW_LN => Node::Ln(arg),
        // ... one arm for each function
        _ => return None,
    })
}
```

It is called twice. The first call, with a dummy argument of `0`, only asks "is this a function?". If so, the argument is parsed, and the second call builds the real node.

For the six forward trig functions, the argument also gets an angle unit:

```rust
#[inline]
fn is_forward_trig(hash: u64) -> bool {
    matches!(hash, KW_SIN | KW_COS | KW_TAN | KW_SEC | KW_CSC | KW_COT)
}
```

Inverse and hyperbolic functions don't take an angle as input, so `sinh(30 Deg)` is an error.

```rust
impl<'src> Parser<'src> {
    fn parse_angle_unit(&mut self, arena: &mut Vec<Node>, arg: u32) -> u32 {
        let unit = match self.peek() {
            Token::Variable { hash, .. } if *hash == KW_DEG => Some(AngleMode::Degrees),
            Token::Variable { hash, .. } if *hash == KW_RAD => Some(AngleMode::Radians),
            _ => None,
        };
        let mode = match unit {
            Some(angle) => {
                self.advance();
                angle
            }
            None => self.angle,
        };
        push_node(
            arena,
            match mode {
                AngleMode::Degrees => Node::Deg(arg),
                AngleMode::Radians => Node::Rad(arg),
            },
        )
    }
}
```

This runs right after a forward trig argument is parsed. If the next token is `Deg` or `Rad`, it is consumed. If not, the parser's default mode is used. Either way the argument is wrapped in a `Node::Deg` or `Node::Rad`, so every forward trig node has a unit written into the tree, and later stages don't need to know the setting.

The lexer does not insert an implicit `Multiply` before `Deg` or `Rad`, so `30 Deg` reaches the parser as a number followed by a name, and `parse_angle_unit()` can consume it.

The unit applies to the whole argument: `sin(30 + 15 Deg)` wraps the sum. The unit must also come last, so `sin(30 Deg + 1)` is an error. That case reports the generic `Expected ')', found Plus`, because the unit has already been consumed when the `+` is seen. The Deg/Rad-specific message (`expected_right_parenthesis_error()`) appears only when a unit is found where `)` is expected, as in `sin(30 Deg Deg)` or `sinh(30 Deg)`. Note that for `sinh(30 Deg)` the message mentions a trig function's argument, because the same check is used for every function.

##### Anything else:

```rust
                Ok(push_node(arena, Node::Variable(start, end, hash)))
```

So `foo(2)` is not an unknown function. It is the variable `foo` followed by `(`, which `led()` turns into `foo * 2`. In the same way, `sin` without parentheses is just a variable named `sin`. Function names are only special when a `(` follows.

### If the token is `Token::Minus` or `Token::LeftParenthesis`

```rust
            Token::Minus => {
                let inner = self.pratt_parse(arena, BP_UNARY)?;
                Ok(push_node(arena, Node::Neg(inner)))
            }

            Token::LeftParenthesis => {
                let inner = self.pratt_parse(arena, 0)?;
                self.expect_right_parenthesis()?;
                Ok(inner)
            }
```

For `-`, the operand is parsed with a limit of `BP_UNARY`. Since this calls `pratt_parse()` again, `--3` works too.

For `(`, the inside is parsed with a limit of 0, so any operator is allowed until the `)`. No node is created for the parentheses. Their only job is to shape the tree.

### If any other token:

```rust
            other => Err(unexpected_prefix_error(&other)),
        }
```

Any other token can't start an expression. Input such as `*3`, `()`, `2+` and so on error via `unexpected_prefix_error()`:

```rust
#[cold]
#[inline(never)]
fn unexpected_prefix_error(token: &Token) -> String {
    format!("Unexpected token in expression: {:?}", token)
}
```

## `led()`: continuing an expression

`led()` receives the index of the left operand and consumes the operator.

### If the token is an operator:

```rust
impl<'src> Parser<'src> {
    fn led(&mut self, arena: &mut Vec<Node>, left: u32) -> Result<u32, String> {
        let token = *self.peek();
        self.advance();
        match token {
            Token::Equals => {
                let right = self.pratt_parse(arena, rbp(&token))?;
                Ok(push_node(arena, Node::Equation(left, right)))
            }
            Token::Plus => {
                let right = self.pratt_parse(arena, rbp(&token))?;
                Ok(push_node(arena, Node::Add(left, right)))
            }
            Token::Minus => {
                let right = self.pratt_parse(arena, rbp(&token))?;
                Ok(push_node(arena, Node::Sub(left, right)))
            }
            Token::Multiply => {
                let right = self.pratt_parse(arena, rbp(&token))?;
                Ok(push_node(arena, Node::Mul(left, right)))
            }
            Token::Divide => {
                let right = self.pratt_parse(arena, rbp(&token))?;
                Ok(push_node(arena, Node::Div(left, right)))
            }
            Token::Exponent => {
                let right = self.pratt_parse(arena, rbp(&token))?;
                Ok(push_node(arena, Node::Pow(left, right)))
            }
            ...
        }
    }
}
```

All six binary arms have the same shape: parse the right operand, using the operator's `rbp` as the limit, then push a node joining the two sides.

The parser accepts `=` anywhere an operator can go, including chains such as `a=b=c`.

### If the token is `Token::LeftParenthesis`:

```rust
            Token::LeftParenthesis => {
                let group = self.pratt_parse(arena, 0)?;
                self.expect_right_parenthesis()?;
                // `^` and `!` bind to the group first: 2(3)^2 is 2*(3^2)
                let right = self.parse_infix(arena, group, BP_MUL)?;
                Ok(push_node(arena, Node::Mul(left, right)))
            }
```

This handles `x(3)`, `2(3)` and `(2)(3)`. There is no implicit multiplication _after_ a `)`, so `(2)3` and `(x)y` fail with a trailing-token error. The lexer only adds `Multiply` after a number that is followed by a name, so the parenthesis cases are left to the parser.

The extra call to `parse_infix()` matters. In `2(3)^2`, the power belongs to the group, so the result must be `2 * (3^2)` and not `(2*3)^2`. Parsing on from the group with a limit of `BP_MUL` picks up only operators that bind tighter than multiplication, which are `^` and `!`.

### If the token is `Token::Factorial`:

```rust
            Token::Factorial => Ok(push_node(arena, Node::Factorial(left))),
```

`!` is a postfix operator, so it has no right operand. It wraps the left one. It has the highest binding power, so `-3!` is `-(3!)` and `2^3!` is `2^(3!)`.

### If any other token:

```rust
            other => Err(unexpected_infix_error(&other)),
        }
```

`led()` is only called for tokens with a non-zero `lbp`, and all of those are handled above. So if any other token, we error via `unexpected_infix_error()`:

```rust
#[cold]
#[inline(never)]
fn unexpected_infix_error(token: &Token) -> String {
    format!("Unexpected token: {:?}", token)
}
```

## Putting it together

Let's continue the example from Part 1, in the default degree mode:

```txt
2x * sin(pi) + 3
```

|Step|What happens|Node pushed|
|---|---|---|
|1|`nud()` reads `2`|`0: Number(2.0)`|
|2|The inserted `*` (20 > 0) is taken. Its right side is parsed with limit 20, and reads `x`|`1: Variable(x)`|
|3|The next `*` is not greater than 20, so the first multiplication is complete|`2: Mul(0, 1)`|
|4|The second `*` (20 > 0) is taken. Its right side starts with `sin`, followed by `(`. The argument is `pi`|`3: Constant(π)`|
|5|No unit is written, so the default is used|`4: Deg(3)`|
|6|The `)` is consumed|`5: Sin(4)`|
|7|`+` (10) is not greater than 20, so the second multiplication is complete|`6: Mul(2, 5)`|
|8|`+` (10 > 0) is taken, and its right side reads `3`|`7: Number(3.0)`|
|9|`EndOfFile` stops the loop|`8: Add(6, 7)`|

The root is index 8:

```txt
            Add
           /   \
        Mul     3
       /   \
    Mul     Sin
   /   \     |
  2     x   Deg
             |
             π
```

Note that in degree mode, `sin(pi)` is the sine of about 3.14 _degrees_. Write `sin(pi Rad)` for radians.

## Summary

- The parser turns the token stream into a tree stored in a `Vec<Node>` arena, with children referred to by index.
- It is a Pratt parser: `nud()` starts an expression, `led()` extends it, and binding powers decide the order.
- `^` and `=` are right-associative. The other binary operators are left-associative.
- Function names are recognized by hash. The base of `log_` and the index of `root_` are parsed as expressions of their own.
- Forward trig arguments are always wrapped in `Deg` or `Rad`.
- Bad input returns an error, and a depth limit protects the parser against stack overflow.
