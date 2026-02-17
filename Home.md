# Official documentation of C--
 
# Tools that we use in our project

GTK - FREE OPENSOURCE TOOLKIT USED FOR CREATING GRAPHICAL USER INTERFACES

RUST - SYSTEMS PROGRAMMING LANGUAGE SIMILAR TO C, C++

# Basics of Rust

Additional to this you can check out the official doc of rust 
https://doc.rust-lang.org/std/

## Variables

Variables in Rust are immutable by default.

```rust
let x = 10;
```

To make a variable mutable:

```rust
let mut x = 10;
x = 20;
```

Basic types:

```rust
let integer: i32 = 5;
let float: f64 = 3.14;
let boolean: bool = true;
let character: char = 'a';
let text: &str = "Hello";
```

---

## Constants

Constants are declared using `const` and must have an explicit type.

```rust
const MAX_SIZE: i32 = 100;
```

Characteristics:
- Always immutable
- Written in uppercase by convention
- Must have an explicit type

---

## Cycles (Loops)

### Infinite loop

```rust
loop {
    println!("Infinite loop");
}
```

### While

```rust
let mut x = 0;

while x < 5 {
    println!("{}", x);
    x += 1;
}
```

### For

```rust
for i in 0..5 {
    println!("{}", i);
}
```

---

## Structs

Rust does not use traditional classes.  
It uses `struct` to define data structures.

```rust
struct Person {
    name: String,
    age: u32,
}
```

---

## Objects (Instances)

```rust
let person = Person {
    name: String::from("Miguel"),
    age: 21,
};
```

Associated methods:

```rust
impl Person {
    fn greet(&self) {
        println!("Hello, my name is {}", self.name);
    }
}
```

---

## Arrays

Fixed-size array:

```rust
let numbers = [1, 2, 3, 4, 5];
```

Array with explicit type:

```rust
let numbers: [i32; 5] = [1, 2, 3, 4, 5];
```

Accessing elements:

```rust
println!("{}", numbers[0]);
```

---

## Vectors

Dynamic structure commonly used in compiler development.

```rust
let mut tokens: Vec<String> = Vec::new();
tokens.push(String::from("INT"));
```

---

# Basics of GTK (gtk-rs)

GTK is a free and open-source toolkit for creating graphical user interfaces.  
In Rust, it is used through the `gtk-rs` bindings.

---

## Dependency in Cargo.toml

```toml
[dependencies]
gtk = { package = "gtk4", version = "0.7" }
```

---

## Basic Window

```rust
use gtk::prelude::*;
use gtk::{Application, ApplicationWindow};

fn main() {
    let app = Application::builder()
        .application_id("com.ide_cminusminus.app")
        .build();

    app.connect_activate(|app| {
        let window = ApplicationWindow::builder()
            .application(app)
            .title("IDE C--")
            .default_width(800)
            .default_height(600)
            .build();

        window.show();
    });

    app.run();
}
```

---

## Basic Button

```rust
use gtk::prelude::*;
use gtk::{Application, ApplicationWindow, Button};

fn main() {
    let app = Application::builder()
        .application_id("com.ide_cminusminus.app")
        .build();

    app.connect_activate(|app| {
        let window = ApplicationWindow::builder()
            .application(app)
            .title("IDE C--")
            .default_width(800)
            .default_height(600)
            .build();

        let button = Button::with_label("Compile");

        button.connect_clicked(|_| {
            println!("Compiling...");
        });

        window.set_child(Some(&button));
        window.show();
    });

    app.run();
}
```