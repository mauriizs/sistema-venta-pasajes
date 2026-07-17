# Recursividad — explicación para la defensa

Documento de estudio para defender la parte de **recursividad** del TP. Cubre tres
cosas y nada más (que es lo que hay que defender): **qué es la recursividad**, **cómo
la apliqué en mi proyecto** y **cómo funciona**.

---

## 1. Qué es la recursividad

Una función **recursiva** es una función que **se llama a sí misma** para resolver un
problema, partiéndolo en una versión más chica del mismo problema, hasta llegar a un
caso tan simple que se resuelve directo.

La idea de fondo: *"para resolver esto grande, resolvé una versión un poquito más
chica de lo mismo, y yo me encargo del último pasito."*

Toda recursión tiene **dos partes obligatorias**:

1. **Caso base** — la condición de corte. El problema tan chico que ya se resuelve
   sin volver a llamarse. **Sin esto, la función se llama infinitamente** y explota
   (`RecursionError` en Python).
2. **Caso recursivo** — la función se llama a sí misma, pero con un problema **más
   chico**, acercándose al caso base.

Si el caso recursivo no se acerca al caso base, nunca corta. Ese es el bug clásico.

---

## 2. Cómo la apliqué en mi proyecto

La apliqué en la función **`contar_libres`** del módulo `src/asientos.py` (Capa 1,
lógica pura). Esa función recibe la **grilla de asientos** de un micro (la matriz 5x4)
y devuelve **cuántos asientos libres hay**.

### Qué es la grilla

El micro tiene 5 filas y 4 columnas = 20 asientos. Se representa como una **lista de
listas** (una matriz):

```python
grilla = [
    ["L", "L", "O", "L"],   # fila 1
    ["L", "O", "L", "L"],   # fila 2
    ["L", "L", "L", "L"],   # fila 3
    ["O", "L", "L", "L"],   # fila 4
    ["L", "L", "L", "L"],   # fila 5
]
```

- Cada `"L"` = asiento **Libre**; cada `"O"` = asiento **Ocupado**.
- La lista de afuera contiene las **5 filas**.
- Cada fila es a su vez una lista con los **4 asientos** (columnas).
- Cada asiento es un **str** (`"L"` u `"O"`).

Por eso el tipo es `list[list[str]] -> int`: entra una lista de listas de strings y
sale un entero (la cantidad de libres).

### Por qué elegí esta función (y no otra)

- **Es un caso genuino de recursión**, no forzado: "contar los elementos de una
  colección" se expresa naturalmente como *"lo que aporta el primero + contar el
  resto"*.
- **Es una función pura de Capa 1** → fácil de testear y sin efectos colaterales.
- **No pisa otros conceptos del TP2.** El `reduce` vive en `calcular_recaudacion`; si
  hubiera puesto la recursión ahí, habría borrado el `reduce`. Acá conviven ambos.
- **Riesgo casi nulo:** cambié solo el *cómo* cuenta, no *qué* devuelve. Los 82 tests
  siguieron en verde.

---

## 3. Cómo funciona

### El código

```python
def contar_libres(grilla: list[list[str]]) -> int:
    if not grilla:                          # CASO BASE: no quedan filas → 0
        return 0
    primera_fila = grilla[0]                # la fila que se cuenta ahora
    resto = grilla[1:]                       # todas las filas menos la primera (lista nueva)
    return primera_fila.count(LIBRE) + contar_libres(resto)   # CASO RECURSIVO
```

### Línea por línea

- **`if not grilla:`** — `not grilla` es `True` cuando la lista **está vacía** (`[]`).
  Es el **caso base**: si no quedan filas, no hay libres que sumar → devuelvo `0`.
  Además evita el crash de hacer `grilla[0]` sobre una lista vacía.
- **`primera_fila = grilla[0]`** — agarra la **primera fila** (índice 0).
- **`resto = grilla[1:]`** — rebanada (*slice*) "desde el índice 1 hasta el final":
  todas las filas **menos la primera**. Es la "grilla más chica". Importante: **no
  modifica la grilla original**, crea una **lista nueva** más corta.
