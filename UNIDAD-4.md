
# Algoritmos Voraces

## Introducción
Los algoritmos voraces son una clase de algoritmos que se utilizan para resolver problemas de optimización. Estos algoritmos toman decisiones óptimas locales en cada paso, con la esperanza de encontrar una solución óptima global tras una serie de pasos. Son conocidos por ser rápidos y fáciles de implementar, aunque no siempre garantizan una solución óptima.

### Características
- **Rápidos y fáciles de implementar**: Su diseño simple permite una codificación directa y eficiente.
- **Aplicables a problemas de optimización**: Se utilizan en problemas donde se busca minimizar o maximizar una función objetivo.
- **No garantizan optimalidad**: Las decisiones locales no siempre conducen a una solución global óptima.
- **Heurística de decisiones locales**: Seleccionan la mejor opción en cada paso sin considerar el impacto en los pasos futuros.

## Ejemplo: Problema del Cambio de Monedas
El problema del cambio de monedas busca devolver una cantidad `n` utilizando el menor número posible de monedas de denominaciones dadas.

### Algoritmo
```python
def devolver_cambio(n):
    # Denominaciones de monedas disponibles
    C = [100, 25, 10, 5, 1]
    S = []  # Conjunto solución
    suma = 0  # Suma acumulada de las monedas

    while suma < n:
        # Seleccionar la mayor moneda que no exceda el resto
        x = max([c for c in C if suma + c <= n], default=None)
        if x is None:
            return "No se puede encontrar una solución"
        S.append(x)  # Agregar la moneda a la solución
        suma += x  # Actualizar la suma
    return S
```

### Explicación
1. **Inicialización**: Se define un conjunto de monedas disponibles `C` y un conjunto vacío `S` para almacenar la solución.
2. **Bucle voraz**: Mientras la suma de las monedas seleccionadas sea menor que `n`, se elige la mayor moneda posible que no exceda el monto restante.
3. **Condición de fallo**: Si no se encuentra una moneda adecuada, se devuelve un mensaje de error.
4. **Solución**: Se retorna el conjunto de monedas seleccionadas.

## Grafos y Algoritmos Voraces

### Tipos de Grafos
- **Grafos no dirigidos**: Las aristas no tienen dirección, es decir, la relación entre vértices es bidireccional.
- **Grafos dirigidos**: Las aristas tienen una dirección específica, lo que implica que la relación entre vértices es unidireccional.
- **Grafos conexos y no conexos**: Un grafo es conexo si existe un camino entre cualquier par de vértices; de lo contrario, es no conexo.

### Árboles
Un árbol es un grafo conexo y sin ciclos. Para obtener un árbol a partir de un grafo, se pueden eliminar aristas que formen ciclos, manteniendo la conectividad. Por ejemplo, en un grafo con vértices `{0, 1, 2, 3, 4, 5, 6}`, se pueden eliminar aristas como `(3, 1)`, `(4, 5)`, `(2, 3)`, `(3, 6)` para formar un árbol.

### Árbol de Recubrimiento Mínimo (MST)
Un **Árbol de Recubrimiento Mínimo** (MST, por sus siglas en inglés: Minimum Spanning Tree) es un subgrafo de un grafo conexo y ponderado que:
- Contiene todos los vértices del grafo original.
- Es acíclico (es un árbol).
- Minimiza la suma de los pesos de las aristas.

#### Algoritmo de Kruskal
El algoritmo de Kruskal construye un MST seleccionando aristas de menor peso mientras se evita la formación de ciclos.

