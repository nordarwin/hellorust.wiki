# **PROYECTO: CALCULADORA CIENTIFICA**
# Curso de Introducción a Rust
# 1. [Primer Programa](#Topic-title-0)
## _by Darwin Gomez_

# Proyecto
## 1 Cargo y Manejo de Paquetes
## 2 Obtener datos del usuario
## 3 Operaciones Matematicas Basicas de Rust
## 4 Un poco de regex

# Cargo y  Dependencias

```
fn main() {
    let re = Regex::new(r"(\d+)\s?\+\s?(\d+)").unwrap();

    loop {
        let mut expresion = String::new();
        println!("Escribe tu suma :");
        std::io::stdin().read_line(&mut expresion).unwrap();
        let caps = re.captures(expresion.as_str()).unwrap();
        let izquierda: i32 = caps.get(1).unwrap().as_str().parse().unwrap();
        let derecha: i32 = caps.get(2).unwrap().as_str().parse().unwrap();
        let suma = izquierda + derecha;
        println!("Resultado: {}", suma);
    }
}
```
