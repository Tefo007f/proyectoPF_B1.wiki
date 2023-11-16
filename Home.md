
# Programación Funcional y Reactiva
## Trabajo de consulta
## **Higher Order Functions**
## **Objetivos:**
### Aplicar los conocimientos sobre funciones de orden superior.
### Enviar una función como parámetro.
## Descripción: Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese método estable lo siguiente:
El método de Simpson 1/3 es una técnica de integración numérica que se utiliza para estimar el valor de una integral definida. Es una forma de aproximación que utiliza polinomios de segundo grado (parábolas) para conectar puntos equidistantes en una función y calcular el área bajo la curva.

La idea básica del método de Simpson 1/3 implica dividir el intervalo de integración en segmentos pequeños y aplicar una fórmula que utiliza tanto los extremos de cada segmento como su punto medio para calcular el área. Estos puntos se conectan mediante parábolas, y la integral se aproxima sumando el área de todas estas parábolas.

<img width="323" alt="image" src="https://github.com/Tefo007f/proyectoPF_B1/assets/151063470/4234ea9e-0f90-4630-8ad4-9a4113265042">

# Función integración

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
    val valX = (a + b) / 2.0
    val aprox = (b - a) / 6.0 * (f(a) + 4.0 * f(valX) + f(b))
    aprox
}

```


**## Puntos clave:**
* f es una función que se pasa como argumento y representa la función que se integrará.
* a y b son los límites de integración.
* valX calcula el punto medio del intervalo.
* aprox es la aproximación de la integral utilizando la fórmula de Simpson 1/3.

**## Margen de Error**
```scala
  def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)

```


### Define una función llamada margenError que toma dos parámetros de tipo Double: 
* valorEsperado
* valorObtenido. 
### Su objetivo es calcular el margen de error entre dos valores.

## Ecuaciones a operar.
<img width="385" alt="image" src="https://github.com/Tefo007f/proyectoPF_B1/assets/151063470/9f80f56f-4cd5-4faf-9627-f06251051bff">

## Ecuaciones en Scala:

```scala
    def ec1(x: Double): Double = { -Math.pow(x, 2) + 8 * x - 12 }
    def ec2(x: Double): Double = { 3 * Math.pow(x, 2) }
    def ec3(x: Double): Double = { x + 2 * Math.pow(x, 2) - Math.pow(x, 3) + 5 * Math.pow(x, 4) }
    def ec4(x: Double): Double = { ((2*x)+1)/((x*x)+x)} 
    def ec5(x: Double): Double = { Math.pow(Math.E, x)}
    def ec6(x: Double): Double = { 1 / Math.sqrt(x - 1)}
    def ec7(x: Double): Double = {1 /(1+Math.pow(x, 2)) }
