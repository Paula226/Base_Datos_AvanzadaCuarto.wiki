#  Algoritmos Voraces

## 

-Los algoritmos voraces y sus aplicaciones en problemas de optimización, especialmente en grafos no dirigidos.

 -Se busca identificar cuándo esta estrategia es adecuada y cómo puede ofrecer soluciones eficientes, aunque no siempre óptimas.

-Se aplican a problemas de optimización 


-Siguen una heurística mediante la cual toma decisiones locales en cada apso, de manera muy eficiente, con la esperanza locales en cada paso, de manera muy eficiente, con la esperanza de poder encontrar un óptomo global tras una serie de pasos.

---

## Características

Los algoritmos voraces (greedy) se basan en tomar decisiones que parecen las mejores en cada paso, sin considerar el impacto futuro. Son rápidos y fáciles de implementar, pero no siempre garantizan la solución óptima.

| Característica             | Descripción                                                                 |
|----------------------------|------------------------------------------------------------------------------|
| Selección local óptima     | Elige la mejor opción disponible en cada etapa                              |
| No reconsideración         | No se revisan decisiones anteriores                                          |
| Subestructura óptima       | La solución global incluye soluciones óptimas a subproblemas                |
| Alta eficiencia            | Menor complejidad que otros enfoques como backtracking o programación dinámica |

---

# Algoritmos Voraces

• **Ventajas**  
– Son fáciles de implementar  
– Producen soluciones eficientes  
– A veces encuentran la solución óptima  

• **Desventajas**  
– No todos los problemas de optimización se resuelven con algoritmos voraces  
– La búsqueda de un óptimo local no implica encontrar un óptimo global  
– Dificultad de encontrar la función de selección que garantice la elección óptima


## Aplicaciones en Grafos No Dirigidos

Los algoritmos voraces se utilizan en grafos no dirigidos para resolver problemas como:

- **Árbol de expansión mínima (MST)**: conectar todos los nodos con el menor costo posible.
- **Caminos más cortos**: como el algoritmo de Dijkstra.
- **Codificación eficiente**: como los códigos de Huffman.

---
# Árbol de Expansión Mínima (MST)

## ¿Para qué sirve?

Se utiliza en:

- Planificación de redes eléctricas.  
- Redes de telecomunicaciones.  
- Diseño de carreteras o rutas óptimas de conexión.

---

##  Algoritmo de Kruskal 

```java
import java.util.*;

class Arista implements Comparable<Arista> {
    int u, v, peso;
    Arista(int u, int v, int peso) {
        this.u = u; this.v = v; this.peso = peso;
    }
    public int compareTo(Arista otra) {
        return this.peso - otra.peso;
    }
}

public class KruskalSimple {
    static int[] padre;

    static int encontrar(int x) {
        return padre[x] == x ? x : (padre[x] = encontrar(padre[x]));
    }

    static boolean formaCiclo(Arista a) {
        return encontrar(a.u) == encontrar(a.v);
    }

    static void unir(int u, int v) {
        padre[encontrar(v)] = encontrar(u);
    }

    public static void main(String[] args) {
        int n = 4;
        List<Arista> aristas = Arrays.asList(
            new Arista(0, 1, 10),
            new Arista(0, 2, 6),
            new Arista(0, 3, 5),
            new Arista(1, 3, 15),
            new Arista(2, 3, 4)
        );

        padre = new int[n];
        for (int i = 0; i < n; i++) padre[i] = i;

        Collections.sort(aristas); // Ordenar aristas por peso
        for (Arista a : aristas) {
            if (!formaCiclo(a)) {
                System.out.println(a.u + " - " + a.v + " : " + a.peso);
                unir(a.u, a.v);
            }
        }
    }
}
```
