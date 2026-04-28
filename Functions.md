# Main function
Entry point of many programs.
```rust
fn main() {
  println!(“Hello World!”);
}
```
# Functions
* Can be called inside other functions
* There’s not need to be defined before the calling
```rust
// Because Rust compiles before running, the following is allowed

fn main() {
  another_function();
}

fn another_function() {
  println!(“This is a function”);
}
```
* Lines executes in appearance order anyway

## Parameters and Arguments
A function can have **parameters** to work with.
* PARAMETERS: Special variables that are part of a function’s signature
* ARGUMENTS: Concrete values assigned to parameters

When defining functions, parameters type **must be declared**.
```rust
fn function(value: i32, unit: char) {
  println!(“{value} {unit}”);
}
```

Giving arguments to a function:
```rust
fn function(value: i32, unit: char) {
  println!(“{value} {unit}”);
}

fn main() {
  function(23, ‘h’);
}
```

## Statements and Expressions
* STATEMENTS: Instructions that performs actions and do not return a value
* EXPRESSIONS: Return a value

* Functions and variables declaration are statements <br>
  * Because statements do not return a value, it’s not allowed to assign a ```let``` statement to another ```let``` statement.

```rust
// Compiling this will result in an “expected expression” error
fn main() {
  let x = (let y = 5);
}

// let y = 5 do not return a value, so there’s no value for x to bind to
```
* Functions and macros call are expressions
```rust
fn main() {
  let x = {
    let y = 3;
    y + 1};
  }

// The {} block returns a value, so there’s a value for x to bind to
```
* Functions can return values to the code which calls them
  * Return values are not named
  * Return values type must be declared when defining the function
```rust
fn five() -> i32 {
  5
}

fn main() {
  let x = five();
}
```

| Statements | Example | Expressions | Example |
| - | - | - | - |
| Perform an action | ```let x = 5;``` | Returns a value | ```x + 1``` |
| Ends with semicolons | ```let x = { 5 + 1 };``` | Do not ends with semicolons | ```5 + 1``` |

### Keywords
| Keyword | Use | Example |
| - | - | - |
| ```fn``` | Declares a new function with ```()``` parameters and ```{}``` body | ```fn main() {}``` |
| ```->``` | Specifies the type for the value returned by the function | ```fn number() -> i16 { 4 }``` |