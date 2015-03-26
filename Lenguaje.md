### Tipos
  * **INT** -> `_INT_NUM_`
  * **CHAR** -> `_CHAR_OPER_`
  * **BOOL** -> `_BOOL_OPER_`
  * **DOUBLE** -> `_DOUBLE_NUM_`

### Variables o Identificador
   Las variables son denotadas por 1 o más letras o números; La primera **debe** ser una letra.

**Ejemplo:** `SoyUnaVariable`

### Declaraciones
   Las declaraciones, como en todo lenguaje es una combinacion de **Tipo** + **Variable** + **;**
   
**Ejemplo:** `INT_NUM SoyUnaVariable;`

### Asignaciones
   Las asignaciones se realizan mediante una **Variable** o **Identificador = Variable** o **Identificador** o una instancia de un **Tipo**
   
**Ejemplo:** `SoyUnaVariable = 12;`

**Ejemplo:** `SoyUnaVariable = OtraVariable;`

### Ciclos
   Los ciclos se pueden manejan 2 categorías: **FOR** y **WHILE**

* **FOR**

   El ciclo FOR, está compuesto de la misma forma de C++.
   
   **Ejemplo:** `FOR (INT_NUM tmp = 3; tmp > 12; tmp++) BEGIN_FOR statement END_FOR`

* **WHILE**
   
   El ciclo WHILE, está compuesto de la misma forma de C++.

   **Ejemplo:** `WHILE (tmp = 3) BEGIN_WHILE statement END_WHILE`

### Condiciones
   Los condiciones se pueden manejan 2 categorías: **IF** y **SWITCH** (SELECT_CASE)
   
* **IF**

   El ciclo IF, está compuesto de la misma forma de C++.

   **Ejemplo:** `IF (tmp = 3) IF_THEN statement END_IF`

   **Ejemplo:** `IF (tmp = 3) IF_THEN statement ELSE_IF statement END_IF`

* **SELECT_CASE**

   El ciclo SELECT_CASE, está compuesto de la misma forma que el switch C++.

   **Ejemplo:** `SELECT_CASE (tmp = 3) BEGIN_SELECT_CASE statement END_SELECT_CASE`

### Procedimientos
   Los procedimientos o funciones son declaradas de la siguiente forma.

   **Ejemplo:** `PROCEDURE tmp BEGIN_PROCEDURE statement END_PROCEDURE`

### Clase Principal
   La clase principal de un programa se declarará de una manera fácil.

   **Ejemplo:** `MAIN  statement END_MAIN`

### Comentarios
   Los comentarios son necesarios en todo lenguaje para ir documentando lo realizado, en este caso se usarán **{** para iniciar el comentario y **}** para finalizarlo.

   **Ejemplo:** `{ soy un comentario }`
***