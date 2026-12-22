# Detalle de Créditos

## Objetivo
Mostrar el listado detallado de créditos reales con información de cuotas pagadas, saldos y estado general.

## Ruta desde el inicio
Menú lateral > **Créditos a Pagar**.

## Qué muestra
- **Resumen superior:** Deuda Total, cantidad **#** de créditos y **Cuota Total**.
- **Créditos agrupados por año** y dentro por **mes** de la fecha del crédito (en español).
- **Cada tarjeta de crédito muestra:** día del mes, nombre y **meses pagados / total de meses**.
- **Al expandir un crédito:** **Valor** del crédito, **Intereses** (tasa y tipo), **Cuota** (resaltada si está en gracia).
- **Estados:** "Cargando Datos" y "No hay data que mostrar".

## Acciones
- **+ Agregar Crédito:** crear un crédito nuevo.
- Menú de cada crédito (**MoreOptionsDialog** con enum `MoreOptionsItemCreditsEnum`):
  - **Sin gracia:** `EDIT`, `ADDITIONAL`, `AMOTIZATION`, `PERIOD_GRACE`, `DELETE`.
  - **En gracia:** `EDIT`, `ADDITIONAL`, `AMOTIZATION`, `DELETE_PERIOD_GRACE` (se ocultan `PERIOD_GRACE` y `DELETE`).
  - `EDIT` → abre formulario de edición.
  - `ADDITIONAL` → lista de cobros adicionales del crédito.
  - `AMOTIZATION` → tabla de amortización.
  - `PERIOD_GRACE` → popup para registrar periodo de gracia.
  - `DELETE` → confirma y borra el crédito.
  - `DELETE_PERIOD_GRACE` → confirma y elimina el periodo de gracia.

## Submódulos y páginas relacionadas
- [Créditos](Créditos) — índice del módulo
- [Formulario de Crédito](Formulario-de-Credito)
- [Amortización de Crédito](Amortizacion-de-Credito)
- [Adicionales de Crédito](Adicionales-de-Credito)
- [Valores Extra](Valores-Extra)
- [Periodo de Gracia](Periodo-de-Gracia)
- [Periodos de Créditos](Periodos-de-Creditos)
