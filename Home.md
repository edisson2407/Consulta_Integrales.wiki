## Programación Funcional y Reactiva

## Trabajo de Consulta: Integrales Definidas y Higher Order Functions

#### Objetivos:

- Aplicar los conocimientos sobre funciones de orden superior.
- Enviar una función como parámetro.

![Scala Programming Language](https://www.weetechsolution.com/wp-content/uploads/2022/04/What-is-the-Scala-Programming-Language-Used-For.jpg)

---

## Introducción

En este trabajo de consulta, exploraremos conceptos clave en programación funcional y reactiva, centrándonos en la aplicación de funciones de orden superior y el envío de funciones como parámetros. Además, abordaremos el tema de integrales definidas en el contexto de la programación.

## Funciones de Orden Superior

Las funciones de orden superior son aquellas que pueden aceptar funciones como parámetros y/o devolver funciones como resultados. Este concepto es fundamental en programación funcional, permitiendo un código más modular y flexible.

## Ejemplo de Función de Orden Superior en Scala**

```scala
// Función que toma otra función como parámetro
def aplicarOperacion(x: Int, f: Int => Int): Int = {
  f(x)
}

// Uso de la función de orden superior
val resultado = aplicarOperacion(5, (x) => x * 2)
En este ejemplo, aplicarOperacion es una función de orden superior que toma un entero x y una función f, aplicando la función f al valor x.

