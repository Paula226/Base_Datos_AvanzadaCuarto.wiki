## ¿Qué es un grafo?

Un **grafo** es una estructura matemática compuesta por:

- **Vértices (nodos)**: representan entidades.  
- **Aristas (enlaces)**: representan relaciones entre los nodos.

Los grafos pueden ser:

- **No dirigidos**: las aristas no tienen dirección.  
- **Dirigidos (dígrafos)**: las aristas tienen una dirección específica, representada por flechas.
- **Conexos y no conexos**: Si partiendo desde un vertice y despplandozandones a traves de las aristas podemos  llegar a cualquier otro vertice del grafo decimos que el grafo es "conexo". En cambio, si existe al menos un vértice que no se puede llegar será porqué está desconectado. En este caso, seria ¨no conexo¨

---

## 2. Grafos Dirigidos

Un **grafo dirigido** se define como un conjunto de vértices conectados por **aristas orientadas**. Cada arista tiene un **origen** y un **destino**, lo que permite modelar relaciones asimétricas como:

- Redes sociales (quién sigue a quién).  
- Flujos de tráfico.  
- Dependencias en proyectos (**DAGs**).

**Características clave:**

- **Grado de entrada**: número de aristas que llegan a un nodo.  
- **Grado de salida**: número de aristas que salen de un nodo.  
- **Ciclos**: secuencias de aristas que regresan al nodo inicial.

---
# ¿Qué es un camino?

En teoría de grafos, un **camino** es una sucesión de vértices conectados por aristas, donde **cada vértice está unido al siguiente mediante una arista válida**.

- Si el grafo es **dirigido**, las aristas deben respetar la dirección establecida.
- Si es **no dirigido**, basta con que exista una conexión entre los vértices, sin importar el sentido.

---

## Tipos de caminos

| Tipo de camino     | Descripción                                                   |
|--------------------|---------------------------------------------------------------|
| **Camino simple**   | No repite vértices ni aristas.                               |
| **Camino cerrado**  | El primer y último vértice del recorrido son el mismo.       |
| **Camino dirigido** | Las aristas tienen dirección y deben seguirse como flechas.  |
| **Camino ponderado**| Las aristas tienen pesos; el camino puede tener un costo.    |
| **Camino más corto**| Camino entre dos vértices con la menor suma de pesos posible.|

---

## 3. Algoritmo de Prim

El **algoritmo de Prim** es un enfoque **voraz** para encontrar el **Árbol de Expansión Mínima (MST)** en un grafo **no dirigido y ponderado**.

### Funcionamiento:

1. Se parte de un nodo arbitrario.  
2. Se selecciona la arista de menor peso que conecta un nodo visitado con uno no visitado.  
3. Se repite hasta conectar todos los nodos sin formar ciclos.

### Aplicaciones:

- Diseño de redes eléctricas.  
- Optimización de cableado en telecomunicaciones.  
- Infraestructura de distribución (agua, gas, datos).

### Algoritmo de Prim 
<img width="908" height="366" alt="image" src="https://github.com/user-attachments/assets/cf3d12f9-1609-4276-808c-02995ec31cc1" />


### Grafo Dirigido 

<img width="662" height="448" alt="Captura de pantalla 2025-07-27 221302" src="https://github.com/user-attachments/assets/3ece0190-238a-4c60-8139-afa96f82c571" />

### Bibliografias:
•	TecnoDigital. (2025, enero 22). Algoritmo de Prim: Explicación y ejemplos claros. Informatec Digital. https://informatecdigital.com/algoritmo-de-prim/


•	AcademiaLab. (s.f.). Grafo dirigido. https://academia-lab.com/enciclopedia/grafo-dirigido/


•	StudySmarter. (2024, junio 17). Grafos dirigidos: Teoría, aplicaciones. https://www.studysmarter.es/resumenes/matematicas/matematicas-discretas/grafos-dirigidos/


•	Universidad Nacional de La Plata. (2016). Algoritmo de Prim [Objeto de aprendizaje]. SEDICI. http://sedici.unlp.edu.ar/handle/10915/61275

