# Tabla de amortización — comparación de contextos

## Objetivo
Mostrar en un mismo documento cómo se presenta la tabla de amortización en los cuatro contextos de la aplicación, para que el usuario sepa qué columnas, totales y comportamiento esperar según la pantalla.

## Los cuatro contextos

| Contexto | Origen | Título | Columnas | Separadores anuales | Pie / totales | Nota |
|----------|--------|--------|----------|---------------------|---------------|------|
| **Crédito real** | Menú lateral > **Creditos a Pagar** > **Amortización** | `CreditAmortizationScreen` | **Valor** (saldo pendiente), **Capital**, **Interés**, **Cuota** | Cada 12 filas: “Año N” con suma de capital e interés | **Total**, suma de capital, suma de intereses, suma de cuota (si ancho no compacto) | Fila resaltada = cuotas pagadas (`quotesPaid`). |
| **Compra de tarjeta** | Compras del período > menú > **Amortización** | `AmortizationTableFragment` (CreditCardModule) | **Valor**, **Capital**, **Interés**, **Cuota** | Cada 12 cuotas: “Año N” con totales | **Total** y sumas generales | Parámetro `code` (deep link `simulator/variable/amortization?code={code}`). |
| **Simulación cuota fija** | Simulador fijo > FAB Tabla | `AmortizationTableFragment` (module `credit`) | **Valor**, **Capital**, **Interés**, **Cuota** | Cada 12 filas: “Año N” con sumas | **Total** y sumas generales | Deep link `simulator/fix/amortization?code={code}`. Guarda simulación temporal (`code=0`). |
| **Simulación cuota variable** | Simulador variable > FAB Tabla | `AmortizationTableFragment` (CreditCardModule) | **Valor**, **Capital**, **Interés**, **Cuota** (en ancho amplio; en compacto oculta **Capital**) | Cada 12 cuotas: “Año N” con totales | **Total** y sumas generales (compacto omite Capital) | Deep link `simulator/variable/amortization?code={code}`. |

## Detalles por contexto

### Crédito real
- El `DataTable` resalta la fila cuyo índice coincide con `quotesPaid` (no un rango completo).
- Separadores anuales cada 12 meses, calculados como `yearMonth.plusMonths(pos).year`.
- Pie muestra `Total`, total capital e intereses y cuota (según ancho).

### Compra de tarjeta (variable)
- En ancho compacto (`WindowWidthSize.MEDIUM`) se oculta la columna **Capital** (id 2) y la columna **Cuota** (id 4).
- El título de la pantalla es `amortization_quote_variable`.
- Igual que el crédito real: separadores anuales y totales.

### Simulación cuota fija
- La tabla se genera a partir de una simulación guardada (`FIXED_QUOTE_SIMULATOR`).
- No aplica adicionales ni valores extra del crédito real.
- En error muestra `Toast` con el mensaje de la excepción.

### Simulación cuota variable
- Igual que compra de tarjeta en formato y comportamiento de compacto.
- El título es `amortization_quote_variable`.

## Acciones comunes a todos
- Solo lectura/desplazamiento; no tiene FAB ni menú propio.
- El ancho de pantalla determina si se muestra o no la columna Cuota/Capital en modo compacto.

## Submódulos y páginas relacionadas
- [Créditos](Créditos) — contexto crédito real.
- [Tarjeta de Crédito](Tarjeta-de-Crédito) — contexto compras variable.
- [Simuladores](Simuladores) — contexto de ambos simuladores.
