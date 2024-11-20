# Funciones de Orden Superior

Uno de los métodos de integración numérica se denomina como Simpson 1/3. Es especialmente útil cuando no es posible calcular la integral de forma analítica. Se basa en la aproximación de la función por un polinomio de segundo grado. Ese método estable lo siguiente:

![image](https://github.com/user-attachments/assets/4906200e-53bd-4f81-91c7-7b61fd59c8fd)

En donde:

![image](https://github.com/user-attachments/assets/48a6a16d-df3c-430a-9987-74eca0bef559)

Teniendo en cuenta esto es importante tomar encuentra:
1. El tipo de dato que devolverá la función integración
Por la naturaleza de esta función es posible deducir que va a devolver un número real, por lo tanto, un Double.
2. ¿Cuáles son los parámetros que recibe la función? 
Los datos que recibe son una función de tipo Double => Double, junto con los parámetros a y b, que acompañan a la función siendo de tipo Double.

Con esto podemos definir nuestra función a la cual vamos a dar nombre de "integracion":

def integracion (f:(Double => Double), a: Double, b: Double): Double

Por consiguiente, su cuerpo va a ser el método Simpson 1/3, donde tenemos que calcular la media para su posterior uso, por tanto:

val (media: Double) = (a + b) / 2

Por ultimo, el calculo necesario:

(b - a) * ((f(a) + 4 * f(media) + f(b)) / 6)

Uniendo todo esto quedaría:

def integracion(f: (Double => Double), a: Double, b: Double): Double = {
  val (media: Double) = (a + b) / 2
  (b - a) * ((f(a) + 4 * f(media) + f(b)) / 6)
}

Siguiendo el hilo, el siguiente paso van a ser los datos que van a ser enviados, por tanto:

val f: Double => Double = (x: Double) => (Función a ser enviada)

Donde val f es de tipo Double => Double debido a que recibe un valor de tipo Double, en este caso x, y devuelve el calculo de la función que va a ser ingresado, el cual también es de tipo Double. Para entender el procedimiento es importante tomar en cuenta que x va a ir tomando cada uno de los valores que seran enviados desde la funcion integracion, ejemplo: 

![image](https://github.com/user-attachments/assets/93996a9f-3e0d-4310-936b-4c00bfb623b8)

val f: Double => Double = (x: Double) => 3 * x * x

a y b tomaran los limites de la funcion, por tanto:

a = 0; b = 2

Con ellos calculamos la media:

0 + 2 / 2 = 1

Ingresamos los datos en el cuerpo de la funcion integracion:

  (2 - 0) * ((f(0) + 4 * f(1) + f(2)) / 6)

En esto momento son enviados los resultados hacia la funcion que hara cada uno de los calculos, estos son f(2), f(1), f(0). La funcion calculara por cada uno de los valores enviados:

val f: Double => Double = (2: Double) => 3 * 2 * 2 = 12
val f: Double => Double = (1: Double) => 3 * 1 * 1 = 3
val f: Double => Double = (0: Double) => 3 * 0 * 0 = 0

Ya calculados estos valores serán devueltos para el paso final:

(2 - 0) * ((0 + 4 * 3 + 12) / 6) = 8

La función devuelve el resultado que en este caso es 8.

Existen casos donde puede existir un margen de error por ello, tener una función para calcular este caso es de gran ayuda. Tomando en cuenta el valor esperado y el valor obtenido se puede realizar una resta que nos dara con este margen.

![image](https://github.com/user-attachments/assets/0e5c7d8a-5034-4fad-8ce3-b6b9dd289536)

Sabemos que la funcion integracion trabaja con Double por tanto es deducible que los parametros que seran enviados como el que sera obtenido seran de este mismo tipo.

Transformando a codigo:

def error (valObtenido : Double, valEsperado: Double) : Double = (valEsperado - valObtenido).abs

Donde abs es una funcion que ejerce el valor absoluto al resultado final.

Definimos nuestros valores para la ejecucion de la funcion error

val valEsperado = valor
val valObtenido = integracion(parametros)

Y ejecutamos la funcion

error(valObtenido, valEsperado)

Con su resultado 







