# Indicaciones para el PowerPoint — Recursividad

Contenido slide por slide para la defensa **individual** de la parte de recursividad.

> **IMPORTANTE — cómo tiene que ser este PowerPoint.** Es **corto y directo**: el profe
> aclaró que la defensa individual es breve (tiene que pasar todo el curso). **Sin
> carátula ni presentación formal**: se arranca directo al tema. Solo hay que mostrar
> tres cosas: **qué es la recursividad**, **cómo la apliqué en el proyecto** y **cómo
> funciona**. Nada de rellenar. Son **4 slides**.

Cada slide tiene dos partes:

- **En pantalla:** lo que se ve en la diapositiva (poco texto, claro, sirve de ancla).
- **Notas (guion):** lo que leo yo para hablar. Van al **panel de notas** de cada
  diapositiva (Vista → Página de notas). No es libreto textual: son disparadores.

Para generar el `.pptx`: pasarle a Claude web SOLO este archivo, pidiendo las notas en
el panel de notas de cada slide.

---

## Slide 1 — Qué es la recursividad

**En pantalla:**
- Una función que **se llama a sí misma** para resolver un problema, partiéndolo en
  una versión más chica del mismo problema.
- Dos partes obligatorias:
  - **Caso base:** condición de corte (el problema más chico, se resuelve directo).
  - **Caso recursivo:** se llama a sí misma con un problema más chico.
- Sin caso base → bucle infinito (`RecursionError`).

**Notas (guion):**
- La idea: "para resolver lo grande, resolvé una versión más chica de lo mismo".
- El caso base es el freno; el caso recursivo tiene que **acercarse** al caso base,
  sino nunca corta.

---

## Slide 2 — Dónde la apliqué

**En pantalla:**
- Función `contar_libres(grilla)` en `asientos.py` (Capa 1, lógica pura).
- Recibe la **grilla de asientos** (matriz 5x4 de `"L"`/`"O"`) y devuelve **cuántos
  asientos libres** hay.
- Grilla = lista de listas: 5 filas, cada una con 4 asientos (str `"L"` u `"O"`).

**Notas (guion):**
- Elegí esta función porque "contar una colección" es un caso **genuino** de
  recursión, no forzado: *lo que aporta el primero + contar el resto*.
- Es pura y testeable, y no pisa el `reduce` (que vive en `calcular_recaudacion`).
- Antes era un doble `for`; lo pasé a recursión sin cambiar qué devuelve → los 82
  tests siguieron en verde.

---

## Slide 3 — Cómo funciona (el código)

**En pantalla:**
```python
def contar_libres(grilla):
    if not grilla:                 # caso base: grilla vacía → 0
        return 0
    primera_fila = grilla[0]       # primera fila
    resto = grilla[1:]             # todas menos la primera
    return primera_fila.count("L") + contar_libres(resto)
```

**Notas (guion):**
- **Caso base:** `if not grilla` → la lista está vacía → devuelvo `0` (y evito el
  crash de indexar vacío).
- **Caso recursivo:** cuento las `"L"` de la primera fila y le sumo lo que devuelva la
  función sobre el **resto** de las filas.
- `grilla[1:]` = "desde la fila 1 al final": saca la primera. Crea una **lista nueva**,
  no toca la original.

---

## Slide 4 — El recorrido (cómo corta)

**En pantalla:**
- La grilla se **vacía sola**: cada llamada le saca una fila.
  - `5 filas → 4 → 3 → 2 → 1 → 0 (vacía) → caso base → 0`
- Cada suma queda **en pausa** esperando la llamada de adentro; se resuelven de la más
  profunda hacia afuera. Ej: `1 + (2 + (0)) = 3`.

**Notas (guion):**
- Aclarar: siempre es `[1:]`, pero cada llamada recibe una lista más corta → por eso
  corta. No es un bucle con índice que avanza; son llamadas distintas.
- Las esperas se guardan en la **pila de llamadas**; por eso la recursión usa más
  memoria que un `for`. A 5 filas es despreciable, sin riesgo de `RecursionError`.
- Cierre: "es un uso simple pero genuino de recursión, testeado y sin romper nada del
  sistema".
