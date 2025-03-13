## Libro de Javascript

<div style="text-align:center;">
  <img src="https://github.com/user-attachments/assets/041e1b58-b63d-4313-885b-6e6ea693617c" width="250">
</div>

## Temario

### 0. Introducción

Este es mi primer intento de crear un manual de programación y Javascript. Los primeros temas son introductorios sobre el manual y programación:
- [Introducción](./00.Introducción)
- [Programación](./01.Programación)

### 1. Fundamentos de la Programación

Estos temas abarcan los conceptos esenciales para comenzar a programar. 

- [Las variables](./02.Variables.md)
- [Los operadores](./2.1.Operadores.md)

- [Condicionales 1: bucle if, if-else, else](./3.1.Condicionales)
- [Condicionales 2: switch, ternario](./3.2.Condicionales)

- [Bucle for](./3.3.For)
- [Bucle while](./3.4.While)
- [Bucle do-while](./3.5.Do-while)

**Ej 01**

**Método 1: bucle if - if else - else** 

```js
let num1 = Number(prompt("Introduce el primer número:"));
let num2 = Number(prompt("Introduce el segundo número:"));
if(num1 > num2){
    console.log("El primer número es mayor")
} else if (num1 < num2) {
    console.log("El segundo número es mayor")
} else{
    console.log("Los números son iguales")
}
```

**Método 2: ternario**

```js
let msj = "";
msj = num1 > num2 
    ? "num1 es mayor" : num1 < num2 
    ? "num1 es menor" : "num1 es igual a num2";
console.log(msj);
```

**Ej 02**

```js
let x = Number(prompt("Introduce el primer número:"));
let x2 = Number(prompt("Introduce su cuadrado:"));

let cuadradoEsperado = x * x;

if(cuadradoEsperado == x2){
    console.log("✅ Correcto")
} else {
    console.log("❌ No es correcto")
}
```

Usando ternario:

```js
let msj = "";
msj = cuadradoEsperado == x2 ? "✅ Es correcto ✅" : "❌ No es correcto ❌";
console.log(msj)
```

**Ej 03**

**Ej 04**
```js
let menuElegido = prompt("Elige menú (carne, pescado, verdura):");
switch(menuElegido){
    case "carne":
        console.log("vino tinto")
        break;
    case "pescado":
        console.log("vino blanco")
        break;
    case "verdura":
        console.log("agua")
        break;
    default:
        console.log("elija carne, pescado o verdura")
}
```

con números como opciones:
```js
let menuElegido = Number.parseInt(prompt("Elige menú (1=carne, 2=pescado, 3=verdura):"));
switch(menuElegido){
    case 1:
        console.log("vino tinto")
        break;
    case 2:
        console.log("vino blanco")
        break;
    case 3:
        console.log("agua")
        break;
    default:
        console.log("elija carne, pescado o verdura")
}
```

Para evitar problemas con caracteres que escribe el usuario, a menudo podemos añadir `toLowerCase()` al input del usuario.
Además, si queremos evitar espacios en blanco antes y después de las palabras, añadimos `trim()`:
```js
let menuElegido = prompt("Elige menú (carne, pescado, verdura):").toLowerCase().trim();
...
```

**Ej 09**

```js
let precioBase = Number(prompt("Introduce el precio base:"))
let descuento = 0; // %
if(precioBase > 100 && precioBase <= 300){
    descuento = 5;
} else if (precioBase > 300 && precioBase <= 500){
    descuento = 10;
} else if (precioBase > 500){
    descuento = 15;
}
let precioFinal = precioBase - precioBase * descuento / 100
console.log("Precio Final:", precioFinal.toFixed(2), "€")
```

- Bucles For  

Imprimir los 10 primeros números:
```js
for(let i = 0; i < 10; i++){
  console.log(i)
}
```

**Suma del 1 al 100:**

```js
let suma = 0;
for(let i = 0; i <= 100; i++){
    suma = suma + i;
}
console.log("Suma del 1 al 100:", suma)
```

**Ej 01**

