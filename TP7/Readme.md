El objetivo de esta practica es crear dos resoluciones diferentes para un mismo problema, creando una MT Reconocible y otra MT Computable.


 $L = \{a^n b^n c^n \mid n \ge 1\}$


 MT Reconocible, acepta la cadena:

 <img width="729" height="419" alt="image" src="https://github.com/user-attachments/assets/5ae1642c-c687-4fde-81c4-088b5ff68812" />

Se encuentra en el archivo MT_abc.jff


Para la versión computable, la estrategia es la misma, marcar individualmente una a, una b y una c en la misma pasada, volver al comienzo, y repetir hasta marcar la totalidad.

En el caso de que falle, por que quedan letras sin marcar, lo que significa que no todas tienen la misma cantidad de apariciones, o por que la cadena sea vacía, o vengan desordenadas, vamos a dejar la cinta en blanco pasando por q6 (que va al extremo derecho) y volviendo con q7 (que limpia toda la cinta) para finalmente en q8 dejar un 0 en la cinta, que va a representar el caso de rechazo.


En caso de que no falle en ninguna instancia, al llegar a q5, que era nuestro estado final de aceptación en la versión reconocible, vamos a vaciar la cinta, y nos dirigimos a q8, ya con la cinta vacia, para dejar un 1. Que va a representar el caso de aceptación de la cadena.

Q8 es un estado final, ya que representa el estado de parada exitosa del cómputo, pero no implica la aceptación del lenguaje, eso dependera del resultado que quede en la cinta.

<img width="898" height="673" alt="image" src="https://github.com/user-attachments/assets/bb494a3a-5b41-4921-b044-67a9c6fdb071" />

Se encuentra en el archivo MT_abc_Computable.jff


