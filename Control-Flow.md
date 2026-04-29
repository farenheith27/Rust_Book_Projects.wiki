[```if else```](https://github.com/farenheith27/Rust_Book_Projects/tree/main/branches)<br>
[```loop```](https://github.com/farenheith27/Rust_Book_Projects/tree/main/loops)<br>
[```while``` and ```for```](https://github.com/farenheith27/Rust_Book_Projects/tree/main/conditional_loops)<br>
# Definition
>The ability to run some code depending whether a condition is ```true``` or run some code repeatedly while a condition is ```true```

| ```if() {} else {}``` | ```loop {}``` | ```while() {}``` | ```for x in y {}``` |
| - | - | - | - |
| Branches code depending on conditions: runs ```if``` block when ```()``` condition is ```true``` and ```else``` block when ```false```| Executes a ```{}``` block forever or until stopped | Executes a ```{}``` block as long as ```()``` condition is ```true``` | Executes a ```{}``` block of code, moving ```x``` into ```y``` range of elements, stopping when range is done |

# ```if``` expressions
* ```if (condition) {code}``` needs a [```bool``` type](https://github.com/farenheith27/Rust_Book_Projects/wiki/Types#boolean-type) condition to check
  * Can be read as:
  > _If this condition is met, run this block of code. If not, do not run this block of code_
* __ARMS__: Blocks of code associated with the conditions in ```if``` expressions
* Conditions **must be ```bool```**
>[!warning]
>Rust will not try to convert non-```bool``` types into ```bool```
```rust
// The following will not compile due to a “mismatched types” error
fn main() {
    let number = 3;

    if number {
        println!("number was three");
    }
}
```
* ```else {code}``` expressions are optional
  * Can be read as:
  >_If the condition is not met, run this block of code instead_

## Multiple conditions
* It’s possible to nest ```if else``` expressions
>[!warning]
>Program will only execute the **first** true condition found in order

Multiple conditions can be handled more efficiently with [```match``` construct]()

## Using ```if``` in a ```let``` statement
Because ```if``` is a [expression](https://github.com/farenheith27/Rust_Book_Projects/wiki/Functions#statements-and-expressions), is possible to assign the outcome to a variable.<br>
* The value assigned depends on which arm of the ```if``` expression runs
* Potential values of arms **must be the same [type](https://github.com/farenheith27/Rust_Book_Projects/wiki/Types)**
```rust
// Compiling this will result in a “`if` and `else` have incompatible types” error
fn main() {
    let condition = true;

    let number = if condition { 5 } else { "six" };

    println!("The value of number is: {number}");
}
```
> **```from Rust Book:```** <br>
> _```Rust wouldn’t be able to do that if the type of number was only determined at runtime; the compiler would be more complex and would make fewer guarantees about the code if it had to keep track of multiple hypothetical types for any variable.```_

# ```loop```

### Keywords
| Keyword | Use | Example |
| - | - | - |
| ```if() {} else {}``` | Runs the first ```{}``` if ```()``` condition is ```true```, and runs the second ```{}``` if false | ```if(1<2) {println!(“Alright”);} else {println!(“Something’s wrong”);}``` |
| ```loop {}``` | Runs the ```{}``` code forever or until stopped. Most terminals support ```CTRL + C``` to interrupt a program stuck in a loop | ```loop {println!(“Neverending”);}``` |
| ```’```label | Assign a label to a loop to disambiguate between multiple loops | ```’counter: loop {let mut x = 0;}``` | 
| ```break``` | Immediatly stops a loop | ```break;``` |
| ```break``` expression | Return the expression when stopping the loop | ```break counter * 2;``` |
| ```continue``` | Skips the remaining code in the block and jumps to the next iteration | ```continue;``` |
| ```while() {}``` | Runs ```{}``` as long as ```()``` is ```true``` | ```while x < 3 {x += ;}```|
| ```for``` x ```in``` y ```{}``` | Iterate x through y, runs ```{}``` as long as x remains in y range | ```for a in [1, 2, 3] {println!(“{x}”);}``` |
| ```(x..y)``` | Defines a range of values from x to y included | ```for x in (1..4) {println!(“{x}”);}``` |
| ```.rev()``` | Reverse the range defined before | ```for x in (1..4).rev() {println!(“{x}”);}``` |