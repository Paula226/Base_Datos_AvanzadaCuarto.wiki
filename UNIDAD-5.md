# Búsqueda Binaria: Resumen

La **búsqueda binaria** aplica la estrategia **Divide y Vencerás** para localizar eficientemente un elemento en una colección ordenada. 

## Propósito
Optimizar la búsqueda en colecciones ordenadas mediante la reducción del rango de búsqueda, logrando una complejidad temporal de O(log n).

## Fundamentos de Divide y Vencerás
1. **Fragmentar**: Divide el problema en subproblemas más pequeños.
2. **Conquistar**: Resuelve cada subproblema recursivamente.
3. **Ensamblar**: Combina las soluciones para resolver el problema original.

## Mecanismo de la Búsqueda Binaria
- Opera en una colección ordenada.
- Compara el valor buscado con el elemento central del rango.
- Reduce el rango a la mitad izquierda o derecha según la comparación.
- Repite hasta encontrar el elemento o agotar el rango.

## Implementación en Java
```java
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

**Nota**: Requiere una colección ordenada. Ideal para arreglos estáticos.

# Talleres de Algoritmos Divide y Vencerás

## Taller 1: Búsqueda Binaria
1. Implementar la búsqueda binaria recursiva (`BinRec`) para un arreglo ordenado `T` y un elemento `x`. Devuelve el índice donde `x` debería insertarse si no está en el arreglo.
   ```java
   public static int BinRec(int[] T, int i, int j, int x) {
       if (i == j) {
           return i;
       }
       int k = (i + j) / 2;
       if (x <= T[k]) {
           return BinRec(T, i, k, x);
       } else {
           return BinRec(T, k + 1, j, x);
       }
   }

   public static int BinRecBin(int[] T, int x) {
       int n = T.length;
       if (n == 0 || x < T[n - 1]) {
           return n + 1;
       } else {
           return BinRec(T, 0, n, x);
       }
   }
   ```

2. Implementar la búsqueda binaria iterativa (`BinIter`) para un arreglo ordenado `T` y un elemento `x`. Devuelve el índice donde `x` debería insertarse.
   ```java
   public static int BinIter(int[] T, int x) {
       int n = T.length;
       if (x > T[n - 1]) {
           return n;
       }
       int i = 0;
       int j = n;
       while (i < j) {
           int k = (i + j) / 2;
           if (x >= T[k]) {
               j = k;
           } else {
               i = k + 1;
           }
       }
       return i;
   }
   ```

## Taller 2: Ordenación por Fusión (Merge Sort)
1. Implementar el algoritmo de ordenación por fusión para un arreglo `T` de tamaño `n`.
   ```java
   public static void ordenarPorFusion(int[] T, int i, int j) {
       if (j - i <= 1) {
           return;
       }
       int k = (i + j) / 2;
       ordenarPorFusion(T, i, k);
       ordenarPorFusion(T, k, j);
       fusionar(T, i, k, j);
   }

   public static void fusionar(int[] T, int i, int k, int j) {
       int[] U = new int[j - i];
       int p = i, q = k, r = 0;
       while (p < k && q < j) {
           if (T[p] <= T[q]) {
               U[r++] = T[p++];
           } else {
               U[r++] = T[q++];
           }
       }
       while (p < k) {
           U[r++] = T[p++];
       }
       while (q < j) {
           U[r++] = T[q++];
       }
       for (r = 0; r < U.length; r++) {
           T[i + r] = U[r];
       }
   }
   ```

## Taller 3: Ordenación Rápida (Quicksort)
1. Implementar el algoritmo de ordenación rápida para un arreglo `T` de tamaño `n`.
   ```java
   public static void quicksort(int[] T, int i, int j) {
       if (j - i <= 1) {
           return;
       }
       int p = particion(T, i, j);
       quicksort(T, i, p);
       quicksort(T, p + 1, j);
   }

   public static int particion(int[] T, int i, int j) {
       int pivot = T[i];
       int left = i + 1;
       int right = j - 1;
       while (left <= right) {
           while (left <= right && T[left] <= pivot) {
               left++;
           }
           while (left <= right && T[right] > pivot) {
               right--;
           }
           if (left < right) {
               int temp = T[left];
               T[left] = T[right];
               T[right] = temp;
           }
       }
       int temp = T[i];
       T[i] = T[right];
       T[right] = temp;
       return right;
   }
   ```

## Taller 4: Búsqueda de la Mediana
1. Implementar un algoritmo para encontrar el k-ésimo elemento más pequeño en un arreglo `T` usando particiones (similar a Quicksort).
   ```java
   public static int selectKth(int[] T, int k, int i, int j) {
       if (j - i <= 1) {
           return T[i];
       }
       int p = particion(T, i, j);
       int q = p - i + 1;
       if (k == q) {
           return T[p];
       } else if (k < q) {
           return selectKth(T, k, i, p);
       } else {
           return selectKth(T, k - q, p + 1, j);
       }
   }
   ```

## Taller 5: Multiplicación de Matrices
1. Implementar la multiplicación de matrices estándar para matrices `A` y `B` de tamaño `n x n`.
   ```java
   public static void multiplicar(int[][] A, int[][] B, int[][] C) {
       int n = A.length;
       for (int i = 0; i < n; i++) {
           for (int j = 0; j < n; j++) {
               C[i][j] = 0;
               for (int k = 0; k < n; k++) {
                   C[i][j] += A[i][k] * B[k][j];
               }
           }
       }
   }
   ```

2. Ejercicio: Dividir matrices `A` y `B` de tamaño 3x3 en submatrices y realizar la multiplicación usando el enfoque de divide y vencerás (como Strassen, si aplica).

## Taller 6: Multiplicación de Números Grandes
1. Implementar la multiplicación de dos números grandes usando el método de divide y vencerás, como se muestra en el ejemplo de 981 * 1234.
   ```java
   public static long multiplicarGrandes(long a, long b, int n) {
       if (n <= 1) {
           return a * b;
       }
       int m = n / 2;
       long w = a / (long)Math.pow(10, m);
       long x = a % (long)Math.pow(10, m);
       long y = b / (long)Math.pow(10, m);
       long z = b % (long)Math.pow(10, m);
       long p = multiplicarGrandes(w, y, m);
       long q = multiplicarGrandes(x, z, m);
       long r = multiplicarGrandes(w + x, y + z, m);
       return (long)(p * Math.pow(10, 2 * m) + (r - p - q) * Math.pow(10, m) + q);
   }
   ```

## Taller 7: Exponenciación Rápida
1. Implementar la exponenciación rápida para calcular `a^n` en tiempo logarítmico.
   ```java
   public static long expRapida(long a, long n) {
       if (n == 0) {
           return 1;
       }
       if (n % 2 == 0) {
           long temp = expRapida(a, n / 2);
           return temp * temp;
       } else {
           long temp = expRapida(a, (n - 1) / 2);
           return a * temp * temp;
       }
   }
   ```

