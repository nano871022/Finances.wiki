# Widget «Resumen de Pagos»

## Objetivo
Mostrar en la pantalla de inicio de Android un resumen rápido de lo que falta pagar en el mes actual: total de pagos, créditos y tarjetas de crédito.

## Dónde aparece
Widget de pantalla de inicio agregado desde el launcher de Android. No es accesible desde la navegación interna de la app.

## Qué muestra
Título **A Pagar**; filas de:
- **Pagos** (total pagado).
- **Créditos** (total de cuotas pendientes).
- **Tarjeta de Crédito** (total de cuotas de tarjetas).
- **Total** = suma de los tres conceptos.

## Formato según tamaño del widget

| Tamaño | Formato de etiquetas | Formato de valores |
|--------|----------------------|--------------------|
| **NANO** | Etiquetas cortas `*_sshort` (p. ej. “Pags”, “TC”) | Valores en millones con sufijo “M”: `(value/1000)/1000` (división entera). |
| **MICRO / compacto** | Etiquetas `*_short` (“Pagado”, “Tarjeta Crédito”) | Valores en miles con sufijo “K”: `value/1000`. |
| **Grande** | Etiquetas completas y valores COP completos. | Valores enteros en pesos. |
| **Error** | `ErrorContent` con “Error cargando datos” sobre `errorContainer`. | — |

## Actualización
- El sistema lo actualiza periódicamente (cada 24 h, `updatePeriodMillis=86400000`).
- Solo es **informativo**; no tiene acciones del usuario dentro del widget.
- Los valores se toman de los módulos [Pagos](Pagos), [Créditos](Créditos) y [Tarjeta de Crédito](Tarjeta-de-Crédito).

## Submódulos y páginas relacionadas
- [Resumen](Resumen) — pantalla principal donde también está el FAB IA/+.
- [Costos del Mes](Costos-del-Mes) — versión consolidada con quincenas.
- [Configuración](Configuración) — para ajustes generales de la app.
