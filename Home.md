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

## Descripcion

Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese método establece lo siguiente:

$$\int_{a}^{b} f(x)dx \cong (b – a) \frac{[f(a) + 4f(x) + f(b)]}{6}$$

En donde:

$$x̄ = \frac{(a + b)}{2}$$

Un ejemplo de aproximación es el siguiente:

$$I = \int_{3}^{5} (-x^2 + 8x – 12)dx \cong 7.33$$

Utilizando los conceptos expuestos anteriormente debe:

1. Crear una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función f(x). Se recomienda analizar lo siguiente:
    1. El tipo de dato que deberá devolver la función integración
    2. Cuáles son los parámetros que recibe la función

2. Aproximar el valor de las siguientes integrales definidas usando la funcion integracion creada en el paso 1.

3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:

$$|\text{valorEsperado} - \text{valorObtenido}|$$

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.
