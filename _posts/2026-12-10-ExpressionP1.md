---
title: Scientific Calculator (Part 1)
---
# Introduction

Expression is a scientific calculator built in Rust with custom parsing, evaluation, and simplification logic. I originally planned to turn it into a Computer Algebra System (CAS), but I've procrastinated on this project quite a bit. These are the features it currently supports:

- Trigonometric functions
- Inverse trigonometric functions
- Hyperbolic functions
- Inverse hyperbolic functions
- Mathematical constants (π and e for now)
- Square roots, cube roots, and general roots
- Natural logarithms and logarithms
- Degree and radian support
- Factorials (up to 170!)
- Multiple variables (up to 64)
- Scientific Notation
- Lots of error handles

Expression also supports:

- **Expression evaluation:** Evaluates an expression when all its variables have been assigned values.
- **Expression comparison:** Compares two expressions when all variables on both sides have been assigned values.
- **Equation solving:** Solves an equation for its single unbound variable using the `Newton-Raphson` method (plan to change to Brent's method in future)
- **Expression simplification:** Tries to simplify a mathematical expression by running it through some set of mathematical rules.

# Program Flow

Before diving into the individual components, here's a high-level overview of how Expression processes user input:

```txt
main (program loop)
│
├── angles
├── settings
└── pending
      │
      ▼
    lexer  ◄────┐
      │         │
      ▼         ├── hash
    parser ◄────┘
      │
      ▼
   variables
      │
      ├──────────────┐
      ▼              ▼
  evaluation     simplification
      │              │
      └──────┬───────┘
             ▼
           format
             │
             └──────────► main (next iteration)
```

# Cargo.toml

These are the dependencies and build configuration for this project:

```toml
[package]
name = "expression"
version = "0.1.0"
edition = "2024"

[dependencies]
dhat = { version = "0.3.3", optional = true }
fast-float2 = "0.2"
zmij = "1"

[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }

[features]
dhat-heap = ["dep:dhat"]

[[bench]]
name = "bench"
harness = false

[profile.release]
opt-level = 3
lto = true
strip = true
codegen-units = 1
panic = "abort"
```

# Explanation:

I will be explaining the main parts of the program first. This part covers hashing and the lexer.

## Hashing

Both the lexer and the parser need to recognize names like `sin`, `pi` and `Deg`. Comparing strings every time would be slow, so each name is reduced to a single `u64` hash and compared as a number. All the hashing lives in `hash.rs`, so there is one place to change if the algorithm ever needs to.

We use the **FNV-1a** hash. It starts from a fixed value, and for each byte of the input it XORs the byte into the hash, then multiplies by a fixed prime:

```rust
pub const FNV_OFFSET: u64 = 14695981039346656037;
const FNV_PRIME: u64 = 1099511628211;
```

These are the standard 64-bit FNV constants. They are private, so no other file depends on the exact values.

```rust
pub const EMPTY: u64 = FNV_OFFSET;
```

`EMPTY` is the starting value, which is also the hash of an empty name. Other files use it as the initial value of a running hash.

```rust
pub const fn update(hash: u64, byte: u8) -> u64 {
    (hash ^ byte as u64).wrapping_mul(FNV_PRIME)
}
```

`update()` mixes one more byte into a running hash. `wrapping_mul` is used because the multiplication is meant to overflow and wrap around, and a normal `*` would panic on overflow in debug builds. This is what the tokenizer calls while it reads a name one byte at a time, so it never needs a second pass over the text.

```rust
pub const fn keyword_hash(bytes: &[u8]) -> u64 {
    let mut hash = EMPTY;
    let mut i = 0;
    while i < bytes.len() {
        hash = update(hash, bytes[i]);
        i += 1;
    }
    hash
}
```

`keyword_hash()` hashes a whole byte slice at once. Because it is a `const fn`, it can be used to define constants, so the hash of each keyword is computed **at compile time**:

```rust
pub const KW_DEG: u64 = keyword_hash(b"Deg");
pub const KW_RAD: u64 = keyword_hash(b"Rad");
```

It uses a `while` loop because `for` loops can't be used in `const fn`. Since it calls the same `update()` as the tokenizer, the two always produce the same result for the same name. This is what lets the parser compare a token's hash with a keyword constant.

Two things to know:

- **Collisions:** two different names could, in theory, have the same 64-bit hash. For the few dozen keywords here that is extremely unlikely, but the program doesn't check for it.
- **Where to change things:** to change _how_ names are hashed, edit `hash.rs`. To change _which_ names are recognized, edit the keyword constants in `parser.rs`.

## Lexer:

Lexer (short for lexical analyzer) is the first stage of Expression's input processing pipeline. Its main job is to transform a raw input string into **a sequence of tokens**.

Consider the following example:

```txt
2x * sin(pi) + 3
```

Although we can read this as a perfectly legible mathematical expression, to a computer, this is just a string; it does not know what a `*`, `sin`, `+` or any of these mean. It needs the input to be broken down into meaningful components to understand. These meaningful components are what we call **tokens**.

A token can have many variants, each representing different things.

```rust
#[derive(Clone, Debug, PartialEq)]
pub enum Token {
    Number { start: u32, end: u32 },
    Variable { start: u32, end: u32, hash: u64 },
    Plus,
    Minus,
    Multiply,
    Divide,
    Exponent,
    LeftParenthesis,
    RightParenthesis,
    Equals,
    Factorial,
    EndOfFile,
}
```

To split the input into tokens, we introduce a tokenizer:

```rust
pub struct Tokenizer<'src> {
    src: &'src str,
    pos: usize,
}
```

`src` is a string slice that borrows the input, so the tokenizer never owns it. `pos` is the byte offset of the tokenizer's current position in that string.

A new tokenizer starts at the beginning of the input:

```rust
impl<'src> Tokenizer<'src> {
    pub fn new(input: &'src str) -> Self {
        Tokenizer { src: input, pos: 0 }
    }
}
```

Before we explain the main tokenizing function, here are some common helper functions:

```rust
impl<'src> Tokenizer<'src> {
    fn bytes(&self) -> &[u8] {
        self.src.as_bytes()
    }
}
```

`bytes()` views the source string as a byte slice.

```rust
impl<'src> Tokenizer<'src> {
    fn current(&self) -> Option<u8> {
        self.bytes().get(self.pos).copied()
    }
}
```

`current()` returns the byte at the tokenizer's current position, `pos`, without advancing it. It returns `None` once `pos` reaches the end of the string.

```rust
impl<'src> Tokenizer<'src> {
    fn advance(&mut self) {
        self.pos += 1;
    }
}
```

`advance()` increases the `pos` by 1.

There are more helper functions but I will explain those later on as we go.

### The main tokenizing function:

```rust
impl<'src> Tokenizer<'src> {
    pub fn tokenize(&mut self, tokens: &mut Vec<Token>) -> Result<(), String> {
        self.pos = 0;
        tokens.clear();
        tokens.reserve(self.src.len() / 2 + 2);
        loop {
            let byte = match self.current() {
                None => {
                    tokens.push(Token::EndOfFile);
                    break;
                }
                Some(b) => b,
            };

            match byte {
                b' ' | b'\t' | b'\n' | b'\r' => {
                    self.advance();
                }

                b'0'..=b'9' | b'.' => {
                    let token = self.read_number()?;
                    // implicit multiply: "2x" → Number Asterisk Variable
                    // doesn't perform for "Deg" and "Rad"
                    let implicit = self.current().is_some_and(is_variable)
                        && !matches!(self.peek_hash(), KW_DEG | KW_RAD);
                    tokens.push(token);
                    if implicit {
                        tokens.push(Token::Multiply);
                    }
                }

                b'a'..=b'z' | b'A'..=b'Z' | b'_' => {
                    tokens.push(self.read_variable());
                }

                b'+' => {
                    self.advance();
                    tokens.push(Token::Plus);
                }

                b'-' => {
                    self.advance();
                    tokens.push(Token::Minus);
                }

                b'*' => {
                    self.advance();
                    tokens.push(Token::Multiply);
                }

                b'/' => {
                    self.advance();
                    tokens.push(Token::Divide);
                }

                b'^' => {
                    self.advance();
                    tokens.push(Token::Exponent);
                }

                b'(' => {
                    self.advance();
                    tokens.push(Token::LeftParenthesis);
                }

                b')' => {
                    self.advance();
                    tokens.push(Token::RightParenthesis);
                }

                b'!' => {
                    self.advance();
                    tokens.push(Token::Factorial);
                }

                b'=' => {
                    self.advance();
                    tokens.push(Token::Equals);
                }

                _ => {
                    let character = self.src[self.pos..].chars().next().unwrap();
                    return Err(unknown_character_error(character));
                }
            }
        }
        Ok(())
    }
}
```

### Breakdown:

```rust
self.pos = 0;
tokens.clear();
```

These two lines reset the Tokenizer's state. They allow us to call `tokenize()` on the same `Tokenizer` instance multiple times:

```rust
let mut tokenizer = Tokenizer::new("1+2");
tokenizer.tokenize(&mut tokens)?; // pos ends at 3
tokenizer.tokenize(&mut tokens)?;
```

Without `self.pos = 0`, the second call would start at the end and produce only `EndOfFile`. `tokens.clear()` removes any tokens left in the vector, so results from an earlier input don't get mixed with new ones. It keeps the allocated memory, which means the same vector can be reused without allocating again, as long as it's large enough.

```rust
        loop {
            let byte = match self.current() {
                None => {
                    tokens.push(Token::EndOfFile);
                    break;
                }
                Some(b) => b,
            };
            ...
            ...
            ...
        }
```

The loop starts by reading the byte at the Tokenizer's current position using `current()`. If there is a byte, we continue. If there isn't, we append `Token::EndOfFile` and break the loop. `Token::EndOfFile` is a sentinel token variant that marks the end of the token stream for the parser.

```rust
        loop {
            ...
            ...
            ...
            match byte {
                b' ' | b'\t' | b'\n' | b'\r' => {
                    self.advance();
                }
                ...
                ...
                ...
        }
```

Now we match on the byte. If it is a space, tab (`\t`), newline (`\n`) or carriage return (`\r`), we call `advance()` to move past it without adding a token. Whitespace only separates other tokens, so the parser never needs to see it.

```rust
                b'0'..=b'9' | b'.' => {
                    let token = self.read_number()?;
                    // implicit multiply: "2x" → Number Asterisk Variable
                    // doesn't perform for "Deg" and "Rad"
                    let implicit = self.current().is_some_and(is_variable)
                        && !matches!(self.peek_hash(), KW_DEG | KW_RAD);
                    tokens.push(token);
                    if implicit {
                        tokens.push(Token::Multiply);
                    }
                }
```

If the byte is a digit or a `.`, we call `read_number()` to read the whole number. The `?` returns early from `tokenize()` if the number is invalid.

We then check whether an implicit multiplication is needed. If the number is immediately followed by a letter or `_`, as in `2x`, we push `Token::Multiply` after the number, so the parser sees `2 * x`. The exceptions are the angle units `Deg` and `Rad`: in `30Deg`, the unit describes the number and isn't something to multiply by.

```rust
impl<'src> Tokenizer<'src> {
    fn read_number(&mut self) -> Result<Token, String> {
        let start = self.pos as u32;
        let mut dot_seen = false;
        let mut digit_seen = false;

        while let Some(byte) = self.current() {
            if byte.is_ascii_digit() {
                digit_seen = true;
                self.advance();
            } else if byte == b'.' && !dot_seen {
                dot_seen = true;
                self.advance();
            } else if byte == b'.' {
                return Err(invalid_second_dot_error(self.src, start, self.pos));
            } else {
                break;
            }
        }
        if !digit_seen {
            return Err(no_digit_error());
        }
        self.read_exponent();
        Ok(Token::Number {
            start,
            end: self.pos as u32,
        })
    }
}
```

`read_number()` first saves the current position as `start`. It then consumes digits and at most one decimal point, so `5`, `3.14`, `.5` and `5.` are all valid. Two flags track what has been read:

- `dot_seen`: tracks whether a `.` has been seen. A second `.`, as in `1.2.3`, is an error:
    
    ```rust
    fn invalid_second_dot_error(src: &str, start: u32, pos: usize) -> String {
        format!(
            "Invalid number: Unexpected second '.' in '{}'",
            &src[start as usize..=pos]
        )
    }
    ```
    
- `digit_seen`: tracks whether a digit has been sene. A bare `.` with no digits is an error:
    
    ```rust
    fn no_digit_error() -> String {
        "Invalid number: Expected at least one digit".to_string()
    }
    ```
    

The loop stops at the first byte that is neither a digit nor a `.`. Next, `read_exponent()` consumes a scientific notation suffix such as `E3` or `E-3`, if there is one:

```rust
impl<'src> Tokenizer<'src> {
    fn read_exponent(&mut self) {
        if self.current() != Some(b'E') {
            return;
        }
        let mut i = self.pos + 1;
        if matches!(self.bytes().get(i).copied(), Some(b'+' | b'-')) {
            i += 1;
        }
        if !self.bytes().get(i).is_some_and(|b| b.is_ascii_digit()) {
            return;
        }
        while self.bytes().get(i).is_some_and(|b| b.is_ascii_digit()) {
            i += 1;
        }
        self.pos = i;
    }
}
```

The result is a `Token::Number` holding only the `start` and `end` byte offsets. The text isn't converted to an `f64` here; that happens later, in the parser.

```rust
fn is_variable(c: u8) -> bool {
    c.is_ascii_alphanumeric() || c == b'_'
}
```

`is_variable()` returns `true` for ASCII letters, digits and `_`, the characters that can appear in a variable name. A name can't _start_ with a digit, because `tokenize()` treats a leading digit as the start of a number.

```rust
impl<'src> Tokenizer<'src> {
    fn peek_hash(&self) -> u64 {
        let mut hash = hash::EMPTY;
        let mut i = self.pos;
        while let Some(&byte) = self.bytes().get(i) {
            if !is_variable(byte) {
                break;
            }
            hash = hash::update(hash, byte);
            i += 1;
        }
        hash
    }
}
```

`peek_hash()` computes the hash of the name starting at `pos`, using the functions from `hash.rs`. It uses its own index, `i`, and takes `&self`, so the tokenizer's position doesn't change and the name can still be read normally afterwards.

We compare the result with `KW_DEG` and `KW_RAD`, the precomputed hashes of `Deg` and `Rad`:

```rust
pub const KW_DEG: u64 = keyword_hash(b"Deg");
pub const KW_RAD: u64 = keyword_hash(b"Rad");
```

These two are defined in the lexer because `tokenize()` needs them to decide about implicit multiplication. Because the whole name is hashed, `30Deg` is recognized as a unit, while `2Degrees` is treated as `2 * Degrees`.

```rust
                b'a'..=b'z' | b'A'..=b'Z' | b'_' => {
                    tokens.push(self.read_variable());
                }
```

If the byte is an ASCII letter or `_`, we call `read_variable()` to read the whole name and push the resulting token. A name can't start with a digit, because a leading digit is handled by the number branch above.

```rust
impl<'src> Tokenizer<'src> {
    fn read_variable(&mut self) -> Token {
        let start = self.pos as u32;
        let mut hash = EMPTY;
        let mut subscript = false;
        let mut dot_seen = false;

        while let Some(byte) = self.current() {
            if is_variable(byte) {
                hash = update(hash, byte);
                self.advance();
                if hash == keyword_hash(b"log_") {
                    subscript = true;
                }
            } else if subscript
                && !dot_seen
                && byte == b'.'
                && self.peek_next().is_some_and(|b| b.is_ascii_digit())
            {
                dot_seen = true;
                hash = update(hash, byte);
                self.advance();
            } else {
                break;
            }
        }

        Token::Variable {
            start,
            end: self.pos as u32,
            hash,
        }
    }
}

fn peek_next(&self) -> Option<u8> {
	self.bytes().get(self.pos + 1).copied()
}
```

`read_variable()` saves the current position as `start`, then consumes bytes for as long as `is_variable()` returns `true`. That includes digits after the first character, so `x9` is a single variable rather than `x * 9`. The loop stops at the first byte that isn't a letter, digit or `_`.

While reading, each byte is fed into `hash::update()`, which builds up the FNV-1a hash of the name. The result is a `Token::Variable` holding the `start` and `end` offsets and the `hash`.

#### Decimal bases in `log_`

A logarithm base can be any positive real number other than 1, so `log_2.5(8)` is valid and the lexer has to keep `2.5` inside the name. Normally a `.` isn't a variable character, so `log_2.5` would otherwise split into `Variable(log_2)` followed by `Number(.5)`, and the parser would reject the leftover `.5` as a trailing token.

To prevent this, `read_variable()` tracks two extra flags:

- `subscript`: becomes `true` once the bytes read so far hash to `KW_LOG_PREFIX`, the compile-time hash of `log_`. The running hash starts at the first byte of the name, so it can only equal this value when the name begins with `log_`. Once set, it stays set.
- `dot_seen`: makes sure at most one `.` is absorbed.

A `.` is added to the name only when **all** of these hold: the name is a `log_` subscript, no `.` has been absorbed yet, the current byte is a `.`, and the byte right after it is an ASCII digit. The last check is a one-byte lookahead using `peek_next`, which returns the byte after `pos` or else `None`

|Input|Variable token|Left over|
|---|---|---|
|`log_2.5(8)`|`log_2.5`|`(8)`|
|`log_.5(8)`|`log_.5`|`(8)`|
|`log_2.(8)`|`log_2`|`.` → "Expected at least one digit" error|
|`log_2.5.3(8)`|`log_2.5`|`.3` → trailing token error|
|`log_2+3`|`log_2`|`+3` (the `+` is never absorbed)|
|`x.5`|`x`|`.5` (only `log_` names accept a dot)|

`root_` deliberately doesn't get this treatment. The index of an n-th root is an integer ≥ 2 in standard mathematics, so `root_2.5(8)` is rejected: it lexes as `root_2` followed by `.5`, and the parser reports a trailing token. Negative exponents inside a base, such as `log_1E-3`, aren't supported either, because `-` isn't a variable character.

The parser needs no changes for this. `parse_subscript()` re-tokenizes the text after `log_`, and `2.5` simply becomes a normal `Number` token.

The name itself isn't copied. The parser can get it from the source using the offsets. The parser compares the `hash` with precomputed keyword constants such as `KW_SIN` and `KW_PI`, which it defines using `keyword_hash()`, to recognize built-in functions and constants. Comparing one `u64` is cheaper than comparing strings.

```rust
                b'+' => {
                    self.advance();
                    tokens.push(Token::Plus);
                }

                b'-' => {
                    self.advance();
                    tokens.push(Token::Minus);
                }

                b'*' => {
                    self.advance();
                    tokens.push(Token::Multiply);
                }

                b'/' => {
                    self.advance();
                    tokens.push(Token::Divide);
                }

                b'^' => {
                    self.advance();
                    tokens.push(Token::Exponent);
                }

                b'(' => {
                    self.advance();
                    tokens.push(Token::LeftParenthesis);
                }

                b')' => {
                    self.advance();
                    tokens.push(Token::RightParenthesis);
                }

                b'!' => {
                    self.advance();
                    tokens.push(Token::Factorial);
                }

                b'=' => {
                    self.advance();
                    tokens.push(Token::Equals);
                }
```

The remaining operators each map one byte to one token. For each, we call `advance()` to move past the byte, then push the matching token:

|Byte|Token|
|---|---|
|`+`|`Token::Plus`|
|`-`|`Token::Minus`|
|`*`|`Token::Multiply`|
|`/`|`Token::Divide`|
|`^`|`Token::Exponent`|
|`(`|`Token::LeftParenthesis`|
|`)`|`Token::RightParenthesis`|
|`!`|`Token::Factorial`|
|`=`|`Token::Equals`|

These tokens carry no extra data, because the token type is all the parser needs. Unlike numbers and variables, they don't store offsets into the source.

The tokenizer doesn't decide what these symbols mean. For example, `-` becomes `Token::Minus` whether it is subtraction (`3-2`) or negation (`-2`). The parser decides which one it is from the position of the token.

```rust
                _ => {
                    let character = self.src[self.pos..].chars().next().unwrap();
                    return Err(unknown_character_error(character));
                }
```

```rust
fn unknown_character_error(character: char) -> String {
    format!("Unknown character: '{}'", character)
}
```

Any byte that didn't match an earlier arm is not part of the language, so `tokenize()` stops with an error.

To report the offending character, we take the rest of the source from `pos` with `self.src[self.pos..]`, read its first character with `.chars().next()`, and pass it to `unknown_character_error()`. We work with a `char` instead of the raw byte because a character such as `π` takes several bytes in UTF-8, and a single byte of it would be meaningless in the message.

The `unwrap()` can't fail here. `current()` has just returned a byte, so at least one character remains. Slicing at `pos` is also safe, because every byte the tokenizer consumes is ASCII, so `pos` always lies on a character boundary.

The error is returned immediately. `tokens` then holds only the tokens read before the error, so it shouldn't be used.

## Putting it together

Let's run an example through the tokenizer:

```txt
2x * sin(pi) + 3
```

Whitespace is skipped, and every other piece becomes a token. Offsets are byte positions in the input, and the `hash` field of each variable is left out here:

|Token|Source text|
|---|---|
|`Number { start: 0, end: 1 }`|`2`|
|`Multiply`|`*` (inserted by the lexer)|
|`Variable { start: 1, end: 2 }`|`x`|
|`Multiply`|`*`|
|`Variable { start: 5, end: 8 }`|`sin`|
|`LeftParenthesis`|`(`|
|`Variable { start: 9, end: 11 }`|`pi`|
|`RightParenthesis`|`)`|
|`Plus`|`+`|
|`Number { start: 15, end: 16 }`|`3`|
|`EndOfFile`||

There are two `Multiply` tokens. The second one comes from the `*` in the input. The first has no source text. The lexer added it because the number `2` is directly followed by the name `x`.

Notice also that `sin` and `pi` are both plain `Variable` tokens. The lexer doesn't know that one is a function and the other a constant. It only records each name's position and hash, and leaves the meaning to the parser.

## Summary

- `hash.rs` turns names into `u64` hashes, at compile time for keywords and at runtime for the input.
- The lexer splits the input into tokens in a single pass over the bytes. Numbers and variables store offsets into the source instead of copies of the text.
- Implicit multiplication (`2x`) is added by the lexer, except before the angle units `Deg` and `Rad`.
- Names starting with `log_` may contain one decimal point, so decimal logarithm bases like `log_2.5(8)` stay in a single `Variable` token.
- Invalid input, such as an unknown character or a malformed number, is reported with an error as soon as it is found.

In Part 2, we look at the parser. It takes this stream of tokens and builds a tree that shows how the expression is structured, for example that `2x * sin(pi) + 3` means "add 3 to the product of `2`, `sin(pi)` and `x`".