```python
def kruskal(G):
    # G es un grafo con vértices N y aristas A con pesos
    T = []  # Árbol solución
    # Ordenar aristas por peso
    A = sorted(G['aristas'], key=lambda x: x[2])
    # Inicializar estructura para detectar ciclos (Union-Find)
    parent = {v: v for v in G['vertices']}
    rank = {v: 0 for v in G['vertices']}

    def find(v):
        if parent[v] != v:
            parent[v] = find(parent[v])
        return parent[v]

    def union(u, v):
        root_u, root_v = find(u), find(v)
        if root_u != root_v:
            if rank[root_u] < rank[root_v]:
                parent[root_u] = root_v
            elif rank[root_u] > rank[root_v]:
                parent[root_v] = root_u
            else:
                parent[root_v] = root_u
                rank[root_u] += 1

    for u, v, peso in A:
        if find(u) != find(v):
            T.append((u, v, peso))
            union(u, v)
    return T
```

#### Algoritmo de Prim
El algoritmo de Prim construye un MST comenzando desde un vértice arbitrario y añadiendo la arista de menor peso que conecte un vértice del árbol con uno fuera de él.

```python
def prim(G):
    import heapq
    N, A = G['vertices'], G['aristas']
    # Mapa de adyacencia para las aristas
    adj = {v: [] for v in N}
    for u, v, peso in A:
        adj[u].append((v, peso))
        adj[v].append((u, peso))
    
    T = []  # Conjunto de aristas del MST
    B = {N[0]}  # Conjunto de vértices incluidos
    pq = []  # Cola de prioridad para las aristas
    
    for v, peso in adj[N[0]]:
        heapq.heappush(pq, (peso, N[0], v))
    
    while B != set(N):
        peso, u, v = heapq.heappop(pq)
        if v not in B:
            T.append((u, v, peso))
            B.add(v)
            for w, peso_w in adj[v]:
                if w not in B:
                    heapq.heappush(pq, (peso_w, v, w))
    return T
```

### Caminos Más Cortos en Grafos Dirigidos
#### Algoritmo de Dijkstra
El algoritmo de Dijkstra encuentra los caminos más cortos desde un vértice origen a todos los demás en un grafo ponderado con pesos no negativos.

```python
def dijkstra(L, n, origen):
    import heapq
    D = [float('inf')] * (n + 1)  # Distancias
    D[origen] = 0
    C = set(range(1, n + 1))  # Vértices no visitados
    pq = [(0, origen)]  # Cola de prioridad: (distancia, vértice)
    
    while C:
        d_v, v = heapq.heappop(pq)
        if v not in C:
            continue
        C.remove(v)
        for w in range(1, n + 1):
            if w in C and L[v][w] != float('inf'):
                if D[w] > D[v] + L[v][w]:
                    D[w] = D[v] + L[v][w]
                    heapq.heappush(pq, (D[w], w))
    return D
```

#### Algoritmo de Floyd-Warshall
El algoritmo de Floyd-Warshall calcula las distancias más cortas entre todos los pares de vértices en un grafo ponderado.

```python
def floyd_warshall(C, n):
    # C es la matriz de costos, n es el número de vértices
    A = [[C[i][j] for j in range(n)] for i in range(n)]
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if A[i][k] != float('inf') and A[k][j] != float('inf'):
                    A[i][j] = min(A[i][j], A[i][k] + A[k][j])
    return A
```

## Ventajas y Desventajas
### Ventajas
- **Eficiencia**: Los algoritmos voraces son generalmente más rápidos que otras técnicas como la programación dinámica.
- **Simplicidad**: Su lógica es intuitiva y fácil de implementar.

### Desventajas
- **No siempre óptimos**: Pueden fallar en encontrar la solución óptima global.
- **Limitaciones**: No todos los problemas de optimización son adecuados para un enfoque voraz.

## Conclusión
Los algoritmos voraces son una herramienta poderosa para problemas de optimización donde las decisiones locales suelen conducir a soluciones aceptables. Sin embargo, su aplicabilidad depende de la estructura del problema, y es crucial verificar si la estrategia voraz produce una solución óptima. Ejemplos clásicos incluyen el problema del cambio, el árbol de recubrimiento mínimo (Kruskal y Prim) y los algoritmos de caminos más cortos (Dijkstra y Floyd-Warshall).