```js
let num = Number.parseInt(prompt("Introduce un número entero:"));
let str = "[";
for(let i = 0; i <= num; i++){
    if(i < num){
        str += i + ", ";    
    } else {
        str += i
    }
}
str += "]"
console.log(str)
```

Evitamos añadir la `, ` final con un `if` dentro del bucle `for`:

```js
let num = Number.parseInt(prompt("Introduce un número entero:"));
let str = "["; // para representarlo entre corchetes añadimos el primero
for(let i = 0; i <= num; i++){
    if(i < num){
        str += i + ", ";    
    } else {
        str += i
    }
}
str += "]" // y añadimos el corchete de cierre
console.log(str)
```

**Ej 02**

```js
let num = Number.parseInt(prompt("Introduce un número positivo:"));
let msj = "";
// condiciones para hacer una cuenta atrás desde num a 0:
for(let i = num; i >= 0; i--){
    if(i > 0){
    msj += i + ",";
    } else {
        msj += i;
    }
}
console.log(msj);
```

**Ej 03**
```js
let num = Number.parseInt(prompt("Introduce un número positivo:"))
for(let i = 0; i < num; i += 2){
    console.log(i)
}
```

**Ej 08**

Dibujar triángulo de 3 filas / columnas:
```js
let msj = "";
for(let i = 0; i <= 3; i++){
    for(let j = 0; j <= i; j++){
        msj += "* "
    }
    msj += "\n";
}
console.log(msj)
```

- Bucles While

**Ej 01**

```js
let contador = 0;
while(contador <= 5){
    console.log(contador)
    contador++;
}
console.log("") // para evitar que repita el último número
```  

¿Qué valor tiene el `contador` después de ejecutar este bucle?

Ejemplo de cuentra atrás con while:

```js
let contador = 5;
while(contador >= 0){
    console.log(contador)
    contador--;
}
console.log("")
```

**Ej 02**

```js
let num = Number.parseInt(prompt("Introduce un número del 1 al 5:"));
console.log("Has introducido el número:", num);
while(num < 1 || num > 5){
    num = Number.parseInt(prompt("Introduce un número del 1 al 5:"));
    console.log("Has introducido el número:", num);
}
```

Variante iniciando `num` como cero para que se ejecute el bucle while:

```js
let num = 0;
while(num < 1 || num > 5){
    num = Number.parseInt(prompt("Introduce un número del 1 al 5:"));
    console.log("Has introducido el número", num);
}
```

- Bucles Do..While  
```js
do{
    console.log("Hola desde do-while")
}while(false)

// se ejecuta una vez
```

Mientras qué:

```js
while(false){
    console.log("Hola desde while")
}
// no se ejecuta 
```

- Funciones: introducción  

---

### 2. Estructuras de Datos y Programación Orientada a Objetos

En este tema se tratan las estructuras que permiten organizar y manejar la información de forma eficiente, así como los principios básicos de la programación orientada a objetos. Se aprende a utilizar arrays como contenedores de datos y se introduce el concepto de clases y objetos para modelar entidades y comportamientos en el código.

**Contenidos:**  
- Arrays: básico  
- Clases y Objetos  

---

### 3. Manipulación del DOM y Manejo de Eventos

Este tema está enfocado en el desarrollo web. Se explica cómo interactuar con el Documento HTML mediante el DOM, permitiendo modificar la estructura, estilo y contenido de las páginas. Además, se abordan los conceptos básicos de eventos, fundamentales para crear aplicaciones web interactivas que respondan a las acciones del usuario.

**Contenidos:**  
- Lo básico del DOM  
- Algo de eventos  

---

### 4. Ejercicios Prácticos con Objetos Específicos

La práctica es esencial para afianzar los conocimientos. En este tema se proponen ejercicios que involucran el uso de objetos específicos como Array, String y Date. Estos ejercicios permiten aplicar lo aprendido de forma práctica, reforzando el manejo y las operaciones comunes sobre estos tipos de datos.

**Contenidos:**  
- Ejercicios con el objeto Array  
- Ejercicios con el objeto String  
- Ejercicios con el objeto Date

### Otras cositas de JS

- Temporal: https://developer.mozilla.org/en-US/blog/javascript-temporal-is-coming/


