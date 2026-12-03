# Deuda técnica y observaciones — Examen Final

Auditoría pedida por el enunciado del Final (punto 2.7: "auditar y corregir todas las observaciones recibidas en el Parcial 1 y Parcial 2"). Cada integrante audita sus módulos y agrega aquí su sección. Lo que se corrige en el momento queda marcado ✅; lo que requiere más trabajo indica la tarea del Kanban que lo resuelve.

## Observaciones del docente (P1 y P2)

| # | Observación | Cómo se resuelve | Tareas |
|---|---|---|---|
| O-1 | La hoja no era visualmente atractiva | Guía de estilo única y tablero principal con todos los paneles | AD-02, DG-05 |
| O-2 | Mala experiencia de usuario: había que ir a muchos lugares y las pruebas no recorrían el ciclo completo | Centro de Control único, botones de demo y pruebas de punta a punta | AD-03, DG-03, DG-04, DN-04 |
| O-3 | La documentación debe ser más completa y clara | README con índice, inicio rápido, traza bit a bit, capturas y glosario | AD-06, DN-06, DG-07 |

---

## CPU, buses y unidad de control (Adrian · AD-01)

Módulos revisados: `Registros`, `ISA`, `UnidadControl`, `MicroOperaciones`, `Bus`, `MicroPalabra`, `VistaBuses`, y además `Controles`, `Simulacion` y `Panel.html`, porque definen cómo se usa el CPU.

### Corregido en AD-01 ✅

| # | Problema | Corrección | Prueba |
|---|---|---|---|
| C-1 | **Faltaba la instrucción `NOP`**, que el enunciado del Final exige en la ISA (punto 2.6). | `NOP` = `01h`, 1 byte, modo implícito. Recorre las 4 fases con la micro-palabra vacía (todos los buffers en High-Z). La ISA pasa de 100 a 101 variantes. | `PruebasISA`: NOP existe; la ISA cubre los 13 mnemónicos del enunciado. `PruebasUnidadControl`: NOP no cambia registros ni usa el bus. |
| C-2 | `UnidadControl.ejecutarInstruccion()` cortaba **en silencio** después de 50 micro-operaciones y dejaba la instrucción a medias. | Constante `MAX_PASOS_INSTRUCCION`. Si se supera, se lanza un error claro. | Suite completa (276/276). |
| C-3 | Durante un **Page Fault** el evento no traía micro-palabra: la hoja Buses se vaciaba y el Log quedaba sin micro-palabra en ese paso. | El paso de Page Fault emite una micro-palabra vacía y el estado de buses correspondiente (todos los buffers en High-Z), con el texto "Page Fault: la UC espera a la MMU". | Suites de Page Fault y de visualización de Page Fault. |
| C-4 | El manejo del Page Fault estaba escrito en línea dentro de `avanzar_` (unas 60 líneas con formato distinto al resto). | Se extrajo a `UnidadControl.atenderFalloPagina_(estado, op, vpn)`, documentada y con el mismo estilo que el resto del módulo. Mismo comportamiento (D-7). | Suites de Page Fault. |

### Pendiente (resuelto en otras tareas)

| # | Problema | Tarea |
|---|---|---|
| P-1 | Un **opcode inválido** detiene el CPU, pero el aviso solo aparece en la celda de mensajes o en el panel: no se resalta la dirección ni el valor en la RAM. | AD-04 |
| P-2 | Hay **dos sistemas de control duplicados**: casillas en la hoja CPU (bucle en el servidor, retardo de 0 a 3000 ms) y el panel lateral (bucle en el cliente, retardo de 0 a 2000 ms). Confunde al usuario (O-2). | AD-03: un solo Centro de Control |
| P-3 | El panel lateral **no tiene selector del catálogo**. Pausa es el mismo botón que Ejecutar. Los botones de demo son los del Parcial 1 (el texto "res (82h) = 0Fh" está desactualizado). Siguen los botones del compilador de alto nivel, que el Final no pide. | AD-03, DG-04 |
| P-4 | La información está repartida en 7 hojas (CPU, Buses, Log, Cache_IO, TablaMarcos, Swap, Programas): para seguir una instrucción hay que cambiar de hoja (O-2). | AD-02: tablero principal |
| P-5 | Cada módulo define sus propios colores (`COLORES`, `COLORES_BUSES`, …) (O-1). | AD-02: `ESTILO` en `Configuracion.gs` |
| P-6 | `Simulacion.cargar_` tiene la indentación rota (archivo compartido). | AD-03, porque toca `Simulacion.gs` |
| P-7 | El README dice "100 instrucciones" y la tabla de la ISA no tiene `NOP`. | AD-06 |

**Decisión para el equipo:** ¿se oculta de la interfaz el compilador de alto nivel (P-3)? El código se queda en el repo, pero ya no se pide y suma botones.

---

## Memoria virtual (Dani · DN-01)

_Pendiente: agregar los hallazgos de `MMU`, `TablaMarcos`, `Swap`, `ManejadorFallos`, `VistaRam` y `Ensamblador`._

## Caché, E/S y catálogo (Diego · DG-01)

_Pendiente: agregar los hallazgos de `Cache`, `VistaCache`, `Perifericos`, `ProgramasCatalogo` y `Editor`._
