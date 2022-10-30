# Ten presente estos comandos en rust
## *** cargo build ***
## *** cargo test ***
## *** cargo run ***
## *** tree . ***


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