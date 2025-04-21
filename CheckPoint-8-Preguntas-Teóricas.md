# ¿Cuáles son las diferencias entre const, let y var?


Una de las características que llegaron con ES6 es la adición de let y const, que se pueden utilizar para la declaración de variables. 


## Var

Antes de la llegada de ES6, las declaraciones **var** eran las que mandaban. Sin embargo, hay problemas asociados a las variables declaradas con **var**. Por eso fue necesario que surgieran nuevas formas de declarar variables. En primer lugar, vamos a entender más sobre **var** .

**Ámbito de var**

Las declaraciones **var **tienen un ámbito global o un ámbito de función/local.

El ámbito es global cuando una variable **var** se declara fuera de una función. Esto significa que cualquier variable que se declare con **var** fuera de una función está disponible para su uso en toda la pantalla.

**var** tiene un ámbito local cuando se declara dentro de una función. Esto significa que está disponible y solo se puede acceder a ella dentro de esa función.

_Ejemplo:_

    `var saludar = "hey, hola";`
    
    `function nuevaFuncion() {`
        `var hola = "hola";`
    `}`

Aquí, saludar tiene un ámbito global porque existe fuera de la función mientras que hola tiene un ámbito local. Así que no podemos acceder a la variable hola fuera de la función. Así que si realizamos esto:

   ` var tester = "hey, hola";`
    
    `function nuevaFuncion() {`
        `var hola = "hola";`
    `}`
    `console.log(hola); // error: hola is not defined`

Obtendremos un error que se debe a que hola no está disponible fuera de la función.

Las variables con **var** se pueden volver a declarar y modificar
Esto significa que podemos hacer esto dentro del mismo ámbito y no obtendremos un error.

    `var saludar = "hey, hola";`
    `var saludar = "dice Hola tambien";`

y esto también

    `var saludar = "hey, hola";`
    `saludar = "dice Hola tambien";`

**Hoisting de var**

Hoisting es un mecanismo de JavaScript en el que las variables y declaraciones de funciones se mueven a la parte superior de su ámbito antes de la ejecución del código. Esto significa que si hacemos esto:

    `console.log (saludar);`
    `var saludar = "dice hola"`

se interpreta así:

    `var saludar;`
    `console.log(saludar); // saludar is undefined`
    `saludar = "dice hola"`

Entonces las variables con **var** se elevan a la parte superior de su ámbito y se inicializan con un valor de undefined.

Problema con **var**
Hay una debilidad que viene con  **var**. 

Un ejemplo para explicarlo:

`    var saludar = "hey, hola";`
    `var tiempos = 4;`

    `if (tiempos > 3) {`
        `var saludar = "dice Hola tambien"; `
    `}`
    
    `console.log(saludar) // "dice Hola tambien"`

Por lo tanto, como tiempos > 3 devuelve true, saludar se redefine para "dice Hola tambien". Aunque esto no es un problema si quieres redefinir saludar a conciencia, se convierte en un problema cuando no te das cuenta de que la variable saludar ha sido definida antes.

Si has utilizado saludar en otras partes de tu código, puede que te sorprenda la salida que puedes obtener. Esto probablemente causará muchos errores en tu código. Por eso son necesarios **let y const.**

## Let

**let **es ahora preferible para la declaración de variables. Es una mejora de las declaraciones con **var**. También resuelve el problema con **var** que acabamos de ver. Veamoss por qué esto es así.

**let** tiene un ámbito de bloque
Un bloque es un trozo de código delimitado por {}. Un bloque vive entre llaves. Todo lo que está dentro de llaves es un bloque.

Así que una variable declarada en un bloque con **let**  solo está disponible para su uso dentro de ese bloque. 

_Ejemplo:_

`   let saludar = "dice Hola";`
   `let tiempos = 4;`

   `if (tiempos > 3) {`
        `let hola = "dice Hola tambien";`
        `console.log(hola);// "dice Hola tambien"`
    `}`
   `console.log(hola) // hola is not defined`

Vemos que el uso de hola fuera de su bloque (las llaves donde se definió) devuelve un error. Esto se debe a que las variables **let** tienen un alcance de bloque.

**let** puede modificarse pero no volver a declararse.
Al igual que **var**,  una variable declarada con **let** puede ser actualizada dentro de su ámbito. A diferencia de **var**, una variable **let** no puede ser re-declarada dentro de su ámbito. Así que mientras esto funciona:

    `let saludar = "dice Hola";`
    `saludar = "dice Hola tambien";`

esto devolverá un error:

    `let saludar = "dice Hola";`
    `let saludar = "dice Hola tambien"; // error: Identifier 'saludar' has already been declared`

Sin embargo, si la misma variable se define en diferentes ámbitos, no habrá ningún error:

   ` let saludar = "dice Hola";`
    `if (true) {`
        `let saludar = "dice Hola tambien";`
        `console.log(saludar); // "dice Hola tambien"`
    `}`
    `console.log(saludar); // "dice Hola"`

¿Por qué no hay ningún error? Esto se debe a que ambas instancias son tratadas como variables diferentes, ya que tienen ámbitos diferentes.

Este hecho hace que **let** sea una mejor opción que **var**. Cuando se utiliza **let**, no hay que preocuparse de sí se ha utilizado un nombre para una variable antes, puesto que una variable solo existe dentro de su ámbito.

Además, como una variable no puede ser declarada más de una vez dentro de un ámbito, entonces el problema discutido anteriormente que ocurre con **var** no sucede.

**Hoisting de let**

