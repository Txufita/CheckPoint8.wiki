# ¿Qué hacen async y await por nosotros?

**async y Await** son características introducidas en ECMAScript 2017 para facilitar la programación asíncrona. Nos permiten escribir código que parece sincrónico, pero que en realidad es asíncrono, evitando la necesidad de encadenar múltiples then() en las promesas.

**Diferencias entre Promesas y Async/Await**

Antes de **async/await**, el manejo de operaciones asíncronas se hacía con promesas. Sin embargo, el encadenamiento de promesas puede volverse complejo y difícil de leer.

_Ejemplo con Promesas_

`fetchUser()`
    `.then(user => fetchPosts(user.id))`
    `.then(posts => console.log(posts))`
    `.catch(error => console.error(error));`


El problema con este enfoque es que encadenar varias promesas puede hacer que el código sea difícil de mantener y depurar.

_Ejemplo con **Async/Await**_

`async function getUserPosts() {`
    `try {`
        `const user = await fetchUser();`
        `const posts = await fetchPosts(user.id);`
        `console.log(posts);`
    `} catch (error) {`
        `console.error(error);`
    `}`
`}`

Este código es mucho más fácil de leer y entender.

### Cómo Funciona Async/Await en JavaScript

**Async**: Convierte una función en una función asíncrona, permitiendo el uso de await dentro de ella.
**Await**: Pausa la ejecución de la función hasta que una promesa se resuelva.

### Ventajas de Usar Async/Await

* Mejor legibilidad: Hace que el código asíncrono parezca sincrónico.
* Menos código repetitivo: Reduce la necesidad de encadenar múltiples promesas.
* Manejo de errores más simple: Se pueden usar bloques try/catch en lugar de catch().
* Evita el Callback Hell: El código es más limpio y estructurado.

_Ejemplo _

Supongamos que queremos hacer una petición a una API para obtener datos de un usuario y sus posts:

`async function obtenerDatosUsuario(id) {`
    `try {`
        `let respuesta = await fetch(`https://api.ejemplo.com/usuarios/${id}`);`
        `let usuario = await respuesta.json();`
        
        `let postsRespuesta = await fetch(`https://api.ejemplo.com/usuarios/${id}/posts`);`
        `let posts = await postsRespuesta.json();`
        
        `return { usuario, posts };`
    `} catch (error) {`
        `console.error("Error al obtener los datos:", error);`
    `}`
`}`

Con este código, obtenemos los datos de manera clara y sencilla.

### Conclusión
Usar **async/await** en JavaScript permite escribir código más legible, limpio y mantenible. Es la mejor opción para trabajar con APIs, bases de datos y cualquier otro proceso asíncrono.

