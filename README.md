# Sistema de Venta de Pasajes de Micro

Aplicación de consola (CLI) en Python puro para gestionar y vender pasajes de
micro: usuarios con roles, catálogo de viajes, venta a varios pasajeros en una sola
operación, mapa de asientos y reportes, con persistencia en JSON y 82 tests unitarios.

> Proyecto grupal de **Algoritmos y Estructura de Datos I** · UADE

---

## Funcionalidades

- **Dos roles con menús propios:** administrador y boletero.
- **Gestión de viajes:** alta, modificación, baja (con borrado físico o cancelación
  lógica según tenga ventas o no).
- **Gestión de usuarios:** alta, desactivación y reseteo de clave, con protección
  anti-bloqueo (no se puede desactivar al último administrador activo).
- **Venta múltiple atómica:** se cargan varios pasajeros en una sola operación
  tipo "carrito"; nada se registra hasta confirmar (cancelar no deja rastros).
- **Mapa de asientos** 5x4 derivado en tiempo real de las ventas.
- **Anti-duplicados de DNI** por viaje y dentro de la misma compra.
- **Reportes:** recaudación total y destinos activos únicos.
- **Persistencia** automática en archivos JSON tras cada operación.

---

## Ejemplo de uso

Mapa de asientos durante una venta, con el primer pasajero ya cargado:

```
        MAPA DE ASIENTOS   (L=libre  O=ocupado)
        C1   C2   C3   C4
  Fila 1  O    L    L    L
  Fila 2  L    L    L    L
  Fila 3  L    L    L    L
  Fila 4  L    L    L    L
  Fila 5  L    L    L    L
```

Comprobante emitido al confirmar:

```
============================================
           COMPROBANTE DE PASAJE
============================================
  Ticket : T0001        Viaje: V001
  Empresa: Via Bariloche
  Tramo  : Buenos Aires -> Bariloche
  Fecha  : 20/05/2026   Hora: 14:30
  DNI    : 30111222
  Asiento: fila 1, columna 1
  Precio : $58,000.00
============================================
```

---

## Requisitos

- **Python 3.10 o superior** (se usan type hints con la sintaxis `X | None`).
- **Sin librerías externas:** usa únicamente la biblioteca estándar de Python.
- Funciona en cualquier sistema operativo (rutas relativas, sin configuración).

---

## Cómo ejecutar

```bash
git clone https://github.com/mauriizs/sistema-venta-pasajes.git
cd sistema-venta-pasajes/src
python main.py
```

### Primer arranque (modo fábrica)

La primera vez, el sistema arranca en **modo fábrica**: detecta que no hay un
administrador real y te guía para crear el primero (usuario y clave). Una vez
creado, el sistema pasa al funcionamiento normal y ya no vuelve a pedirlo.

> El estado de fábrica se reconoce porque existe el usuario `admin` con clave
> `admin`. Para volver a fábrica, basta con restaurar los archivos de `data/`.

### Menús según el rol

| Administrador | Boletero |
|---------------|----------|
| Ver cartelera (vista total) | Ver cartelera (solo viajes vendibles) |
| Alta / modificación / baja de viajes | Venta múltiple |
| Gestión de usuarios | Mis ventas (historial) |
| Reportes (recaudación y destinos) | |

En cualquier dato que se pida, ingresar `0` cancela y vuelve al nivel anterior.

---

## Tests

El proyecto incluye 82 pruebas unitarias con `unittest` (biblioteca
estándar). Se ejecutan desde la carpeta `src`:

```bash
python -m unittest discover -s tests
```

---

## Estructura del proyecto

```
sistema-venta-pasajes/
├── data/                     # Persistencia (archivos JSON)
│   ├── usuarios.json
│   ├── viajes.json
│   └── ventas.json           # Fuente de verdad de las ventas
├── src/
│   ├── main.py               # Punto de entrada y arranque
│   ├── menu_admin.py         # Menú del administrador
│   ├── menu_boletero.py      # Menú del boletero (venta múltiple)
│   ├── ui.py                 # Presentación: menús, tablas, input
│   ├── logica_usuarios.py    # Reglas de negocio de usuarios
│   ├── logica_viajes.py      # Reglas de negocio de viajes
│   ├── logica_ventas.py      # Reglas de negocio de ventas
│   ├── persistencia.py       # Lectura/escritura de los JSON
│   ├── validaciones.py       # Validaciones de formato (regex)
│   ├── finanzas.py           # Cálculos de dinero
│   ├── asientos.py           # Grilla de asientos (matriz)
│   └── tests/
│       └── test_sistema.py   # Pruebas unitarias
└── README.md
```

El sistema está organizado en **capas**, donde cada una solo depende de las
inferiores: lógica pura → persistencia → dominio → presentación → orquestación.
Esto mantiene la lógica de negocio testeable y aislada de la entrada/salida.

---

## Conceptos aplicados

| Concepto | Dónde se implementa |
|----------|---------------------|
| **Diccionarios** | Estructuras principales: `usuarios`, `viajes`, `ventas` (diccionarios de diccionarios con el ID como clave) |
| **Tuplas** | Coordenada de asiento `(fila, columna)`; ticket emitido inmutable |
| **Conjuntos** | Anti-duplicados de DNI en la venta (conjunto del viaje + de la sesión); destinos activos únicos |
| **Excepciones** | Carga de archivos (`FileNotFoundError`, `JSONDecodeError`); conversión de tipos en `pedir_precio` / `pedir_entero` |
| **Archivos** | Persistencia en JSON de las tres estructuras (`data/`) |
| **Pruebas unitarias** | `unittest` sobre lógica pura y reglas de dominio (`src/tests/test_sistema.py`) |
| **Listas / matriz** | Mapa de asientos: grilla 5x4 derivada de las ventas |
| **Recursividad** | `contar_libres`: cuenta los asientos libres de la grilla fila por fila |
| **lambda / map / filter / reduce** | `buscar_viajes` y `ventas_de_boletero` (filter + lambda); `map` en la venta múltiple; `calcular_recaudacion` (reduce) |
| **Expresiones regulares** | Validación de formato (DNI, email, teléfono, fecha, hora) en `validaciones.py` |

---

## Integrantes y Roles

| Integrante | Legajo | Rol |
|------------|--------|-----|
| Farfan, Mauricio | 1167832 | Líder del Proyecto |
| Velasquez, Lorena | 1146019 | Desarrolladora |
| Astudillo, Valentina | 1211931 | Analista |
| Chaina, Brian | 1213338 | Tester |
| Ayala, Alan | 1196870 | Diseñador de UI/UX |
