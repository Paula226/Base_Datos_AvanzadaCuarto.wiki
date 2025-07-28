## 🎲 Generación de Números Pseudoaleatorios

###  ¿Qué son?
Son secuencias de números que **parecen aleatorios**, pero se generan mediante **algoritmos deterministas**. Se usan en simulaciones, criptografía, juegos, y algoritmos probabilistas.

### Algoritmo clásico: Congruencial Lineal
```python
def generador_congruencial_lineal(a, c, m, semilla, n):
    numeros = []
    x = semilla
    for _ in range(n):
        x = (a * x + c) % m
        numeros.append(x / m)  # Normalizado entre 0 y 1
    return numeros

# Ejemplo
numeros = generador_congruencial_lineal(a=1664525, c=1013904223, m=2**32, semilla=42, n=10)
print(numeros)
```
# Algoritmos Probabilistas

## ¿Qué son?
Son algoritmos que usan decisiones aleatorias para resolver problemas. No siempre garantizan una solución exacta, pero suelen ser más rápidos o eficientes.

## Tipos:
- **Monte Carlo**: Puede fallar, pero con baja probabilidad.
- **Las Vegas**: Nunca da una solución incorrecta; si falla, lo admite.

---

# Algoritmos de Monte Carlo

## ¿Qué hacen?
Usan muestreo aleatorio para estimar valores. Por ejemplo, calcular π simulando puntos dentro de un círculo.

## Ejemplo: Estimar π
```python


def estimar_pi(n):
    dentro = 0
    for _ in range(n):
        x, y = random.random(), random.random()
        if x**2 + y**2 <= 1:
            dentro += 1
    return (4 * dentro) / n

print("Estimación de π:", estimar_pi(100000))
```

### Algoritmos de Las Vegas
## ¿Qué hacen?
Usan aleatoriedad pero nunca devuelven una solución incorrecta. Si no encuentran solución, lo admiten y repiten.

## Ejemplo: Encontrar un número en una lista
```python
def buscar_valor(lista, objetivo):
    while True:
        i = random.randint(0, len(lista) - 1)
        if lista[i] == objetivo:
            return i  # Solución correcta

# Ejemplo
lista = [3, 7, 1, 9, 5]
print("Índice del 9:", buscar_valor(lista, 9))
```

##  Bibliografías

1. Babai, L. (1979). *Algoritmos probabilistas*. Universidad de Zaragoza.  
   [https://webdiis.unizar.es/asignaturas/EDA/ea/slides/8-Algoritmos%20probabilistas.pdf](https://webdiis.unizar.es/asignaturas/EDA/ea/slides/8-Algoritmos%20probabilistas.pdf)

2. Ramos Segura, L. (2022). *Métodos de Monte Carlo y sus aplicaciones* [TFG, Universidad de Almería].  
   [https://repositorio.ual.es/bitstream/handle/10835/13173/RAMOS%20SEGURA,%20LORENA.pdf](https://repositorio.ual.es/bitstream/handle/10835/13173/RAMOS%20SEGURA,%20LORENA.pdf)

3. Martínez-López, F. J., et al. (2021). *Algoritmo de Las Vegas. Factorización de enteros*. Dialnet.  
   [https://dialnet.unirioja.es/descarga/articulo/8180674.pdf](https://dialnet.unirioja.es/descarga/articulo/8180674.pdf)
