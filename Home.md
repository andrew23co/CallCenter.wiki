Proyecto simulador de Call Center básico

Puntos Adicionales:

**1. Dar alguna solución sobre qué pasa con una llamada cuando no hay ningún empleado libre.**

Como se menciona en los comentarios del código, se crea en la clase dispacher una lista tipo "Queue" que permite tener una administración de las llamadas entrantes tipo Fist In First Out (FIFO) esta permite tener una cola de llamadas las cuales serán atendidas a medida que los empleados quedan disponibles, cabe aclarar que si la cantidad de empleados no es suficiente esta lista crecerá a medida que se ejecuta el simulador.

**2. Dar alguna solución sobre qué pasa con una llamada cuando entran más de 10 llamadas concurrentes.**

Se hace el uso del punto anterior, todas las llamadas entran a la cola de llamadas, al momento que ingresan las llamadas se asignan a los empleados disponibles. 

**3. Agregar los tests unitarios que se crean convenientes.**

Se crean tres test, dos test para dispacherCall, uno que recibe 10 llamadas y otro que recibe una llamada en un intervalo de tiempo configurable, y un test para probar la implementación del patrón singleton que respalda el simulador.

**4. Agregar documentación de código**

Se crearon comentarios en cada clase, adicional se crearon los java docs respectivos.

Adicional quisiera agregar que es posible hacer uso del patrón leader/follower para este ejercicio pero por cuestiones de simplicidad del mismo se selecciono manejo de colas y singleton.

Gracias.
