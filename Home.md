# Basics
## Main Function
Every Rust program has a __main function__:
```rust
// Comments are written like this
// This is Global Scope

fn main () {
  /* Comments are also written like this
     This is main function Scope */
}
```

# Projects with comments
### Guessing Game
<details>
<summary>Code</summary>

```rust
use std::io; //from standard library std import the input-output library
use std::cmp::Ordering; //enum (variants --> Less, Greater, Equal)
use rand::Rng; //--> Cargo.toml [dependencies]

//creating the main function
//no parameters in ()

fn main() {
    println!("Guess the number!");

    //creating the immutable variable for the secret number
    //calling the thread_rng() method on rand create
    //using the .gen_range associated function to determine the range
    //range syntax is (begin..=end) inclusive on both
    let secret_number = rand::thread_rng().gen_range(1..=100);

    //printing the secret number to check if it's working
    //needs to be deleted/commented befor final deployment
    println!("Secret number is: {secret_number}");

    //creating a loop
    loop {
        println!("Please input your guess.");

        //let is to create a variable (in Rust, variables are immutable by default)
        //mut is to make the variable mutable
        //guess is the variable name
        //the syntax one::two means "two is an associated function of the one element"
        let mut guess = String::new(); //this line means "we're creating a mutable variable called guess, wich is a new instance of a String"

        //the following can be written on a single line
        io::stdin()
            .read_line(&mut guess) //& is taking a reference of the guess variable
            .expect("Failed to read line"); //handles errors

        //read_line returns a Result type wich can be of various types (variants): Ok and Err
        //Result type says to compiler we can have an error doing the associated operation
        //not putting .expect method causes an error when compiling because Rust warns we're not handling possible errors

        //Rust cannot compile unless we convert guess String into integer
        //that's because we're trying to compare two different types
        //this is "shadowing": reusing the same variable name instead of creating new one
        //guess is the original variable
        //.trim() method on String deletes whitespaces on begin and end (must, if we want to convert to u32)
        //u32 is a container for numerical data (user press ENTER, guess is like "5\n", u32 doesn't accept "\n")
        //parse() convert one type into another, syntax is "let variable: newtype"//
        //.expect() returns the number we want on Ok, and the error message on Err
        
        //let guess: u32 = guess.trim().parse().expect("Please type a number!"); FIRST ATTEMPT, REFINED DOWN HERE
        //can be written with a match expression instead of .expect(), as:
        let guess: u32 = guess.trim().parse() {
            Ok(num) => num; //returns the number obtained by converting
            Err(_) => continue; //(_) is for anytype, continue goes for the next iteration of the loop
        };

        
        println!("You guessed: {guess}");

        //comparing guess to secret number
        //calling cmp method (compares two values, can be called on anything comparable)
        //match is used to distinguish next command based on conditions
        //this means: "compare (cmp) guess variable with a & of secret_number, than match =>command with corresponding Ordering::return"
        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => {
                println!("You win!");
                break; //exiting the loop on correct answer
            }
        }
    }
}
```
</details>

# Useful resources
[Main Terminal commands](https://github.com/farenheith27/Rust_Book_Projects/wiki/Terminal)

[Types](https://github.com/farenheith27/Rust_Book_Projects/wiki/Types)
