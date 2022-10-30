# Ten presente estos comandos en rust
*** cargo build ***
*** cargo test ***
*** cargo run ***
*** tree . ***
## Prueba tu codigo
***https://play.rust-lang.org/***
***https://crates.io/***
***https://doc.rust-lang.org/cargo/guide/***
## Sintaxis y Semántica
### Esta sección divide a Rust en pequeños pedazos, uno para cada concepto. Si deseas aprender Rust de abajo hacia arriba, leer esta sección en orden es una muy buena forma de hacerlo. Estas secciones forman una referencia para cada concepto, si estas leyendo otro tutorial y encuentras algo confuso, puedes encontrarlo explicado en algún lugar de esta sección.
***https://goyox86.gitbooks.io/el-libro-de-rust/content/syntax-and-semantics.html***
## Rust Proyectos
## Aprende Rust
### ¡Bienvenido! Esta sección tiene unos pocos tutoriales que te enseñarán Rust a través de la construcción de proyectos. Obtendrás una visión general, pero también le echaremos un vistazo a los detalles. Si prefieres una experiencia más al estilo ‘de abajo hacia arriba’, echa un vistazo a [Sintaxis y Semántica](https://goyox86.gitbooks.io/el-libro-de-rust/content/syntax-and-semantics.html).
***https://goyox86.gitbooks.io/el-libro-de-rust/content/learn-rust.html***

### code 0001
```
fn main() {
    let _nombre = "Darko";
    let edad = 48;
    let _peso = 83.245;
    let _direccion = "Calle los manzanos 345 Lima";
    let _titulo = "Ghost Buster";
    let año = 1984;

    let mut _rating_avg = (edad + año) / 2000;

    const _GOOD_MOVIE_LIMIT: f32 = 7.5;

    let mut value = String::default();
    for x in 65..68 {
        value.push(x as u8 as char);
    }
    // value: "ABC"
    println!("{}", _nombre);
    println!("{}", _direccion);
    println!("{}", _titulo);
}
```

# CODE 0002
```
extern crate rand;

use std::io;
use std::cmp::Ordering;
use rand::Rng;

fn main() {
    println!("Adivina el numero!");

    let numero_secreto = rand::thread_rng().gen_range(1..=101);

    loop {
        println!("Por favor introduce tu corazonada.");

        let mut corazonada = String::new();

        io::stdin().read_line(&mut corazonada)
            .ok()
            .expect("Fallo al leer linea");

        let corazonada: u32 = match corazonada.trim().parse() {
            Ok(num) => num,
            Err(_) => continue,
        };

        println!("Tu corazonada fue: {}", corazonada);

        match corazonada.cmp(&numero_secreto) {
            Ordering::Less    => println!("Muy pequeño!"),
            Ordering::Greater => println!("Muy grande!"),
            Ordering::Equal   => {
                println!("Haz ganado!");
                break;
            }
        }
    }
}

```