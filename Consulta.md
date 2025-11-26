### CONSULTA FUNCIONES DE ORDEN SUPERIOR
En este trabajo implementé el método de Simpson 1/3 usando programación funcional en Scala. Lo que hice fue crear una función llamada integracion, que recibe como parámetro otra función matemática 
𝑓
(
𝑥
)
f(x) y también los límites 
𝑎
a y 
𝑏
b. Con esto, la función aplica directamente la fórmula de Simpson para aproximar el valor de una integral definida.

### DESARROLLO
Luego usé esa misma función para calcular las integrales que pedía el ejercicio. Para cada una definí la función 
𝑓
(
𝑥
)
f(x) correspondiente y llamé a la función integracion, que me devolvió la aproximación.

También hice otra función llamada errorAprox, que simplemente calcula la diferencia entre el valor esperado y el valor que obtuve. Con eso pude saber qué tan buena fue la aproximación en cada caso.

### CONCLUSIÓN
El código muestra cómo enviar funciones como parámetros, cómo aplicar el método de Simpson 1/3 y cómo calcular el error de cada resultado usando programación funcional básica en Scala.