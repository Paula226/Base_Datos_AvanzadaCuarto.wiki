# Algoritmos Probabilistas

Los **algoritmos probabilistas** utilizan decisiones aleatorias durante su ejecución. A diferencia de los algoritmos deterministas, su comportamiento puede variar incluso con la misma entrada.

Se clasifican principalmente en dos tipos:

- **Algoritmos Monte Carlo**: pueden producir resultados incorrectos con baja probabilidad.
- **Algoritmos Las Vegas**: siempre devuelven un resultado correcto o indican fallo; el tiempo de ejecución es variable.

Estos algoritmos se emplean cuando las soluciones exactas son muy costosas, o para obtener buenos resultados promedio en problemas complejos.

Una caracteristica fundamental es:

El mismo algoritmo puede comportarse de distinta forma aplicando a los mismos datos 

---

## 6.1 Tiempo Esperado

En el análisis de algoritmos probabilistas, no siempre interesa el peor caso, sino el **tiempo esperado** de ejecución, que se calcula como el promedio ponderado según las probabilidades de cada posible ejecución.

### 
El **tiempo esperado** es el valor medio del tiempo que un algoritmo toma al ejecutarse múltiples veces con decisiones aleatorias.


## 6.2 Algoritmos Numéricos Probabilistas

Los **algoritmos numéricos probabilistas** se usan para resolver problemas matemáticos complejos mediante técnicas de muestreo y simulación aleatoria.

### Objetivo

Aproximar soluciones cuando el cálculo exacto es muy costoso, como en:

- Cálculo de integrales complicadas.
- Estimación de áreas o volúmenes.
- Generación de soluciones aproximadas con control de error.

### Ejemplos

#### 🔹 Método de Monte Carlo

Se basa en generar números aleatorios para simular el comportamiento de un sistema. Un ejemplo típico es calcular el valor de π arrojando puntos aleatorios en un cuadrado y viendo cuántos caen dentro de un círculo inscrito.

#### 🔹 Prueba de primalidad probabilista

Algoritmos como el **de Miller-Rabin** permiten verificar si un número es primo con alta probabilidad, mucho más rápido que métodos deterministas.

---

## 📊 Propiedades Relevantes

| Propiedad             | Descripción                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| **Exactitud**         | Los resultados son aproximados, pero con error controlado.                  |
| **Velocidad**         | Más rápidos que los métodos deterministas en muchos casos prácticos.        |
| **Estabilidad numérica** | Evalúa cómo errores pequeños afectan el resultado final del algoritmo.   |

---

##  Bibliografías 

- **Wikipedia:**
  - [Algoritmo probabilista](https://es.wikipedia.org/wiki/Algoritmo_probabilista)
  - [Algoritmo de Las Vegas](https://es.wikipedia.org/wiki/Algoritmo_de_Las_Vegas)
  - [Estabilidad numérica](https://es.wikipedia.org/wiki/Estabilidad_num%C3%A9rica)


