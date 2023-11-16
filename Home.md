
# Programación Funcional y Reactiva
## Trabajo de consulta
## **Higher Order Functions**
## **Objetivos:**
### Aplicar los conocimientos sobre funciones de orden superior.
### Enviar una función como parámetro.
## Descripción: Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese método estable lo siguiente:

<img width="323" alt="image" src="https://github.com/Tefo007f/proyectoPF_B1/assets/151063470/4234ea9e-0f90-4630-8ad4-9a4113265042">

# Función integración

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
    val valX = (a + b) / 2.0
    val aprox = (b - a) / 6.0 * (f(a) + 4.0 * f(valX) + f(b))
    aprox
}

```


## Puntos clave:
* f es una función que se pasa como argumento y representa la función que se integrará.
* a y b son los límites de integración.
* valX calcula el punto medio del intervalo.
* aprox es la aproximación de la integral utilizando la fórmula de Simpson 1/3.

## Margen de Error
```scala
  def margenError(valorEsperado: Double,valorObtenido :Double): Double = Math.abs(valorEsperado-valorObtenido)

```


### Define una función llamada margenError que toma dos parámetros de tipo Double: 
* valorEsperado
* valorObtenido. 
### Su objetivo es calcular el margen de error entre dos valores.
