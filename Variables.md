# Variables
[/variables](https://github.com/farenheith27/Rust_Book_Projects/tree/main/variables)
## Mutability
By default, variables are **immutable**. <br>
That means, once a value is assigned, can’t be changed.

Variables can be made mutable with ```mut```. Anyay, it’s still not allowed to change their type.
```rust
// Compiling this will result in a “mismatched types” error
fn main() {
  let mut spaces = “   “;
  spaces = spaces.len(); // .len() return the length of a string
}
```

## Shadowing
It’s possible to declare a new variable with the same name as a previous variable.
Compiler will see the new variable instead of the old one until either itself is _shadowed_ or the scope in which it was declared ends.
```rust
fn main() {
    let x = 5;

    let x = x + 1;

    {
        // New x will shadow the previous x inside this specific scope
        let x = x * 2;
        println!("The value of x in the inner scope is: {x}");
    }

    // Back to the main scope, value of x returns being the first one declared
    println!("The value of x is: {x}");
}

```
**Shadowing allows for variable manipulation while keeping them immutable.** <br>
Previous code:
```rust
// Compiling this will result in a “mismatched types” error
fn main() {
  let mut spaces = “   “;
  spaces = spaces.len(); // .len() return the length of a string
}
```
New code:
```rust
// This will compile
fn main() {
  let spaces = “   “;
  let spaces = spaces.len();
}
```

### Commands
| Command | Use | Example |
| - | - | - |
| ```let``` | Declare a new **immutable** variable | ``` let v = 5; ``` |
| ```mut``` | After ```let```, makes the variable mutable | ``` let mut v = 5; ``` |

# Constants
## Constants features
* ```mut``` is not allowed
* Type of value **must be declared**
* Can be declared in Global Scope
```rust
MINUTES_IN_ONE_HOUR: u32 = 60;

fn main (){
  println!(MINUTES_IN_ONE_HOUR);
}
```
* Can be set to an expression, *but not an expression which values can be decided at runtime*
```rust
// WRONG: the value of the expression is computed at runtime, not at compile time
MINUTES_IN_X_HOUR: u32 = 60 * x;

fn main (){
  let mut x = 5;
  println!(MINUTES_IN_X_HOUR);
}
```

```rust
// CORRECT: constant value is defined at compile time
MINUTES_IN_FIVE_HOUR: u32 = 60 * 5;

fn main (){
  println!(MINUTES_IN_FIVE_HOUR);
}
```

Constants are valid for the entire time a program runs, within the scope in which they were declared.

### Commands
| Command | Use | Example |
| - | - | - |
| ```const``` | Declare a new constant | ``` const c = 5; ``` |