>[!note]
>When referring to ```in directory```, means it operates into the directory choosen with ```cd``` command
# Installing Rust
| System | Function | Command |
| - | - | - |
| MacOS/Linux | ```$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf \| sh``` | Install rustup |
| Windows | _see Rust Book for reference_ | - |
| - | ```rustc —version``` | Checks for Rust version |
| Windows CMD | ```echo %PATH%``` | Checks if Rust is in PATH system variable |
| PowerShell | ```echo $env:Path``` | Checks if Rust is in PATH system variable |
| MacOS/Linux | ```echo $PATH``` | Checks if Rust is in PATH system variable |
| - | ```rustup update``` | Updates Rust |
| - | ```rustup self uninstall``` | Uninstalls Rust |
| - | ```rustup doc``` | Opens local documentation on browser |

# bash Terminal commands
| Function | Command |
| --- | --- |
| Change directory | ```cd``` _directory_ |
| Main | ```cd ~``` |
| Create folder in directory | ```mkdir``` _name_ |
| Create file in directory | ```touch``` _name_ |

# bash Cargo commands
| Function | Command | Notes |
| --- | --- | --- |
| Create new project | ```cargo new``` | Create new project folder with ```main.rs``` Hello World! file, ```Cargo.toml```, ```.gitignore```... | Build project in directory | ```cargo build``` | Builds without running |
| Check for compiling errors in directory | ```cargo check``` | Looks for errors without building |
| Run project in directory | ```cargo run``` | Builds and run project |
