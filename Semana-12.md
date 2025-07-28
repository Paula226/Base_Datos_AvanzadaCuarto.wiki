## Algoritmos de Ordenación Principales

### Merge Sort (Ordenamiento por mezcla)
- **Estrategia**: Divide y vencerás. Divide el arreglo en mitades, ordena cada mitad recursivamente y luego las fusiona.
- **Complejidad**: `O(n log n)` en todos los casos.
- **Estabilidad**: Sí, conserva el orden relativo de elementos iguales.
- **Uso típico**: Ideal para grandes volúmenes de datos y cuando se requiere estabilidad.
<img width="824" height="390" alt="image" src="https://github.com/user-attachments/assets/2226c75e-f13d-4bf7-9d34-acba04d882f3" />


### Quick Sort (Ordenamiento rápido)
- **Estrategia**: Divide y vencerás. Selecciona un pivote, reordena los elementos alrededor de él y aplica recursión.
- **Complejidad**: `O(n log n)` promedio, pero puede llegar a `O(n²)` en el peor caso.
- **Estabilidad**: No es estable por defecto.
- **Uso típico**: Muy eficiente en la práctica, especialmente con buenos pivotes.

<img width="786" height="382" alt="image" src="https://github.com/user-attachments/assets/279a541a-cdaf-46f1-ae0b-a5a0a8972ae7" />

---

## Nociones Clave

### Beneficios de la Estrategia

#### Merge Sort
- Rendimiento consistente en todos los casos.
- Ideal para listas enlazadas y archivos grandes.
- Estable y fácil de paralelizar.

#### Quick Sort
- Muy rápido en la práctica.
- Ordenamiento *in-place* (sin uso extra de memoria).
- Fácil de implementar y adaptar.

---

## Bibliografía


- ASIMOV Ingeniería – [¿Qué es Merge Sort?](https://asimov.es)

- ASIMOV Ingeniería – [¿Qué es Quick Sort?](https://asimov.es)