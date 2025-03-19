## Libro de Javascript

<div>
  <img src="https://github.com/cesarlpb/learn-js/wiki/temas/00.Intro/empty.png" alt="spacer" width="350" height="0">
  <img src="https://github.com/user-attachments/assets/041e1b58-b63d-4313-885b-6e6ea693617c" width="200">
  <img src="https://github.com/cesarlpb/learn-js/wiki/temas/00.Intro/empty.png" alt="spacer" width="350" height="0">
</div>

## Temario

### Introducción

<details>
  <summary>Descripción</summary>
  <br>
  <p>Este es mi primer intento de crear un manual de programación y Javascript.</p>
  <p>Los primeros temas son introductorios sobre el manual y programación:</p>
</details>

- [Introducción](./00.Introducción)
- [Programación](./01.Programación)

### Fundamentos de la Programación en Javascript

<details>
    <summary>Descripción</summary>
    <br>
    <p>Estos temas abarcan los conceptos esenciales para comenzar a programar, desde las variables hasta los bloques básicos de bucles.</p>
</details>

- [Las variables](./02.Variables.md)
- [Los operadores](./2.1.Operadores.md)

- [Condicionales 1: bucle if, if-else, else](./3.1.Condicionales)
- [Condicionales 2: switch, ternario](./3.2.Condicionales)

- [Bucle for](./3.3.For)
- [Bucle while](./3.4.While)
- [Bucle do-while](./3.5.Do-while)


- Funciones: introducción  

---

### Estructuras de Datos y Programación Orientada a Objetos

En este tema se tratan las estructuras que permiten organizar y manejar la información de forma eficiente, así como los principios básicos de la programación orientada a objetos. Se aprende a utilizar arrays como contenedores de datos y se introduce el concepto de clases y objetos para modelar entidades y comportamientos en el código.

**Contenidos:**  
- Arrays: básico  
- Clases y Objetos  

---

### Manipulación del DOM y Manejo de Eventos en Web

Este tema está enfocado en el desarrollo web. Se explica cómo interactuar con el Documento HTML mediante el DOM, permitiendo modificar la estructura, estilo y contenido de las páginas. Además, se abordan los conceptos básicos de eventos, fundamentales para crear aplicaciones web interactivas que respondan a las acciones del usuario.

**Contenidos:**  
- Lo básico del DOM  
- Algo de eventos  

---

### Ejercicios Prácticos con Objetos Específicos: Métodos

La práctica es esencial para afianzar los conocimientos. En este tema se proponen ejercicios que involucran el uso de objetos específicos como Array, String y Date. Estos ejercicios permiten aplicar lo aprendido de forma práctica, reforzando el manejo y las operaciones comunes sobre estos tipos de datos.

**Contenidos:**  
- Ejercicios con el objeto Array  
- Ejercicios con el objeto String  
- Ejercicios con el objeto Date

### Librerías

#### Introducción a React (React 18 y React 19)

##### Módulo 1: Introducción a React

- ¿Qué es React?
- Definición y propósito de React como una biblioteca para construir interfaces de usuario.
- Ventajas de usar React: eficiencia, reutilización de componentes, comunidad activa.
- ¿Por qué usar React en lugar de solo JavaScript y HTML?
- Conceptos básicos de React

- Componentes: ¿Qué son? ¿Por qué son fundamentales en React?
- JSX: Sintaxis de React, cómo se integra con JavaScript y HTML.
- Props y State: Diferencia entre ambos y su rol en los componentes.
- Props: Datos que se pasan a los componentes desde su componente padre.
- State: Datos que se manejan dentro de un componente y pueden cambiar con el tiempo.
- Introducción al renderizado de componentes.

##### Módulo 2: Empezando con React (React 18)
- Configuración del entorno de desarrollo con `vite`
- Instalar `Node.js`, ~~npm~~ `pnpm`, y crear un proyecto React con ~~create-react-app~~ `vite`.
- Primeros pasos en React

- Crear un componente básico con function ~~o class~~.
- Props: Pasar y recibir información entre componentes.
- State: Usar useState para gestionar el estado dentro de un componente.
- Eventos y manejo de interacciones

