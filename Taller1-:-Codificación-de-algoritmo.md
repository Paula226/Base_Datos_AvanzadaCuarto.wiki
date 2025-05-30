
```java

/**
 *
 * @author Paula Lopez
 */
public class taller1 {

    public static void merge(int[] A, int p, int q, int r) {
        int n1 = q - p + 1; // Longitud de A[p : q]
        int n2 = r - q;     // Longitud de A[q + 1 : r]

        // Crear arreglos temporales L y R
        int[] L = new int[n1];
        int[] R = new int[n2];

        // Copiar A[p : q] en L
        for (int i = 0; i < n1; i++) {
            L[i] = A[p + i];
        }

        // Copiar A[q + 1 : r] en R
        for (int j = 0; j < n2; j++) {
            R[j] = A[q + 1 + j];
        }

        int i = 0; // Índice para recorrer L
        int j = 0; // Índice para recorrer R
        int k = p; // Índice para llenar en A

        // Mezclar L y R nuevamente en A[p : r]
        while (i < n1 && j < n2) {
            if (L[i] <= R[j]) {
                A[k] = L[i];
                i++;
            } else {
                A[k] = R[j];
                j++;
            }
            k++;
        }

        // Copiar los elementos restantes de L, si hay alguno
        while (i < n1) {
            A[k] = L[i];
            i++;
            k++;
        }

        // Copiar los elementos restantes de R, si hay alguno
        while (j < n2) {
            A[k] = R[j];
            j++;
            k++;
        }
    }

    public static void main(String[] args) {
        int[] array = {12, 11, 13, 5, 6, 7};
        merge(array, 0, 2, 5); // Ejemplo de mezcla
        for (int num : array) {
            System.out.print(num + " ");
        }
    }
}
**RESULTADO 🫠

run:
5 6 7 12 11 13 BUILD SUCCESSFUL (total time: 0 seconds)


```

Aprendí cómo funciona la función merge, que es parte fundamental del ordenamiento por mezcla (Merge Sort). Para que el arreglo completo quede ordenado, debo aplicar mergeSort recursivamente, no solo una mezcla.

Dividí el arreglo en dos partes: {12, 11, 13} y {5, 6, 7}.
Usé arreglos temporales para guardar esas partes.
Luego comparé y mezclé los valores en orden.

