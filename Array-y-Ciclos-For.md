# Array de datos en Rust
En Rust, un array de datos es denominado Vector y puedes declarar uno y utilizarlo de la siguiente manera:
````
fn main() {
    let mut my_arr: Vec<String> = Vec::new();

    my_arr.push("¡Bienvenido".to_string());
    my_arr.push("a".to_string());
    my_arr.push("Platzi!".to_string());

    println!("{:?}", my_arr);
}
````
Utiliza la palabra reservada Vec para tipar tu array y declarar uno nuevo. Hazlo mutable con mut para poder hacer un .push() y guardar un nuevo elemento dentro.
Finalmente, puedes imprimir todos los valores del vector con "{:?}" en un println!() como con cualquier otra variable.
# Ciclo For en Rust
Así como puedes usar un loop para repetir la ejecución de un mismo código fuente, y detenerlo con break, también puedes crear un típico FOR como en cualquier otro lenguaje de programación. La principal diferencia está en que un loop puede ser infinito, mientras que un for la cantidad de iteraciones es finito.
Presta atención a su sintaxis:
````
fn main() {
    for i in 0..10 {
        println!("Iteración número {}", i);
    }
}
````
Aquí declaramos un for de 10 iteraciones y mostramos por consola el número de iteración.
# Array y ciclos For
Los arrays, o vectores, y los ciclos de iteración for están muy relacionados, ya que puedes recorrer un array fácilmente con un for.
````
fn main() {
    let mut my_arr: Vec<String> = Vec::new();

    my_arr.push("¡Bienvenido".to_string());
    my_arr.push("a".to_string());
    my_arr.push("Platzi!".to_string());

    for word in my_arr {
        println!("{}", word);
    }
}
````
Cada iteración del for, imprimirá cada valor del array.

También puedes acceder al valor individual de un array a través del índice del elemento:
````
fn main() {
    let mut my_arr: Vec<String> = Vec::new();

    my_arr.push("¡Bienvenido".to_string());
    my_arr.push("a".to_string());
    my_arr.push("Platzi!".to_string());

    println!("{}", my_arr[2]);      // Platzi!
}
````
Ten cuidado de no acceder a un índice no existente en el array. Para conocer la cantidad de elementos en el mismo, puedes hacer un len():
````
fn main() {
    let mut my_arr: Vec<String> = Vec::new();

    my_arr.push("¡Bienvenido".to_string());
    my_arr.push("a".to_string());
    my_arr.push("Platzi!".to_string());

    println!("{}", my_arr.len());       // 3
}
````

# OTRO EJEMPLO

````
fn main() {

    let mut nombres : Vec<String> = Vec::new();

    for i in 0..3 {
        println!("Por favor introduce un nombre: ");
        let mut nombre = String::new();
        std::io::stdin().read_line(&mut nombre).unwrap();
    
        nombres.push(nombre);
    } 

    for nombre in nombres {
        println!("El nombre es: {}", nombre);
    }

    let hola = ["H", "O", "L", "A"];

    println!("{}", hola[0]);
    println!("{}", hola[1]);
    println!("{}", hola[2]);
    println!("{}", hola[3]);

    // println!("{}", hola[4]);

}

````
# FUNCIONES

# CODIGO
````
fn sumar_uno(numero_a_sumar: i32) -> i32 {
    let numero_final = numero_a_sumar + 1;
    println!("{}", numero_final);


    return numero_final;
}



fn main() {
    println!("Hola Platzi");

    let diez_mas_uno = sumar_uno(10);
    sumar_uno(diez_mas_uno);
    sumar_uno(12);
    sumar_uno(13);
    sumar_uno(14);


}

````
El concepto de Funciones es común en cualquier lenguaje de programación. Trozos de código separados de nuestro código principal que puedes llamar y utilizar cuando necesites.

Declarando y llamando funciones en Rust
La declaración de funciones en Rust se realiza con la palabra reservada fn. Ya la has visto antes en fn main() {} que es la función principal de tu aplicación y que se ejecuta siempre al iniciar la misma.
Declara tu propia función de la siguiente manera:

````
fn main() {
    sumar_numeros(10, 10);          // 20
}

fn sumar_numeros(num1: i32, num2: i32) {
    let sum: i32 = num1 + num2;
    println!("{}", sum);
}
````

Las funciones reciben argumentos, puedes especificar el tipo de los mismos a lo igual que con una variable, para luego realizar una determinada lógica como la suma de dos números.

Retorno de valores de una función en Rust
Las funciones pueden o no retornar un valor. Para hacerlo, indica el tipo de retorno de la siguiente manera:

````
fn main() {
    let sum = sumar_numeros(10, 10);
    println!("{}", sum);                // 20
}

fn sumar_numeros(num1: i32, num2: i32) -> i32 {
    let sum: i32 = num1 + num2;
    return sum;
}
````
Indica el tipo de retorno luego del -> y retorna una variable con la palabra reservada return para volver al flujo principal de tu código y utilizar ese valor.

Las funciones son un concepto clave en cualquier lenguaje de programación. La reutilización de código es esencial y hace al buen desarrollador o desarrolladora de software saber cuándo separar código y que este sea más limpio y claro.