- Manejar eventos como `onClick`, `onChange`.
- Actualizar el estado en respuesta a eventos del usuario.
- Ciclo de vida de los componentes (React 18)

- 🚨 Solo componentes de clase (`deprecated`): Introducción al ciclo de vida en componentes de clase (componentDidMount, componentDidUpdate).
- ✅ Solo componentes funcionales: Hooks: Introducción al hook useEffect para manejar efectos secundarios.

##### Módulo 3: Introducción a los Objetos en JavaScript

- ¿Qué son los objetos?
- Definición básica y cómo se crean en JavaScript.
- Sintaxis básica de objetos (clave: valor).
- Acceder a los valores de los objetos y modificarlos.
- Objetos en React
- Uso de objetos como parte del estado en los componentes.
- Manipulación de objetos dentro de componentes React.

##### Módulo 4: React 19 y sus nuevas características
- Diferencias entre React 18 y React 19

`midudev` lo explica en este vídeo con la beta de React 19:

<div>
  <img src="https://github.com/cesarlpb/learn-js/wiki/temas/00.Intro/empty.png" alt="spacer" width="200" height="0">
  <a href="https://www.youtube.com/watch?v=u6h2ZACBgko&ab_channel=midulive">
    <img src="https://img.youtube.com/vi/u6h2ZACBgko/hqdefault.jpg" width="500" alt="Vídeo de midudev sobre React 19">
  </a>
  <img src="https://github.com/cesarlpb/learn-js/wiki/temas/00.Intro/empty.png" alt="spacer" width="200" height="0">
</div>

- Introducción a las nuevas características de React 19.
- Actions: Explicación de las nuevas Actions en React 19 y cómo reemplazan la necesidad de múltiples estados (en formularios y actualizaciones de datos).
- Ejemplo práctico de cómo usar useActionState y useFormStatus para simplificar la gestión del estado en formularios.
- Nuevos hooks en React 19

- useTransition y useDeferredValue: Cómo gestionan las transiciones y optimizan el rendimiento.
- useOptimistic: ¿Cómo actualizar de forma optimista la UI antes de que una llamada asíncrona se complete? Ejemplo de uso.
- useActionState: Simplificación de la gestión de estados para peticiones API asíncronas.
- Mejoras en el renderizado y manejo de errores

- React Server Components: Explicación de cómo se gestionan los componentes en el servidor, y por qué es importante.
- Error boundaries: Cómo manejar los errores y agruparlos en un solo lugar en React 19 para evitar errores duplicados.
- Otras mejoras importantes en React 19

- Soporte para Web Components: ¿Qué son los Web Components y cómo se usan con React 19?
- Optimización del manejo de estilos y scripts asíncronos: - Cargar estilos y scripts de forma más eficiente, sin necesidad de librerías adicionales.
- Mejor manejo de la metadata y soporte de contextos: Cómo manejar el contexto y los metadatos directamente desde los componentes.
##### Módulo 5: Avanzando con React
- Routing en React (React Router)
- Configuración básica de navegación entre diferentes vistas o páginas en una aplicación React.
Manejo avanzado de Estado

- Context API: Usar useContext para compartir estado entre componentes sin necesidad de props.
- Redux, Zustand, React Query (opcional): ¿Cómo se usa para manejar estados globales más complejos?
- Despliegue de una aplicación React

- Desplegar una aplicación React en plataformas como Vercel o Netlify.

##### Módulo 6: Proyecto Final

- Desarrollo de un proyecto que combine lo aprendido (usar hooks, formularios, manejo de estado, y nuevas características de React 19).

<div>
  <img src="https://github.com/cesarlpb/learn-js/wiki/temas/00.Intro/empty.png" alt="spacer" width="300" height="0">
  <img src="https://github.com/cesarlpb/learn-js/wiki/i-use-react.webp" alt="I use React" width="300">
  <img src="https://github.com/cesarlpb/learn-js/wiki/temas/00.Intro/empty.png" alt="spacer" width="300" height="0">
</div>


### Otras cositas de JS

- Temporal: https://developer.mozilla.org/en-US/blog/javascript-temporal-is-coming/

### Proyectos

Vamos a usar todo lo que hemos aprendido y más para hacer cosas :) 🚀

