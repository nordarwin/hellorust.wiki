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
use regex::Regex;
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

## explicacion
Puedo ver tu cara, ya lo se, no te preocupes, me quedaré contigo hasta que lo tengamos hayamos entendido todo, vamos paso por paso.

la línea use regex::Regex; sirve para importar una librería, en este caso Regex
***
let re = Regex::new(r"(\d+)\s?\+\s?(\d+)").unwrap(); es una variable que contiene un Regex, fijate como no definimos el tipo, por que en este caso es obvio que es tipo Regex, a veces no será obvio, el compilador se asegurara de hacernoslo saber
***
El Regex (\d+)\s?\+\s?(\d+) es sencillo, y aunque este no es un tutorial de Regex, te puedo decir que básicamente busca un patrón de la forma “Número, puede haber un espacio, signo de +, puede haber un espacio, Número” el trabajo de nuestro código es sumar los dos números, si quieres aprender regex te recomiendo el curso de platzi al respecto (con el que yo mismo aprendí sobre Regex https://platzi.com/cursos/expresiones-regulares/)
***
loop { inicia un bucle infinito, el equivalente de un while True: en python
***
let mut expresion = String::new(); Inicializamos una variable de tipo string, implícita, vacía con una cosilla muy interesante, tiene un mut este mut quiere decir que podemos modificar esa variable y es que si, las variables en Rust no se pueden modificar a menos que pongamos el mut, una de las tantas particularidades del lenguaje que lo hace increíble
***
std::io::stdin().read_line(&mut expresion).unwrap(); Esta línea Lee lo que escribamos en la consola y devuelve el resultado a expresion, por cierto, ¿ves ese .unwrap()? es parte de la magia de rust, .read_line(&mut expresion) puede devolvernos o un error o un valor de string, el .unwrap() toma la respuesta positiva en caso de que todo haya salido bien.
***
let caps = re.captures(expresion.as_str()).unwrap(); es una variable que ejecuta los match del regex en expresion, de nuevo, tomamos solo el valor sin error.
***
let izquierda: i32 = caps.get(1).unwrap().as_str().parse().unwrap(); Tomamos el valor de la izquierda (o el primer número) con caps.get(1).unwrap() luego eso lo pasamos a str (no confundir con String) con .as_str() luego con .parse() lo pasamos a i32 (entero de 32 bits) y con .unwrap() sacamos solo el valor sin error. Nótese que en este caso el tipo de la variable SI es necesario por que el .parse() devuelve tipos genéricos
***
Hacemos lo mismo con el valor derecho
***
let suma = izquierda + derecha; Guardamos la suma en una nueva variable, de nuevo no es necesario el tipo, por que es una suma entre i32. Entre las operaciones matemáticas que podemos hacer están: Suma (+), Resta (-), Multiplicación (*), División (/) y módulo(%).
***
println!("Resultado: {}", suma); Mostramos el resultado y el código se repite, para salir podemos presionar “CTRL + C”
Esto es solo el principio, en las próximas semanas estaré subiendo mas contenido sobre Rust. Ahora el reto para ti, cambia el código para que soporte restas, estoy seguro que puedes hacerlo, ¡comparte tu respuesta en la caja de comentarios!


***
# BASICOS PARA HACER APLICACIONES
Es momento de desarrollar tu primera gran aplicación en Rust. Eres libre de idear y programar una aplicación de consola como una calculadora o un calendario. Para esto, ten presenta algunos consejos:

Utilización de dependencias en Rust
Explora la [gran cantidad de dependencias](https://crates.io/) que tiene Rust en su repositorio para encontrar las que necesites para tu app.

Algunas dependencias interesantes:

[Expresiones regulares](https://crates.io/crates/regex)
[Manejo de fechas](https://crates.io/crates/date)
[Generar números aleatorios](https://crates.io/crates/rand)
Recuerda [agregar la dependencia](https://platzi.com/clases/3077-rust-basico/48990-cargo-dependencias/) en el archivo Cargo.toml para su posterior descarga e importarla con use.

````
use regex::Regex;

fn main() {
    // ...
}
````

Cada dependencia tiene su propia documentación para que sepas cómo utilizarla.

## Conversiones de datos en Rust
Veamos algunas formas de convertir datos en Rust que te servirá de ahora en adelante.

String a entero
Hay varias formas de declarar una variable del tipo String:

````
let nombre = "123".to_string();

let nombre: String = "123".to_string();

let nombre = String::from("123");

let mut nombre: String = String::new();
nombre = "123".to_string();
````
Conviértelo a número entero con parse(), pero teniendo en cuenta de borrar los espacios en blanco con trim() para evitar inconvenientes y capturar los errores con unwrap().
````
let number: i32 = nombre.trim().parse().unwrap();
println!("{}", number+1);
````
#String vs. &str
Recuerda que el tipo de dato String permite manipular una cadena de texto, mientras que el tipo de dato &str contiene la referencia a un String, pero solo contiene su valor.
Cuando le asignas a una variable un valor con dobles comillas "", las mismas crean un &str, por esto utilizamos to_string() para que retorne el tipo de dato en formato String y poder manipularlo. Y por este mismo motivo necesitas un String para hacer un .trim().parse() y convertir la variable al tipo entero.

Para convertir un String a &str, solo agrega el & (Ampersand) delante del nombre de la variable o con as_str().

````
let nombre: String = "123".to_string();
let nombre_plano: &str = &nombre;

let nombre: String = "123".to_string();
let nombre_plano: &str = nombre.as_str();
````

Muchas formas de hacer lo mismo ¿No te parece?

TIP: Por convencion, en Rust, todas las variables y nombres de funciones que declares utilizan snackcase, o sea, un _ para separar las palabras. EJ: my_variable o my_function.

 
Rust posee una curva de aprendizaje algo más compleja cuando se trata de tipos de datos y conversiones. Como siempre, la práctica hará que puedas comprender cuándo utilizar cada tipo y ser más veloz resolviendo problemas.

# CODIGO COMPLETO DE LA CALCULADORA
````
use regex::Regex;

fn make_operation(reg: Regex, mut expresion: String, operation: &str) -> String {
    if operation.is_empty() {
        return "".to_string();
    }
    loop {
        //Aplicar operaciones
        let caps = reg.captures(expresion.as_str());

        if caps.is_none() {
            break;
        }
        let caps = caps.unwrap();

        let cap_expresion = caps.get(0).unwrap().as_str();
        let left_value: i32 = caps.get(1).unwrap().as_str().parse().unwrap();
        let right_value: i32 = caps.get(2).unwrap().as_str().parse().unwrap();

        let result = match operation {
            "+" => left_value + right_value,
            "-" => left_value - right_value,
            "*" => left_value * right_value,
            "/" => left_value / right_value,
            _ => 0,
        };

        expresion = expresion.replace(cap_expresion, &result.to_string());
    }
    expresion
}

fn main() {
    //Regex
    let re_add = Regex::new(r"(\d+)\s?\+\s?(\d+)").unwrap();
    let re_less = Regex::new(r"(\d+)\s?\-\s?(\d+)").unwrap();
    let re_mult = Regex::new(r"(\d+)\s?\*\s?(\d+)").unwrap();
    let re_div = Regex::new(r"(\d+)\s?/\s?(\d+)").unwrap();

    //Traer datos del usuario
    println!("Por favor introduce tu expresion");
    let mut expresion = String::new();
    std::io::stdin().read_line(&mut expresion).unwrap();

    //Multiplicacion
    expresion = make_operation(re_mult, expresion, "*");
    //Division
    expresion = make_operation(re_div, expresion, "/");
    //Suma
    expresion = make_operation(re_add, expresion, "+");
    //Resta
    expresion = make_operation(re_less, expresion, "-");

    //Mostrar resultados
    println!("Resultados: {}", expresion);
}
````


