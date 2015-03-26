**Descripción**

En este proyecto se implementa un compilador que permita generar código ensamblador para un procesador MIPS R2000, a partir de programas escritos en un lenguaje inédito creado por nuestra propia cuenta. Para la creación de dicho compilador se utilizará el lenguaje Java junto a los generadores JFlex y CUP. 

Dicho proyecto constará de dos fases, esta primera fase consiste en crear el analizador léxico y sintáctico del compilador, para lo cual se considerarón los siguientes puntos:

**1.** Desarrollo de una gramática que reconozca programas en un lenguaje inventado por los estudiantes, con las siguiente características:

* Utilizar variables tipo entero, booleana, punto flotante y caracteres.
* Permitir lectura y escritura de todos los tipos antes mencionados.
* Utilizar bloques de decisión e iteración como `for` y `if` por ejemplo.
* Utilizar bloque de decisión tipo `switch` de Java.
* Permitir la recursividad.

**2.** El programa debe de tener un cuerpo principal (main).

**3.** El analizador sintáctico deberá de crear un **AST (Árboles de Sintaxis Abstracta)**, el cual se utilizará en las siguientes fases del proceso de compilación.

**4.** Se debe de manejar la precedencia de los operadores aritméticos, relacionales y lógicos.

**5.** Permitir la inclusión de comentarios.

**6.** Debe de ser capaz de reconocer y recuperarse de errores léxicos, errores de comentarios y errores sintácticos. Se deberá de imprimir la línea y columna donde fuerón encontrados cada uno de estos y una descripción clara y útil del mismo.

***
**Requerimientos**

  **1.** JRE (Sino lo tienes puedes ingresar a: [JRE](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html)

  **2.** JAR de este proyecto, que se proporciona en los recursos.

***
**Ejecutar**
  * `java -jar <jar-file-name>.jar`

***