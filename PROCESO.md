# Cálculo de Integral Definida usando Método de Simpson 1/3

En este ejemplo, se define la función \( f(x) \) como una función lambda. Luego, se crea una función llamada `integracion` que utiliza el método de integración de Simpson 1/3 para calcular la integral definida de una función dada en un intervalo dado.

## Código en Scala

```scala
// Definimos la función f(x) como una función lambda
val f = (x : Double) => - math.pow(x, 2) + 8*x - 12

// Creamos la función llamada 'integracion' que realiza la operación usando el método de Simpson 1/3
def integracion(f: Double => Double, a: Int, b: Int): Double = {
  val X = (a + b) / 2
  (b - a) * (f(a) + 4 * f(X) + f(b)) / 6
}

// Se define otra función para calcular el margen de error absoluto entre el valor esperado y la aproximación
def mError(y: Double, z: Double): Double = math.abs(y - z)

// Enviamos la función y los valores de a y b que son los límites de las integrales definidas
val aprox = integracion(f, 3, 5)

// Aquí se envía el valor esperado y la respuesta de la integral definida
val margenError = mError(7.33, aprox)
