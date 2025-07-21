## Propósito de la unidad (continuación)

Esta sección busca profundizar en los algoritmos probabilistas, su eficiencia en problemas complejos y su aplicación en simulaciones y estimaciones, como en física, economía o inteligencia artificial, donde los métodos deterministas son menos prácticos.

### Características Clave

- **Aleatoriedad controlada**: Usan distribuciones probabilísticas para decisiones, garantizando resultados predecibles en promedio.
- **Eficiencia**: Ideales para problemas con grandes espacios de búsqueda, como optimización o verificación.
- **Aplicaciones**: Desde estimar integrales hasta criptografía.

### Algoritmos Las Vegas y Monte Carlo

- **Las Vegas**: Siempre correctos, pero con tiempo variable (ej. Quicksort con pivote aleatorio, \(O(n \log n)\) esperado).
- **Monte Carlo**: Soluciones probables, con error controlable (ej. Miller-Rabin para primalidad).

### Tiempo Esperado

Se calcula como \(E[T] = \sum P(x) \cdot T(x)\), donde \(P(x)\) es la probabilidad de una ejecución y \(T(x)\) su tiempo. Compara eficiencia con métodos deterministas.

### Ejemplo: Estimación de \(\pi\) con Monte Carlo

```java
import java.util.Random;

public class EstimacionPi {
    public double estimarPi(int numPuntos) {
        Random rand = new Random();
        int dentroCirculo = 0;
        for (int i = 0; i < numPuntos; i++) {
            double x = rand.nextDouble() * 2 - 1;
            double y = rand.nextDouble() * 2 - 1;
            if (x * x + y * y <= 1) dentroCirculo++;
        }
        return 4.0 * dentroCirculo / numPuntos;
    }

    public static void main(String[] args) {
        EstimacionPi estimador = new EstimacionPi();
        int puntos = 1000000;
        System.out.println("Estimación de π: " + estimador.estimarPi(puntos));
    }
}
```

**Explicación**: Genera puntos aleatorios en un cuadrado \([-1, 1]^2\), verifica si están en el círculo unitario y aproxima \(\pi\) con la proporción de puntos (multiplicada por 4). Más puntos mejoran la precisión.

### Ventajas y Limitaciones

- **Ventajas**: Simples, escalables, útiles en problemas complejos.
- **Limitaciones**: Dependen del generador aleatorio; Monte Carlo tiene probabilidad de error.

### Aplicaciones

- Optimización (recocido simulado).
- Simulaciones (finanzas, física).
- Criptografía (generación de primos).
