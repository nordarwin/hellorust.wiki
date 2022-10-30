# **TUTORIAL 01**
# Curso de Introducción a Rust
# 1. [Primer Programa](#Topic-title-0)
## _by Darwin Gomez_

# Curso Básico de Rust: Variables, Ciclos y Funciones
Aprende Rust, el lenguaje de programación más amado por la comunidad. Inicia con las bases: variables, condicionales, ciclos y estructuras de control. Aplica lo aprendido creando una calculadora digital y un videojuego de texto.

Crear una calculadora digital y un videojuego de texto.
Manejar paquetes y dependencias con Cargo.
Programar estructuras de control y funciones.
Aprender a utilizar variables, condicionales y ciclos.

## Características de Rust
Es el lenguaje más amado por la comunidad de desarrolladores de software, según la [Stack Overflow Survey](https://insights.stackoverflow.com/survey/2021) de los últimos años.
Modo seguro: evita la codificación de código inseguro o feo. Esto vuelve al código mucho más predecible.
Lenguaje de propósito general: puedes crear desde un microservicio, videojuegos, aplicaciones de escritorio o incluso trabajar con la [Blockchain de Solana](https://platzi.com/cursos/solana-developers/).
Lenguaje moderno con filosofía moderna: Rust es un lenguaje creado en el 2010, en comparación con lenguajes como C (1969) o Javascript (1995) tienen muchas cosas en común, incluyendo su sintaxis. Rust rompe con algunos estereotipos de la programación y ha demostrado que su sintaxis es más eficaz a la hora de tipar código.
## Desventajas de Rust
Tal vez, la principal desventaja de Rust es la curva de aprendizaje. En comparación con lenguajes como Python o Javascript, Rust se vuelve algo más complicado de aprender debido a que no posee algunas abstracciones para tener mayor fluidez en el momento de desarrollar.
Si no tienes experiencia en el desarrollo de software con otros lenguajes, no te preocupes, Rust podría ser perfectamente el primero de ellos. Anímate a continuar explorando este maravilloso lenguaje de programación.
Contribución creada por: Kevin Fiorentino.

## links
https://github.com/platzi/curso-rust-basico
https://www.rust-lang.org/tools/install
https://marketplace.visualstudio.com/items?itemName=codevars.platzi-theme-for-vs-code
https://marketplace.visualstudio.com/items?itemName=rust-lang.rust

# INSTALAR RUST EN WINDOWS
Instalar Rust en Windows es tremendamente fácil, tenemos dos opciones:

Instalarlo en Windows
Instalarlo en WSL
Para la primera opción, todo lo que tenemos que hacer es lo siguiente:

Debemos tener instalado [Microsoft C++ Build tools for visual studio 2013](https://visualstudio.microsoft.com/visual-cpp-build-tools/) o superior.
Ir a la [web de Rust](https://www.rust-lang.org/tools/install).
Darle clic al instalador que necesitemos, en mi caso de 64 bits.
Esto abrirá una interfaz muy sencilla que instalará Rust.
Ya podemos seguir el curso sin problemas. ✅

#Lo que sigue es otra opcion solo como referencia es mejor utilizar linux. Pero ahi lo tienen si quieren explorar un poco mas.
Para la siguiente opción es aún más fácil todavía, es muy parecido a lo que vimos en la clase anterior:
Asegurarse de [tener instalado WSL](https://docs.microsoft.com/en-us/windows/wsl/install).
Ejecutar en una consola WSL el siguiente comando:
curl --proto '=https' --tlsv1.2 -sSf [https://sh.rustup.rs](https://sh.rustup.rs/) | sh
Cualquiera de las dos partes nos ayudará a continuar con el curso, la diferencia es únicamente nuestra preferencia personal, yo elegiría WSL. Sin embargo, es únicamente mi opinión.

# HOLA MUNDO CON RUST
En la terminal cmd en windows
se posicionan en una carpeta *** rust *** y creamos el primer proyecto hola mundo.


```
cargo new HolaMundo
code .
```

Ya tienen levantado el Visual Studio Code con la carpeta holamundo y dentro otra carpeta src con el archivo Cargo.toml

## Corramos rust

```
cargo run
```


# LAS VARIABLES EN RUST
Las variables en rust son fuertemente tipadas, cada variable debe de tener sus etiqueta mostrando lo que tiene dentro.

```
fn main() {
    println!("Hola Mundo");
}
```
veamos la variable edad

```
fn main() {
    let edad:u8 = 25; 
    println!("Hola soy Pedro y tengo {} años", edad);
}
```

estas variables no se pueden cambiar

```
fn main() {
    let nombre: &str = "Omar";
    let edad:u8 = 25; 
    println!("Hola soy {} y tengo {} años", nombre, edad);
}
```

si quermos cambiar el nombre por ejemplo  agregamos mut

```
fn main() {
    let nombre: &str = "Omar";
    let mut edad:u8 = 25; 
    println!("Hola soy {} y tengo {} años", nombre, edad);

    edad = edad + 3;

    print!("Tres años mas tarde la edad de Omar es {}", edad);
}

```

Como todo lenguaje de programación, Rust posee diversos tipos de variables para almacenar números, cadenas de caracteres, etc.
Variables numéricas en Rust
En Rust, encontrarás diferentes tipos de variables numéricas para el guardado de números con mayor o menos longitud y con/sin signo.

Length | Signed | Unsigned
------ | ------ | --------
8-bit  | i8     | u8
16-bit | i16    | u16
32-bit | i32    | u32
64-bit | i64    | u64
128-bit | i128  | u128

Por ejemplo, i8 permite guardar números hasta 8 bits. 50% para números positivos y el otro 50% para números negativos. Mientras que u8, al no tener signo, permite guardar solo números positivos. Esto permite tener más capacidad de manipular números y realizar operaciones.

Data Type	         Min	                             Max	Length
i8	                -128	                             127	8-bit
i16	              -32768	                           32767	16-bit
i32	         -2147483648	                      2147483647	32-bit
i64	    -92233720368547…	                 92233720368547…	64-bit
i128	-17014118346046923173168…	17014118346046923173168…	128-bit

Si tienes la necesidad de guardar números extremadamente grandes, puedes utilizar u128 para guardar el doble de números positivos en comparación con lo que permite i128.

Data Type | Min | Max
-------   | ----| ----------
u8        | 0   | 255
u16       | 0   | 65535
u32       | 0   | 4294967295
u64       | 0   | 18446744073909551615
u128      | 0   | 340282366920938463463374607431768211455

# Declaración de variables numéricas en Rust
Rust es un lenguaje fuertemente tipado, lo que significa que tienes que hacer explícito el tipo de las variables y este no pueden cambiar en tiempo de ejecución.
Para declarar una variable y su tipo, hazlo haciendo uso de la palabra reservada let y el tipo de la misma:

```
fn main() {
    let a: i16 = 100;
    let b: u16 = 200;
    println!("El número es {} y {}", a, b);     // El número es 100 y 200
}
```

Para utilizar y mostrar por pantalla dichas variables, utiliza el comando println!() e ingresa el texto que deseas mostrar. Las variables que le pases después de la primera coma, reemplazarán los {}, denominados “placeholders”, y formateará el texto en el orden que hayas establecido el ingreso de cada valor.

Por último, si deseas permitir que el valor de una variable sea modificable, tienes que agregar explícitamente la palabra reservada mut en la declaración de la misma, ya que, por defecto, no puedes modificar el valor de una variable.

```
fn main() {
    let mut a: i16 = 100;
    let b: u16 = 200;
    a = a + 1;
    println!("El número es {} y {}", a, b);     // El número es 101 y 200
}
```

# Variables del tipo string en Rust
Para el guardado de variables del tipo cadenas de texto, el tipado se realiza con la palabra reservada &str

```
fn main() {
    let name: &str = "Kevin";
    println!("Mi nombre es {}", name);      // Mi nombre es Kevin
}
```

Recuerda que puedes correr tu proyecto de Rust con el comando cargo run y visualizar los mensajes y los valores de las variables desde la terminal de línea de comandos.
De esta manera, ya sabes los conceptos básicos sobre declaración de variables y tipado de las mismas en Rust, además de mostrar sus valores por pantalla.
Contribución creada por Kevin Fiorentino con aportes de Sergio Estrella.


# TEMPERATURA MAXIMA Y TEMPERATURA MINIMA

```
fn main() {
    let temp_max: i16 = 32;
    let temp_min: i16 = -10; 
    println!("La temp max es: {} y la temp min es: {}", temp_max, temp_min);
}

```

# PERMITIR LA ENTRADA DE DATOS DEL  USUARIO
Permitir la interacción del usuario con tu aplicación es una de las bases de cualquier lenguaje de programación. Rust facilita la comunicación a través de la interfaz de línea de comandos. Veamos cómo lograrlo:

Inputs en Rust
Para recibir datos del usuario, tienes que hacer uso de algunas librerías internas de Rust que acceden al sistema operativo y permiten que el usuario ingrese datos por consola.
```
fn main() {
    println!("Ingrese su nombre:");
    let mut nombre: String = String::new();
    std::io::stdin().read_line(&mut nombre).unwrap();
    nombre = nombre.trim().to_string();

    println!("Bienvenido o bienvenida: {}", nombre);
}
```
Si tienes experiencia en lenguajes como C++ o Java, tal vez te sea más familiar algunos conceptos o palabras reservadas. Veamos qué es cada línea de código y cómo funciona:

println!("Ingrese su nombre:"); Un simple mensaje por consola para solicitarle el nombre al usuario.
let mut nombre: String = String::new(); Declaramos una variable del tipo string donde almacenaremos el nombre. Nota que puedes declarar un string con String o con &str. Las diferencias son mínimas, el primero te permite manipular el texto, hacer substrings o splits, pero ocupa algo más de espacio en memoria. El segundo es texto plano sin otra funcionalidad.
std::io::stdin().read_line(&mut nombre).unwrap(); La línea más complicada, std es una librería de Rust para acceder al sistema operativo. io significa inputs/outputs, println!() lo utiliza internamente para mostrar mensajes por consola, aquí lo utilizaremos para ingresar datos por la misma. stdin() permite traer información y read_line() indica que esa información será recibida por consola. &mut nombre es la variable donde guardaremos el dato ingresado por el usuario (Utiliza mut en las variables para indicar que la misma cambiará de valor). Finalmente, unwrap(), nos ayuda con el manejo de errores.
nombre = nombre.trim().to_string(); Aquí solo formateamos el texto para eliminar saltos de línea y espacios en blanco.
println!("Bienvenido o bienvenida: {}", nombre); Luego de que el usuario ingresara su nombre, lo mostramos por consola.
Recuerda que puedes ejecutar el código con el comando cargo run.

# Cambiando el tipo de dato en Rust
Por defecto, todos los datos que ingresa el usuario por consola son del tipo string. Puede ocurrir que necesites números enteros y para esto tienes que convertir el tipo de datos de la siguiente manera:

```
fn main() {
    println!("Ingrese su edad:");
    let mut edad: String = String::new();
    std::io::stdin().read_line(&mut edad).unwrap();
    let edad_int: u8 = edad.trim().parse().unwrap();

    println!("La edad es: {}", edad_int);
}
```

Lo importante aquí es la línea let edad_int: u8 = edad.trim().parse().unwrap(); donde creamos una nueva variable donde guardaremos un número del tipo u8. De esta forma podrás manipular ese dato y realizar cualquier operación matemática.

Hasta aquí, ya sabes declarar varios tipos de variables, recibir y mostrar datos por consola. Juega con estas herramientas creando un formulario para que el usuario ingrese valores por consola y pueda manipularlos antes de mostrarlos por la terminal.

## Nombre y Edad ingresados por el usuario
```
fn main() {
    println!("Ingrese su nombre y edad por favor:");
    let mut nombre: String = String::new();
    std::io::stdin().read_line(&mut nombre).unwrap();
    nombre = nombre.trim().to_string();

    //print!("Ingrese su edad: ");

    let mut edad : String = String:: new();
    std::io::stdin().read_line(&mut edad).unwrap();

    println!("Bienvenido o bienvenida: {}  de {} años", nombre, edad);
}
```
## algunos cambios
```
fn main() {
    println!("Ingrese su nombre y edad por favor:");
    let mut nombre: String = String::new();
    std::io::stdin().read_line(&mut nombre).unwrap();
    nombre = nombre.trim().to_string();

    println!("\n Ingrese su edad: ");

    let mut edad : String = String:: new();
    std::io::stdin().read_line(&mut edad).unwrap();

    let _edad_int : u8 = edad.trim().parse().unwrap();

    println!("Bienvenido o bienvenida: {}  de {} años", nombre, edad);
}
```
## Ingrese tu nombre  y pais

```
fn main() {

    println!("Por favor ingresa tu nombre: ");
    let mut nombre: String = String::new();
    std::io::stdin().read_line(&mut nombre).unwrap();
    nombre = nombre.trim().to_string();

    println!("Por favor ingresa tu pais: ");
    let mut pais: String = String::new();
    std::io::stdin().read_line(&mut pais).unwrap();
    pais = pais.trim().to_string();

    println!("Bienvenido o bienvenida: {}  de {} años", nombre, pais);
}
```



# CONDICIONALES
Rust, como cualquier lenguaje [Turing Completo](https://es.wikipedia.org/wiki/Turing_completo), permite desarrollar programas con lógica y condicionantes para realizar una u otra acción dependiendo el valor de las variables o el estado de ejecución del programa.

# If en Rust
Un if es un if, en C++, en Javascript, en Ruby o cualquier otro lenguaje. La sintaxis de un if/else en Rust es algo particular:

```
fn main() {
    let edad: i8 = 20;
    if edad >= 18 {
        println!("Eres mayor de edad");
    } else {
        println!("Eres menor de edad");
    }
}
```

En Rust no utilizamos los paréntesis para declarar la condición del if. Puedes hacerlo, tu código funcionará, pero recibirás algún warning por consola diciéndote que los remuevas.

La condición de un if puede ser de varios tipos, desde validar la igualdad de datos con == o verificar si un número es mayor, menor o igual con >, <, >= y <=. También puedes agrupar condiciones con && para un AND lógico o un || para un OR lógico. 

```
fn main() {
    let edad: i8 = 20;
    if edad >= 18 && edad <= 70 {
        println!("Eres mayor de edad y tienes menos de 70 años");
    }
}
```

```
fn main(){
println!("Por favor introduce tu edad: ");
let mut edad : String = String::new();
std::io::stdin().read_line(&mut edad).unwrap();

let edad_int : u8 = edad.trim().parse().unwrap();

if edad_int >= 18 {
	println!("Puedes entrar a la Discoteca");
} else {
	println!("Eres menor de edad")
}

println!("Tienes {} años", edad_int);
}

```
##  Otro ejemplo de condicionales

```
fn main(){
println!("Por favor introduce tu edad: ");
let mut edad : String = String::new();
std::io::stdin().read_line(&mut edad).unwrap();

let edad_int : u8 = edad.trim().parse().unwrap();

if edad_int >= 18 && edad_int != 30 {
	println!("Puedes entrar a la Discoteca");
} else if edad_int == 30 {
	println!("No admitimos personas de 30 años")
}
else {
	println!("Eres menor de edad todavia");
}

println!("Tienes {} años", edad_int);
}

```


# CICLOS INTERACTIVOS EN RUST
## CICLO LOOP
Los ciclos iterativos en Rust realmente rompen con el paradigma de sintaxis de programación en comparación con otros lenguajes.

## Iteraciones en Rust
Si tienes algo de experiencia en PHP, Java, Javascript, C#, C++, o cualquier otro lenguaje, entenderás un ciclo iterativo como una repetición de un código N cantidad de veces. Rust no es la excepción, puedes declarar una iteración de una forma particular:

```
fn main() {
    loop {
        println!("Ingrese 123 para detener el loop:");
        let mut number: String = String::new();
        std::io::stdin().read_line(&mut number).unwrap();
        let number_int: i32 = number.trim().parse().unwrap();

        if number_int == 123 {
            break;
        }
    }
}
```

La palabra reservada loop crear un ciclo de iteraciones del código fuente en su interior. El ciclo se repetirá hasta encontrar un break.
En el anterior ejemplo, el ciclo se repite infinitas veces hasta que el usuario ingrese el número 123. Validamos el número ingresado con un if y, si este es correcto, finalizamos la ejecución del loop.

loop es una manera diferente de crear un ciclo iterativo. Es crucial que tengas los cuidados necesarios en tu algoritmo y que sea bien probado para no entrar en bucles infinitos y asegurar que el mismo tenga un punto de finalización.


# loop
```
fn main() {
    let numero_1 = 120;
    let numero_2 = 321;

    let suma = numero_1 + numero_2;

    loop {
        println!("Por favor escribir la suma de {} y {}:", numero_1, numero_2);

        let mut suma_usuario = String::new();
        std::io::stdin().read_line(&mut suma_usuario).unwrap();

        let suma_usuario_int: i32 = suma_usuario.trim().parse().unwrap();

        if suma_usuario_int == suma {
            println!("lo has hecho muy bien, el resultado {} es correcto", suma);
            break;
        } else {
            println!("El resultado no es correcto intentalo nuevamente");
        }
    }
}

```


# guess example

```
use std::io;
fn main() {
    println!("Guess the number!");
    println!("Please input your guess.");
    let mut guess = String::new();
    io::stdin()
        .read_line(&mut guess)
        .expect("Failed to read line");
    println!("You guessed: {}", guess);
}
```


# ejm
```
fn main() {
    let mut x = 5;
    println!("The value of x is: {}", x);
    x = 6;
    println!("The value of x is: {}", x);
}

```
