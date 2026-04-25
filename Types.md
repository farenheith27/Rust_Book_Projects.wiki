# Scalar Types
## Integer Types
| Length	| Signed	| Unsigned |
|---|---|---|
| | from $−(2^{n − 1})$ to $2^{n − 1} − 1$ inclusive | from $0$ to $2^n - 1$ |
| 8-bit	| i8	| u8 |
| 16-bit	| i16	| u16 |
| 32-bit	| i32	| u32 |
| 64-bit	| i64	| u64 |
| 128-bit	| i128	| u128 |
| architecture dependent	| isize	| usize |

## Integer Literals
> Allows a type suffix to designate the type

| Number literals | Examples |
|---|---|
| Decimal | 98_222 |
| Hex | 0xff |
| Octal | 0o77 |
| Binary | 0b1111_0000 |
| Byte (u8 only) | b'A' |

## Floating-Point Types
| Length	| Signed	|
|---|---|
| | from $−(2^{n − 1})$ to $2^{n − 1} − 1$ inclusive |
| 32-bit	| f32	|
| 64-bit (standard)	| f64	|

## Boolean Type
| Value | Name |
|---|---|
| true - false | bool |

## Character Type
| Value | Name |
|---|---|
| ' ' | char |

# Compound Types
## Tuple Type
* Fixed lenght
```rust
let tup: (i32, f64, u8) = (500, 6.4, 1);
```
* To get individual values, we can destructure the tuple
```rust
let tup = (500, 6.4, 1);
let (x, y, z) = tup;
```
* Or access by index
```rust
let x: (i32, f64, u8) = (500, 6.4, 1);

let five_hundred = x.0;
let six_point_four = x.1;
let one = x.2;
```

## Array and Vector Types
* Fixed length
  * _Vectors_ are allowed to grow or shrink in size
* Every element **must be the same type**
```rust
let array = [1, 2, 3, 4, 5];
```
```rust
let array = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];
```
* Alternative declarations
  * [type, number of elements]
  * [value in each element, number of elements]
```rust
let array = [i32, 5];
```
```rust
let array = ["hello", 5];
```