Al igual que  **var**, las declaraciones **let** se elevan a la parte superior. A diferencia de **var** que se inicializa como undefined, la palabra clave **let** no se inicializa. Sí que si intentas usar una variable let antes de declararla, obtendrás un Reference Error.

## Const

Las variables declaradas con **const** mantienen valores constantes. Las declaraciones **const** similitudes con las declaraciones **let**.

Las declaraciones **const** tienen un ámbito de bloque

Al igual que las declaraciones **let**, solamente se puede acceder a las declaraciones **const **dentro del bloque en el que fueron declaradas.

**const** no puede modificarse ni volver a declararse
Esto significa que el valor de una variable declarada con **const** s el mismo dentro de su ámbito. No se puede actualizar ni volver a declarar. Así que si declaramos una variable con **cons**t, no podemos hacer esto:

    `const saludar = "dice Hola";`
    `saludar = "dice Hola tambien";// error: Assignment to constant variable. `

ni esto:

    `const saludar = "dice Hola";`
    `const saludar = "dice Hola tambien";// error: Identifier 'saludar' has already been declared`

Por lo tanto, toda declaración **const**, debe ser inicializada en el momento de la declaración.

Este comportamiento es algo diferente cuando se trata de objetos declarados con **const**. Mientras que un objeto **const** no se puede actualizar, las propiedades de este objeto sí se pueden actualizar. Como resultado, si declaramos un objeto const como este:

  `  const saludar = {`
        `mensaje: "dice Hola",`
        `tiempos: 4`
    `}`
mientras que no podemos hacer esto:

    s`aludar = {`
        `palabras: "Hola",`
        `numero: "cinco"`
    `} // error:  Assignment to constant variable.`
podemos hacer esto:

    `saludar.mensaje = "dice Hola tambien";`

Esto actualizará el valor de saludar.mensaje sin devolver errores.

**Hoisting de const**

Al igual que **let**, **const** las declaraciones **const** se elevan a la parte superior, pero no se inicializan.

**Diferencias**
Las declaraciones **var** tienen un ámbito global o un ámbito función/local, mientras que **let y const** tienen un ámbito de bloque.
Las variables **var** pueden ser modificadas y re-declaradas dentro de su ámbito; las variables **let** pueden ser modificadas, pero no re-declaradas; las variables **const** no pueden ser modificadas ni re-declaradas.
Todas ellas se elevan a la parte superior de su ámbito. Pero mientras que las variables var se inicializan con undefined, **let y const** no se inicializan.
Mientras que **var y let** pueden ser declaradas sin ser inicializadas, **const** debe ser inicializada durante la declaración.


¿Cuál es la diferencia entre **var, let y const?**
En JavaScript,** var, let y const** son palabras clave utilizadas para declarar variables, pero se diferencian en su alcance y comportamiento de asignación.

La principal diferencia entre **var, let y const** es su alcance:


**¿Cuándo  usar **var, let o const**?**

La elección de cuándo usar** var, let o const** en JavaScript depende del alcance que se desea dar a la variable y si se requiere reasignar el valor de la variable. Aquí hay algunas pautas generales:

Usa **var** si necesitas una variable que sea accesible desde cualquier parte de la función en la que se declara. Ten en cuenta que las variables declaradas con **var** tienen alcance de función.

Usa **let** si necesitas una variable que solo sea accesible dentro del bloque en el que se declara. Las variables declaradas con **let** tienen alcance de bloque.

Usa **const** si necesitas una variable cuyo valor no cambie en el futuro. Las variables declaradas con **const** no pueden ser reasignadas una vez que se les ha asignado un valor inicial.

Es importante tener en cuenta que, aunque **let y const** son más modernos y se consideran mejores prácticas para la declaración de variables en JavaScript, aún hay situaciones en las que **var** puede ser útil, como por ejemplo en iteraciones de bucles.

**¿Cuál es la mejor práctica al declarar variables en JavaScript?**

La mejor práctica al declarar variables en JavaScript es utilizar **let o const **en lugar de **var.** Las variables declaradas con **let y const** tienen un alcance más claro y más predecible que las variables declaradas con **var**. Además, las variables declaradas con **const** son inmutables, lo que ayuda a evitar errores al cambiar accidentalmente el valor de la variable.

**Otras buenas prácticas incluyen:**

Declarar todas las variables al principio del ámbito en el que se utilizarán.
Asignar un valor inicial a todas las variables.
Utilizar nombres de variables descriptivos y legibles para facilitar la lectura y el mantenimiento del código.
Evitar la reasignación de valores a las variables, en especial si se han declarado con const.
Limitar el alcance de las variables tanto como sea posible para evitar posibles colisiones de nombres o conflictos en el código.
En general, la idea es escribir un código claro y fácil de entender para ti y para otros desarrolladores que puedan trabajar en el mismo proyecto en el futuro.

**Conclusión**
La diferencia entre **var, let y const** en JavaScript es importante para entender el alcance de las variables en un programa.

Mientras que **var** tiene un ámbito global o un ámbito función/local, **let y const** tienen un ámbito de bloque. Además, las declaraciones **const** no pueden ser reasignadas, mientras que las declaraciones **let** sí pueden serlo.

Es importante tener en cuenta que **var** no se recomienda utilizarla, a menos de que se tenga que ejecutar el código en un ambiente que no soporte ES6. En cambio, **let y const** son formas más seguras de declarar variables en JavaScript.

 La elección entre **var, let y const** dependerá del alcance y la necesidad de reasignar valores de las variables en un programa. Es importante entender estas diferencias para escribir un código limpio y eficiente en JavaScript.

