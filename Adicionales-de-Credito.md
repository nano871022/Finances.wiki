# Adicionales de Crédito

## Objetivo
Listar y gestionar los cobros adicionales asociados a un crédito real (seguros, comisiones, etc.).

## Ruta desde el inicio
Detalle de un crédito > menú del crédito > **Adicional**, o desde la tabla de amortización > **Adicional a Pagar**.

## Qué muestra
- **Tabla** con columnas **#**, **Nombre** y **Valor** de cada cobro adicional.
- **Pie:** cantidad de registros y **Valor Total** (suma de todos los valores).

## Acciones
- **+ Agregar:** abre el formulario de adicional.
- Menú de cada fila: **Editar** y **Eliminar** (con confirmación).

## Formulario de Adicional

| Campo | Descripción |
|-------|-------------|
| **Fecha Inicio** | Selector de fecha; inicial hoy. |
| **Nombre** | Texto; obligatorio. |
| **Valor** | Texto moneda; válido si > 0. |

## Acciones
- **Limpiar** y **Guardar** (crear) o **Actualizar** (edición).
- El adicional se suma a la cuota del crédito en el resumen y en el detalle.

## Submódulos y páginas relacionadas
- [Créditos](Créditos)
- [Valores Extra](Valores-Extra)
- [Crédito - Configuración](Crédito-‐-Configuración) — *pending file creation in next iteration*
