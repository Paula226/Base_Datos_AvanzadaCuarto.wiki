# Mediana y Multiplicación de Matrices con Divide y Vencerás

## ¿Qué es Divide y Vencerás?

**Divide y Vencerás** es una técnica algorítmica que consiste en dividir un problema grande en subproblemas más pequeños del mismo tipo, resolverlos de manera recursiva y luego combinar sus soluciones para resolver el problema original.

### Etapas:
1. **Dividir**: Separar el problema en subproblemas más pequeños.
2. **Conquistar (Resolver)**: Resolver los subproblemas de forma recursiva.
3. **Combinar**: Unir las soluciones de los subproblemas para obtener la solución final.

Este enfoque es especialmente útil cuando:
- El problema puede reducirse a problemas más pequeños similares.
- La combinación de las soluciones es más simple o rápida que resolver el problema completo desde cero.

---

## Mediana con Divide y Vencerás

La mediana de un conjunto de números es el valor que se encuentra en el centro del conjunto cuando está ordenado. Si el conjunto tiene tamaño par, es el promedio de los dos valores centrales.

### Problema:
Dado dos vectores ordenados de tamaño `n`, encontrar la mediana de la combinación de ambos sin unirlos completamente.

### Algoritmo:
1. Obtener la mediana de ambos vectores.
2. Comparar ambas medianas:
   - Si `mediana(X) < mediana(Y)`, descartar la mitad inferior de `X` y la mitad superior de `Y`.
   - Si `mediana(X) > mediana(Y)`, descartar la mitad superior de `X` y la mitad inferior de `Y`.
3. Repetir recursivamente hasta que queden 1 o 2 elementos.
4. Calcular la mediana final directamente.

### Complejidad:
- **O(log n)**: Muy eficiente para arreglos grandes.

Este enfoque evita fusionar los arreglos, ahorrando tiempo y espacio.

---

## Multiplicación de Matrices con Divide y Vencerás

La multiplicación de matrices tradicional tiene una complejidad de **O(n³)**. Con Divide y Vencerás, se puede reducir esta complejidad, especialmente con algoritmos como el de Strassen.

### Método clásico con Divide y Vencerás

1. Se divide cada matriz de tamaño `n × n` en 4 submatrices de tamaño `(n/2) × (n/2)`.
2. Se realizan multiplicaciones entre submatrices y se suman los resultados para formar la matriz resultante.

#### Ejemplo de estructura:
A = | A11 A12 | B = | B11 B12 |


| A21 A22 | | B21 B22 |



C = A × B, donde:



C11 = A11·B11 + A12·B21


C12 = A11·B12 + A12·B22


C21 = A21·B11 + A22·B21


C22 = A21·B12 + A22·B22



### Ventajas:
- Permite paralelizar el cálculo de las submatrices.
- Ideal para implementaciones recursivas.

### Algoritmo de Strassen

Strassen mejora el método clásico al reducir el número de multiplicaciones necesarias.

- Divide las matrices en submatrices.
- Realiza **7 multiplicaciones** y varias sumas/restas.
- Combina los resultados para formar la matriz final.

#### Complejidad:
- **O(n^2.807)**: Más rápida que el método clásico en matrices grandes.

---

## Comparación de Complejidades

| Problema                      | Método                         | Complejidad         |
|-------------------------------|--------------------------------|---------------------|
| Mediana de dos vectores       | Divide y Vencerás              | O(log n)            |
| Selección (mediana general)   | Mediana de medianas            | O(n)                |
| Multiplicación clásica        | Sin optimización               | O(n³)               |
| Multiplicación (Strassen)     | Divide y Vencerás optimizado   | O(n^2.807)          |

---

## Bibliografía en Español

- **Wikipedia (español):**
  - [Algoritmo Divide y Vencerás](https://es.wikipedia.org/wiki/Algoritmo_divide_y_vencer%C3%A1s)
  - [Multiplicación de matrices](https://es.wikipedia.org/wiki/Multiplicaci%C3%B3n_de_matrices)
  - [Algoritmo de Strassen](https://es.wikipedia.org/wiki/Algoritmo_de_Strassen)


