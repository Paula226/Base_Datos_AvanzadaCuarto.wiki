```java
public class GeneradorAleatorio {

    public static void main(String[] args) {
        int cantidad = 50;             // Cantidad de números a generar
        long semilla = 2025L;          // Valor inicial (semilla) para el generador

        double[] numeros = generarNumeros(semilla, cantidad);

        System.out.println("Primeros 10 números pseudoaleatorios:");
        for (int i = 0; i < 10; i++) {
            System.out.println(numeros[i]);
        }
    }

    public static double[] generarNumeros(long semilla, int total) {
        long a = 1664525L;             // Multiplicador
        long c = 1013904223L;          // Incremento
        long m = (long) Math.pow(2, 32); // Módulo

        double[] resultados = new double[total];
        long estado = semilla;

        for (int i = 0; i < total; i++) {
            estado = (a * estado + c) % m;
            resultados[i] = (double) estado / m;  // Normalización entre 0 y 1
        }

    }
}
```