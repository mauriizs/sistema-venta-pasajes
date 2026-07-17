# Sesión anterior

## Fecha
2026-07-17.

## Punto de partida
Todo el código terminado y entregado (82 tests en verde, recursividad ya implementada
en `contar_libres` y pusheada a `main` y `develop`). Material de defensa y PowerPoint
listos. Venía a medias solo la **práctica oral de la defensa individual** de recursividad.

## Qué hicimos hoy
Sesión 100% de práctica oral. **No se tocó código** (se leyó `src/asientos.py` y los
puntos donde se llama `contar_libres`, nada más).

### Primera tanda de preguntas (respondidas y corregidas)
1. **Qué es la recursividad** — bien. Ajuste: los subproblemas son *del mismo tipo* que
   el original, no partes cualesquiera.
2. **Las dos partes obligatorias** — bien (caso base / caso recursivo, con la versión
   más chica del problema). Corrección de vocabulario: la recursión **no "itera"**, se
   *llama* o *invoca*; decir "iterar" invita a la pregunta "¿entonces es un ciclo?".
3. **Dónde se aplicó** — bien. Precisiones: lo que cuenta es la constante `LIBRE`
   (`"L"`), y `contar_libres` **recibe la grilla ya construida**, no las ventas (la
   arma `construir_grilla`; la grilla no se persiste).

### Dudas que planteó Mauri (resueltas)
- **"¿Por qué tan simple / por qué no en otro lado?"** → Argumento fuerte: la grilla es
  la **única estructura anidada** del sistema (todo lo demás son listas planas de dicts
  y sets), así que es el mejor lugar posible para un "primero + resto". Sumado a: la
  recursión se evalúa por estar bien justificada, no por ser complicada; y el otro
  candidato (`calcular_recaudacion`) estaba ocupado por el `reduce` del TP2.
- **`if not grilla`** → No es `not in`. Una lista vacía es falsa en Python, así que
  `not grilla` se traduce literal como **"si la grilla está vacía"**.
- **"Recursivo por naturaleza"** → No lo decreta nadie: se prueba viendo si la
  definición del problema se referencia a sí misma sin forzarla ("los libres de una
  grilla = los de la primera fila + los del resto"). Señal de que NO lo es: necesitar
  parámetros extra (índice, acumulador) = `for` disfrazado. Matiz honesto: contar una
  lista es un caso genuino pero *suave*; el caso de manual son los árboles.
- **Dónde se llama la función** → En la **lógica de viajes** (calcula `libres` y
  `ocupacion` de cada viaje del listado, y filtra los completos en la vista del
  boletero) y en el **menú del boletero** (usa los libres como tope al pedir la
  cantidad de pasajeros, y chequea contra 0 si el viaje está completo). Más 3 tests.

### Segunda tanda de preguntas (respondidas y corregidas)
4. **Cómo se garantiza que corte** — correcta. Se sumó: baja **exactamente una fila por
   llamada**, así que no puede saltearse el caso base.
5. **Si `grilla[1:]` modifica la original** — correcta (no la modifica). Ajustes: el
   slice **crea una lista nueva** (no es la original "con otros parámetros"); es una
   copia **superficial** (las filas se comparten), y no rompe nada porque la función
   **solo lee** (`count`), nunca escribe → es pura.
6. **Qué pasa por dentro con 5 filas** — acertó el número (**6 llamadas**: 5 + 1 del
   caso base), pero **cayó en la trampa**: dijo que las sumas se resuelven "lineal /
   secuencial". El orden real es **inverso al de las llamadas** (LIFO): primero baja
   hasta el fondo sin sumar nada y recién ahí suma de abajo hacia arriba; la primera
   llamada es la última en terminar. También: se dice **pila de llamadas**, no "llamada
   de pila". **Este es el punto más flojo y quedó marcado para repasar.**
7. **Recursión vs. `for`** — muy buena, con el mejor argumento adentro (`FILAS` es
   constante en 5, riesgo nulo). Correcciones: es desbordamiento **de pila** (*stack
   overflow*), no de memoria — Python corta cerca de las **1000 llamadas** con
   `RecursionError`. Y no decir "la recursiva es mejor" a secas: en velocidad y memoria
   gana el `for`; la recursiva gana en **expresividad**. Respuesta afilada: "con 5 filas
   la diferencia es irrelevante, elijo la que expresa mejor el problema; si la grilla
   pudiera crecer sin límite, usaría el `for`".

## Estado actual
- Código y entrega: sin cambios respecto de la sesión anterior (todo listo).
- Práctica oral: tandas 1 y 2 hechas. El fondo está en las 7 preguntas; lo que falta
  pulir es vocabulario (pila / no memoria, inverso / no secuencial, invocar / no iterar).
- La sesión se cortó por errores de API. Quedó pendiente elegir entre repasar la
  pregunta 6 o encarar la tercera tanda.