```

## Clase Math
La clase Math proporciona un conjunto de métodos estáticos para realizar operaciones matemáticas comunes, como funciones trigonométricas, logaritmos, exponenciales, redondeo, operaciones de potenciación, raíces cuadradas, entre otras.
### Métodos de la clase Math de Scala utilizados :

* Math.pow(base, exponente): Utilizado en ec1, ec2, ec3, ec5 para calcular potencias.
* Math.E: Utilizado en ec5 para representar el número de Euler (e).
* Math.sqrt(valor): Utilizado en ec6 para calcular la raíz cuadrada.
* Math.pow(base, exponente), Math.pow(x, 2): Usado en ec7 para calcular potencias de x.

### Cada una de estas funciones toma un argumento x de tipo Double y realiza operaciones matemáticas en él:

1. **`def ec1(x: Double): Double = { -Math.pow(x, 2) + 8 * x - 12 }`**
La función `ec1` toma un número `x` y calcula `-x^2 + 8x - 12`, utilizando la potencia (`Math.pow`) para elevar `x` al cuadrado y luego realiza
operaciones de multiplicación y resta.

2. **`def ec2(x: Double): Double = { 3 * Math.pow(x, 2) }`**
`ec2` calcula `3x^2`, utilizando la potencia para elevar `x` al cuadrado y multiplicándolo por 3.

3. **`def ec3(x: Double): Double = { x + 2 * Math.pow(x, 2) - Math.pow(x, 3) + 5 * Math.pow(x, 4) }`**
Esta función `ec3` realiza múltiples operaciones matemáticas en `x`: suma `x`, suma `2x^2`, resta `x^3` y suma `5x^4`.

4. **`def ec4(x: Double): Double = { ((2*x)+1)/((x*x)+x)}`**
`ec4` calcula `(2x + 1) / (x^2 + x)` realizando operaciones de multiplicación y suma en el numerador y denominador.

5. **`def ec5(x: Double): Double = { Math.pow(Math.E, x)}`**
La función `ec5` calcula `e^x`, usando la función exponencial con base `e` y elevando `x` a esa potencia.

6. **`def ec6(x: Double): Double = { 1 / Math.sqrt(x - 1)}`**
`ec6` calcula `1 / sqrt(x - 1)`, utilizando la función raíz cuadrada (`Math.sqrt`). Es importante considerar que esta función puede generar un error si `x` es menor o igual a 1 debido a la raíz cuadrada de un número negativo.

7. **`def ec7(x: Double): Double = {1 /(1+Math.pow(x, 2)) }`**
`ec7` calcula `1 / (1 + x^2)`, realizando la suma en el denominador y luego dividiendo 1 por el resultado.

Estas funciones toman un número `x` de tipo `Double` como entrada y realizan cálculos matemáticos diferentes para devolver un valor de tipo `Double` como resultado.


## Ejecución y presentación de las aproximaciones 
El siguiente bloque de código  demuestra el cálculo de aproximaciones numéricas en base a las diversas funciones matemáticas creadas anteriormente, seguido por la presentación en la consola de los resultados obtenidos y sus correspondientes márgenes de error.

```scala
// Ejemplo de uso para la función de aproximación de 3 & 5
  val aprox1 = integracion(ec1, 3, 5)
  println(s"El resultado de la integración es: ${integracion(ec1, 3, 5)} " +
    s"y su margen de error es ${margenError(7.33, aprox1)}")

   val aprox2 = integracion(ec2, 0, 2)
  println(s"El resultado de la integración es: ${integracion(ec2, 3, 5)} " +
    s"y su margen de error es ${margenError(8.0, aprox2)}")

   val aprox3 = integracion(ec3, -1, 1)
  println(s"El resultado de la integración es: ${integracion(ec3, 3, 5)} " +
    s"y su margen de error es ${margenError(3.333, aprox3)}")

   val aprox4 = integracion(ec4, 1, 2)
  println(s"El resultado de la integración es: ${integracion(ec4, 3, 5)} " +
    s"y su margen de error es ${margenError(1.0986, aprox4)}")

   val aprox5 = integracion(ec5, 0, 1)
  println(s"El resultado de la integración es: ${integracion(ec5, 3, 5)} " +
    s"y su margen de error es ${margenError(1.718228, aprox5)}")

   val aprox6 = integracion(ec6, 2, 3)
  println(s"El resultado de la integración es: ${integracion(ec6, 3, 5)} " +
    s"y su margen de error es ${margenError(0.822842, aprox6)}")

   val aprox7 = integracion(ec7, 0, 1)
  println(s"El resultado de la integración es: ${integracion(ec7, 3, 5)} " +
    s"Margen de error es ${margenError(0.785398, aprox7)}")

```

## Para cada función ec1, ec2, ..., ec7, se está realizando lo siguiente:

* Se calcula la aproximación numérica de la integral definida de la función en un rango dado utilizando la función integracion. Se imprime en la consola el resultado de la aproximación de la integral y su margen de error utilizando la función margenError. Por ejemplo, para ec1: `val aprox1 = integracion(ec1, 3, 5)`
`println(s"El resultado de la integración es: ${integracion(ec1, 3, 5)} " +`  `s"y su margen de error es ${margenError(7.33, aprox1)}")`

* aprox1 calcula la aproximación numérica de la integral definida de ec1 en el intervalo de 3 a 5. 
* Luego, se imprime el resultado de la aproximación de la integral junto con el margen de error entre el valor esperado (7.33) y el valor obtenido (aprox1).
* Esto se repite para cada una de las funciones ec2, ec3, ..., ec7, donde se calcula la aproximación de la integral definida en diferentes rangos y se imprime en la consola el resultado junto con su margen de error.

### Resultados:
<img width="740" alt="image" src="https://github.com/Tefo007f/proyectoPF_B1/assets/151063470/514e2034-0750-4a77-a0e7-0159de1d9773">

