# Funciones de Orden Superior - Simpson 1/3

Uno de los métodos de integración numérica como **Simpson 1/3** es útil cuando no es posible calcular la integral de forma analítica. Se basa en la aproximación de la función por un polinomio de segundo grado. Este método establece lo siguiente:

![image](https://github.com/user-attachments/assets/4906200e-53bd-4f81-91c7-7b61fd59c8fd)

En donde:

![image](https://github.com/user-attachments/assets/48a6a16d-df3c-430a-9987-74eca0bef559)

Teniendo en cuenta esto, es importante tomar en cuenta antes de llevarla a código:
1. El tipo de dato que devolverá la función
* Por la naturaleza de este método numérico es posible deducir que va a devolver un número real, por lo tanto, **Double**.
2. ¿Cuáles son los parámetros que recibe la función? 
* Los datos que recibe son una **función de tipo Double => Double**, junto con los **parámetros a y b** (Limites), que acompañan a la función siendo de tipo **Double**.

* Con esto podemos definir la función a la cual se le da el nombre de `integracion`:

`def integracion (f:(Double => Double), a: Double, b: Double): Double`

* Por consiguiente, su cuerpo va a ser el método Simpson 1/3, donde tenemos que **calcular la media** para su posterior uso:

`val (media: Double) = (a + b) / 2`

* Por último, el cálculo del método numérico:

`(b - a) * ((f(a) + 4 * f(media) + f(b)) / 6)`

* Uniendo todo:

`def integracion(f: (Double => Double), a: Double, b: Double): Double = `

  `val (media: Double) = (a + b) / 2`

  `(b - a) * ((f(a) + 4 * f(media) + f(b)) / 6)`

* El siguiente paso van a ser los parámetros enviados:

`val f: Double => Double = (x: Double) => (Función a ser enviada)`

Donde `val f` es de **tipo Double => Double** debido a que recibe un valor de tipo Double, en este caso `x`. Devuelve el cálculo de la función que va a ser ingresada, el cual también es de tipo Double. Para comprender el procedimiento es importante tomar en cuenta que `x` va a ser reemplazado por cada uno de los valores de la función `integracion`

## Ejemplo

![image](https://github.com/user-attachments/assets/26a1039a-cf89-42f2-8bd9-6c0305f8c276)

`val f: Double => Double = (x: Double) => 1 / (1 + x * x)`

`a` y `b` tomaran los límites de la integral, por tanto:

`a = 0; b = 1`

* Con ellos calculamos la media:

`0 + 1 / 2 = 0.5`

* Ingresamos los datos en el cuerpo de la función `integracion`:

  `(1 - 0) * ((f(0) + 4 * f(0.5) + f(1)) / 6)`

* Son enviados los resultados hacia la función que hara cada uno de los cálculos, estos son `f(0)`, `f(0.5)`, `f(1)`. 

`val f: Double => Double = (x: Double) => 1 / (1 + 0 * 0) = 1`

`val f: Double => Double = (x: Double) => 1 / (1 + 0.5 * 0.5) = 0.8`

`val f: Double => Double = (x: Double) => 1 / (1 + 1 * 1) = 0.5`

* Estos valores serán devueltos para el paso final:

`(1 - 0) * ((1 + 4 * 0.8 + 0.5) / 6) = 0.783333`

La función devuelve el resultado que en este caso es **0.783333**.

### Margen de Error

Existen casos donde puede existir un margen de error, por ello tener una función para calcular este caso es de gran ayuda. Tomando en cuenta el valor esperado y el valor obtenido se puede realizar una resta que nos dara con este margen.

![image](https://github.com/user-attachments/assets/0e5c7d8a-5034-4fad-8ce3-b6b9dd289536)

La función `integracion` devuelve Double por tanto es deducible que los parámetros enviados serán de este mismo tipo.

* Codigo:

`def error (valObtenido : Double, valEsperado: Double) : Double = (valEsperado - valObtenido).abs`

Donde `abs` es un método que ejerce el valor absoluto al resultado final.

Se definen los valores para la ejecución de la función `error`

`val valEsperado = valor`

`val valObtenido = integracion(parametros)`

Se ejecuta la función, donde el valor esperado es igual a **0.785398**.

`error(valObtenido, valEsperado)`

Por tanto, la función 1 / (1 + x*x) es igual a **0.783333** y tiene un margen de error de **0.00206** respectivamente de la resta con **0.785398**.

## Ejemplos Practicos

![image](https://github.com/user-attachments/assets/8c6bd623-3d33-4fc0-b731-d6e94b28ed78)

* Función: -x*x + 8*x - 12
* Limites: a = 3; b = 5
* Valor Obtenido: 7.33
* Valor Esperado: 7.33
* Margen de error: 0.00

![image](https://github.com/user-attachments/assets/1daa805e-0220-4b66-aad1-d84979ac3ca3)

* Función: 3*x*x
* Limites: a = 0; b = 2
* Valor Obtenido: 8.0
* Valor Esperado: 8
* Margen de error: 0.00

![image](https://github.com/user-attachments/assets/ec6ca733-6b00-48f7-8134-30c34e16fd88)

* Función: x + 2*x*x - x*x*x + 5*x*x*x*x
* Limites: a = -1; b = 1
* Valor Obtenido: 4.6666
* Valor Esperado: 3.3333
* Margen de error: 1.3333

![image](https://github.com/user-attachments/assets/dffa78b2-b2b2-4e65-a6cf-7d0989a15f37)

* Función: (2*x + 1)/(x*x + x)
* Limites: a = 1; b = 2
* Valor Obtenido: 1.09999
* Valor Esperado: 1.09861
* Margen de error: 0.001389

![image](https://github.com/user-attachments/assets/f815463d-c5fa-4487-b26e-e4e420ea942d)

* Función: Math.pow(Math.E, x) 
* Limites: a = 0; b = 1
* Valor Obtenido: 1.71886
* Valor Esperado: 1.71828
* Margen de error: 0.000581

![image](https://github.com/user-attachments/assets/4c3f0ba7-5b6b-4779-b5f5-3b0270d53a2f)

* Función: 1/(Math.sqrt(x - 1))
* Limites: a = 2; b = 3
* Valor Obtenido: 0.828848
* Valor Esperado: 0.828427
* Margen de error: 0.00042185

## Codigo 

`def integracion(f: (Double => Double), a: Double, b: Double): Double = {`

  `val (media: Double) = (a + b) / 2`

  `(b - a) * ((f(a) + 4 * f(media) + f(b)) / 6)`

`}`

`val f: Double => Double = (x: Double) => 1/(Math.sqrt(x - 1))`

`def error (x : Double, y: Double) : Double = (x - y).abs`

`val valEsperado = 0.828427`

`val valObtenido = integracion(f, 2, 3)`

`error(valObtenido, valEsperado)`

