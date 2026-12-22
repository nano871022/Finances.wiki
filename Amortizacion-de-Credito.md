# Amortización de Crédito

## Objetivo
Mostrar la tabla de amortización de un crédito real, mes a mes, con desglose de capital, interés y cuota.

## Ruta desde el inicio
Detalle de un crédito > menú del crédito > **Amortización**.

## Qué muestra
- **Encabezado:** Fecha del Crédito, Periodos y Tasa (con su tipo).
- **Sección expandible:** “Interés a Pagar” (muestra `credit.quoteValue`) y “Adicional Mensual” (suma de adicionales).
- **Tabla mes a mes** con columnas:
  - **Valor** (saldo pendiente = `amortizatedValue`).
  - **Capital** (`capitalValue`).
  - **Interés** (`interestValue`).
  - **Cuota** (`quoteValue`; oculta en modo `COMPACT`).
- **Separadores anuales** cada 12 filas: año calculado + suma de capital e intereses.
- **Pie:** `Total`, suma de capital, suma de interés y suma de cuota (si no es `COMPACT`).
- **Resaltado:** Se resalta la fila cuyo índice coincide con `quotesPaid` (cuotas pagadas).

## Acciones
- **Valor extra:** abre pantalla de valores extra del crédito.
- **Adicional a Pagar:** abre lista de adicionales del crédito.

## Cálculo / Carga
- Se carga el crédito (`getCredit`), adicionales (`getAdditional`), gracia (`get`) y tabla `getAmortization(creditCode, FIXED_QUOTE, false)`.
- `additional` = suma de todos los adicionales del crédito.
- `quotesPaid` = cuotas pagadas calculadas desde la fecha del crédito.
- La tabla se genera con `AmortizationTableImpl.getFixedQuote`: cuota fija, interés sobre saldo pendiente, capital = cuota - interés.