- **`primera_fila.count(LIBRE)`** — `.count()` es un método de las listas que devuelve
  **cuántas veces aparece** un valor. Acá cuenta las `"L"` de esa fila. (`LIBRE` es la
  constante `"L"` definida arriba del módulo).
- **`+ contar_libres(resto)`** — le suma lo que devuelva la función **llamándose a sí
  misma** con la grilla más chica.

### Cómo se va vaciando la grilla (la clave)

La grilla que entra la primera vez tiene 5 filas, nunca está vacía. Se **vacía sola**
porque cada llamada le saca la primera fila con `grilla[1:]`:

```
Llamada 1 recibe 5 filas → le saca 1 → pasa 4 filas
Llamada 2 recibe 4 filas → le saca 1 → pasa 3 filas
Llamada 3 recibe 3 filas → le saca 1 → pasa 2 filas
Llamada 4 recibe 2 filas → le saca 1 → pasa 1 fila
Llamada 5 recibe 1 fila  → le saca 1 → pasa 0 filas → []
Llamada 6 recibe []      → ¡VACÍA! → caso base → devuelve 0 y CORTA
```

Siempre es `[1:]` (nunca `[2:]`), pero cada llamada recibe una lista **más corta** que
la anterior. No es un bucle con un índice que avanza: son **llamadas distintas**, cada
una con su propia grilla más chica.

### Ejemplo completo (grilla mini de 2 filas)

```python
grilla = [
    ["L", "O"],    # fila 1 → 1 libre
    ["L", "L"],    # fila 2 → 2 libres
]
```

**Ida (se apilan las llamadas en pausa):**
```
contar_libres([f1, f2]) → return 1 + [esperando...]
                                     contar_libres([f2]) → return 2 + [esperando...]
                                                                     contar_libres([]) → return 0
```

**Vuelta (se resuelven de adentro hacia afuera):**
```
contar_libres([])       devolvió 0
contar_libres([f2])   → 2 + 0 = 2
contar_libres([f1,f2])→ 1 + 2 = 3
```

**Resultado: 3 libres.** Cada `+` queda **en pausa** esperando el resultado de la
llamada de adentro; recién cuando esa termina, se hace la suma. Esas esperas se
guardan en la **pila de llamadas** (*call stack*). Por eso la recursión usa más
memoria que un `for`: guarda todas las esperas pendientes.

---

## 4. Recursión vs. iteración (por si lo preguntan)

La versión anterior de la función era **iterativa** (con un doble `for`):

```python
def contar_libres(grilla):
    total = 0
    for fila in grilla:
        for celda in fila:
            if celda == LIBRE:
                total += 1
    return total
```

Ambas dan el mismo resultado. Diferencias:

- **Recursión:** más cercana a la definición del problema ("primero + resto"), código
  más corto. Usa más memoria (la pila de llamadas).
- **Iteración:** más eficiente en memoria. A veces menos elegante para problemas que
  son recursivos por naturaleza.

A la escala de este sistema (grilla de 5 filas → 5 niveles de recursión) la diferencia
de rendimiento es **despreciable**, y no hay ningún riesgo de desbordar la pila.

---

## 5. Machete de preguntas probables

- **¿Cuál es el caso base?** → La grilla vacía (`if not grilla`) → devuelve `0`.
- **¿Cuál es el caso recursivo?** → `primera_fila.count(LIBRE) + contar_libres(resto)`.
- **¿Cómo garantizás que corte?** → Cada llamada achica la grilla (`[1:]`), así que
  tarde o temprano llega a vacía (el caso base).
- **¿Modificás la grilla original?** → No. `grilla[1:]` crea una lista nueva; la
  original no se toca.
- **¿Por qué acá y no en otra función?** → Es un caso genuino (contar una colección),
  es pura y testeable, y no pisa el `reduce` que vive en `calcular_recaudacion`.
- **¿No es más eficiente el `for`?** → Sí, en memoria. Pero a esta escala (5 filas) da
  igual, y la versión recursiva es la que pide la consigna. No hay riesgo de
  `RecursionError`.
- **¿Qué pasa si la grilla tuviera miles de filas?** → Ahí la recursión podría
  desbordar la pila; para ese caso convendría la iterativa. No es el caso de este
  sistema (siempre 5 filas).
