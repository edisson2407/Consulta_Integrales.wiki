# Cálculo de Integral Definida usando Método de Simpson 1/3

En este ejemplo, se define la función \( f(x) \) como una función lambda. Luego, se crea una función llamada `integracion` que utiliza el método de integración de Simpson 1/3 para calcular la integral definida de una función dada en un intervalo dado.

## Código en Scala

```scala

EJERCICIO 1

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

//------------------------------------------------------------------------------//

EJERCICIO 2

val f2 = (x : Double) => 3 * math.pow(x, 2)


val aprox2 = integracion(f2,0,2)

val margenError2 = mError(8.00, aprox2 )

//------------------------------------------------------------------------------//

EJERCICIO 3

val f3 = (x : Double) => x + 2 * math.pow(x, 2) - math.pow(x, 3) + 5 * math.pow(x, 4)


val aprox3 = integracion(f3,-1,1)

val margenError3 = mError(3.333, aprox3 )


//------------------------------------------------------------------------------//

EJERCICIO 4

val f4 = (x : Double) => (2*x + 1) / math.pow(x,2) + x


val aprox4 = integracion(f4,1,2)

val margenError4 = mError(1.09861, aprox4 )


//------------------------------------------------------------------------------//

EJERCICIO 5

val f5 = (x : Double) => math.pow(math.E, x)


val aprox5 = integracion(f5,0,1)

val margenError5 = mError(1.71828, aprox5 )

//------------------------------------------------------------------------------//

EJERCICIO 6

val f6 = (x : Double) => 1 / math.sqrt(x-1)


val aprox6 = integracion(f6,2,3)

val margenError6 = mError(0.828427, aprox6)

//------------------------------------------------------------------------------//

EJERCICIO 7

val f7 = (x : Double) => 1 / 1 + math.pow(x,2)


val aprox7 = integracion(f7,0,1)

val margenError7 = mError(0.785398, aprox7)
```

## Resultados

```scala
RESULTADO 1

val f: Double => Double = Lambda$2406/0x000000080195c3f0@f5c5806



def integracion(f: Double => Double, a: Int, b: Int): Double


def mError(y: Double, z: Double): Double


val aprox: Double = 7.333333333333333


val margenError: Double = 0.0033333333333329662

-------------------------------------------------------------------------

RESULTADO 2

val f2: Double => Double = Lambda$2490/0x000000080199e3f0@37e40048


val aprox2: Double = 8.0

val margenError2: Double = 0.0

-------------------------------------------------------------------------

RESULTADO 3

val f3: Double => Double = Lambda$2491/0x000000080199f3a0@3015c99


val aprox3: Double = 4.666666666666667

val margenError3: Double = 1.3336666666666668

-------------------------------------------------------------------------

RESULTADO 4

val f4: Double => Double = Lambda$2492/0x00000008019a03f0@4ceb2ace


val aprox4: Double = 3.875

val margenError4: Double = 2.77639

-------------------------------------------------------------------------

RESULTADO 5

val f5: Double => Double = Lambda$2494/0x00000008019a13a0@7cc9303b


val aprox5: Double = 1.286380304743174

val margenError5: Double = 0.4318996952568259

-------------------------------------------------------------------------

RESULTADO 6

val f6: Double => Double = Lambda$2495/0x00000008019a2350@d854ddd


val aprox6: Double = 0.9511844635310913

val margenError6: Double = 0.1227574635310913

-------------------------------------------------------------------------

RESULTADO 7

val f7: Double => Double = Lambda$2498/0x00000008019a3300@46f282e0


val aprox7: Double = 1.1666666666666667

val margenError7: Double = 0.3812686666666667
```