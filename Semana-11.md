#  Divide y Vencerás

## 
La estrategia **Divide y Vencerás** consiste en:

- Dividir el problema en subproblemas más pequeños.  
- Resolver cada subproblema de forma recursiva.  
- Combinar las soluciones para obtener el resultado final.  

Esta técnica es clave en algoritmos eficientes como búsqueda binaria, ordenación y multiplicación de matrices.

---

## 1. Búsqueda Binaria


Permite encontrar un elemento en un arreglo **ordenado** en tiempo logarítmico.

### Algoritmo

- Comparar el objetivo con el elemento central.  
- Si son iguales → retornar índice.  
- Si es menor → buscar en mitad izquierda.  
- Si es mayor → buscar en mitad derecha.

### Código Java

```java
public class BusquedaBinaria {
    public static int buscar(int[] arreglo, int objetivo) {
        int inicio = 0, fin = arreglo.length - 1;
        while (inicio <= fin) {
            int medio = (inicio + fin) / 2;
            if (arreglo[medio] == objetivo) return medio;
            else if (arreglo[medio] < objetivo) inicio = medio + 1;
            else fin = medio - 1;
        }
        return -1; // No encontrado
    }
}
```
# Complejidad Temporal

- **Mejor caso:** O(1)  
- **Promedio y peor caso:** O(log n)

---

# 2. Ordenación por Fusión (Merge Sort)

## 

Divide el arreglo en mitades, las ordena recursivamente y luego las fusiona.

## Algoritmo

- Si el arreglo es pequeño, usar inserción.  
- Dividir en dos subarreglos U y V.  
- Ordenar U y V recursivamente.  
- Fusionar en el arreglo original.

## Proceso de Fusión

- Comparar elementos de U y V.  
- Usar centinelas (∞) para facilitar la fusión.

## Complejidad Temporal

- O(n log n) en todos los casos.

---

# 3. Ordenación Rápida (Quicksort)

##

Selecciona un pivote y reordena el arreglo alrededor de él.

## Algoritmo

- Si el subarreglo es pequeño, usar inserción.  
- Seleccionar un pivote.  
- Reordenar:  
  - Elementos menores a la izquierda.  
  - Elementos mayores a la derecha.  
- Aplicar Quicksort recursivamente.

## Ejemplo

Ordenar: `[6, 2, 3, 8, 11, 9, 1, 10, 5, 7, 5, 4, 12]`

## Complejidad Temporal

- Promedio: O(n log n)  
- Peor caso: O(n²) (si el pivote es mal elegido)

---

#  4. Búsqueda de la Mediana

##  

La mediana puede obtenerse usando la técnica de partición de Quicksort.

##  Algoritmo

- Elegir un pivote (idealmente cercano a la mediana).  
- Particionar el arreglo.  
- La mediana estará en la posición central tras particionar.

##  Complejidad Temporal

- O(n) en promedio usando selección aleatoria.

---

# 5. Multiplicación de Matrices

##

Multiplicación clásica de matrices cuadradas de tamaño n × n.

##  Código Java

```java
public static void multiplicar(int[][] a, int[][] b, int[][] c) {
    int n = a.length;
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            c[i][j] = 0;

    for (int k = 0; k < n; k++)
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                c[i][j] += a[i][k] * b[k][j];
}

