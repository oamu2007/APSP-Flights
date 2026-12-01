# Floyd–Warshall con tres aeropuertos

Ejemplo didáctico con conexiones dirigidas y pesos ficticios en kilómetros.

**A → B** (400 km) · **B → C** (350 km) · **A → C** (950 km)

## 1. Matriz inicial de distancias

`D[i][j]` guarda la mejor distancia conocida desde `i` hasta `j`. Arrancamos con **0** en la diagonal, el peso de cada conexión directa y **∞** donde no hay conexión directa.

| Desde ↓ / Hasta → | A | B | C |
|:------------------|--:|--:|--:|
| **A** | 0 | 400 | **950** |
| **B** | ∞ | 0 | 350 |
| **C** | ∞ | ∞ | 0 |

## 2. Probar un intermediario por ronda

Antes de cada ronda ya tenemos las mejores distancias usando como escalas los aeropuertos de las rondas anteriores. Con `k` habilitado, comparamos el camino anterior con el que pasa por `k`. Por eso `k` es el bucle exterior. Para cada `k` recorremos todos los orígenes `i` y destinos `j`.

```text
D[i][j] = min(D[i][j], D[i][k] + D[k][j])
```

| Ronda | Qué ocurre |
|:------|:-----------|
| **k = A** | La matriz queda igual. Ningún otro aeropuerto llega a A. |
| **k = B** | La distancia A → C baja de 950 a 750 km. |
| **k = C** | La matriz queda igual. Desde C no sale ninguna conexión a otro aeropuerto. |

### La actualización en `k = B`

```text
D[A][C] = min(D[A][C], D[A][B] + D[B][C])
        = min(950, 400 + 350)
        = 750 km
```

| Desde ↓ / Hasta → | A | B | C |
|:------------------|--:|--:|--:|
| **A** | 0 | 400 | **750** |
| **B** | ∞ | 0 | 350 |
| **C** | ∞ | ∞ | 0 |

## 3. Recuperar la ruta con los predecesores

`P[i][j]` guarda el aeropuerto justo antes de `j` en el mejor camino desde `i`. Para un vuelo directo, ese predecesor es el origen. Así iniciamos con `P[A][B] = A`, `P[A][C] = A` y `P[B][C] = B`.

Cuando mejora A → C por B, copiamos el predecesor del último tramo. `P[A][C]` pasa de **A** a **B**.

```text
P[A][C] ← P[B][C] = B
```

| Desde ↓ / Hasta → | A | B | C |
|:------------------|:-:|:-:|:-:|
| **A** | — | A | **B** |
| **B** | — | — | B |
| **C** | — | — | — |

Para reconstruir, mantenemos la fila **A**. Empezamos en **C**, leemos `P[A][C] = B` y luego `P[A][B] = A`. Invertimos la lista `[C, B, A]`.

**Ruta mínima  A → B → C  |  750 km**

## 4. Tiempo y memoria

| Recurso | De dónde sale | Complejidad |
|:--------|:--------------|:------------|
| Tiempo | `V` valores de `k` × `V` orígenes × `V` destinos | **O(V³)** |
| Espacio adicional | Dos matrices de `V × V`, una para distancias y otra para predecesores | **O(V²)** |

[Implementación en C++](../include/floyd_warshall.hpp)
