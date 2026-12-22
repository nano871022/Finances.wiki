# Periodos de Créditos

## Objetivo
Mostrar el valor agregado de créditos por periodo mensual, agrupado por año.

## Ruta desde el inicio
Menú lateral > **Creditos a Pagar** > botón **Periodos**.

## Qué muestra
- **Tarjetas por año:** año, **Cantidad** de créditos y **Valor Pagado**.
- **Al expandir un año:** filas mensuales con cantidad, nombre del mes (mayúsculas en español) y valor en COP.

## Acciones
- Solo expandir/colapsar la tarjeta anual. Sin FAB ni menú de acciones.

## Cálculos
`PeriodsViewModel.execute()` llama a `IPeriodCreditPort.getRecords()` → `PeriodCredit.getRecords()`:
- Toma todos los créditos de `ICreditFixRecapPort.getAll()`.
- Agrupa por año y mes del crédito.
- Calcula `difference` = meses desde el primer crédito hasta hoy.
- Genera un `PeriodCreditDTO` por mes a partir del mes del crédito.
- Cada registro suma `quoteValue` de los créditos del grupo + `additionalCost` (suma de adicionales).
- Agrupa por `YearMonth`, suma `count` y `value`, y ordena por fecha descendente.

## Submódulos y páginas relacionadas
- [Créditos](Créditos) — módulo principal
- [Detalle de Créditos](Detalle-de-Creditos)
