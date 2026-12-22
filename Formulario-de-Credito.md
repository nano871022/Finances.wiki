# Formulario de Crédito (crear / editar)

## Objetivo
Crear un crédito real de cuota fija o editar uno existente.

## Ruta desde el inicio
Desde **Créditos a Pagar** > botón **Agregar Crédito**, o desde el detalle de un crédito > menú > **Editar**.

## Campos exactos

| Campo | Descripción |
|-------|-------------|
| **Fecha del Crédito** | Selector de fecha; inicial hoy; validación `isNotBlank && isDateValid`. |
| **Tipo de Pago** | Selector con `KindPaymentsEnums`: Mensual, Bi-Mensual, Trimestral, Cuatrimestral, Semestral, Anual; por defecto `MONTHLY`. |
| **Nombre** | Texto; validación `notBlank`. |
| **Valor** | Texto con formato moneda; validación `notBlank && isNumber && > 0`. |
| **Tasa** | Texto decimal; validación `notBlank && isNumber && > 0`. |
| **Tipo de Tasa** | Selector con `KindOfTaxEnum`: Efectivo Anual (EA), Efectivo Mensual (EM), Nominal Anual (NA), Nominal Mensual (NM); por defecto `ANUAL_EFFECTIVE`. |
| **Meses** | Texto numérico; validación `notBlank && isNumber && > 0`. |
| **Valor de la Cuota** | Texto moneda; se puede editar manualmente y actualiza `quoteValue`. |

## Acciones / Guardado
- **Limpiar:** limpia nombre, valor, tasa, meses, cuota y fecha (la fecha vuelve a hoy).
- **Guardar:** `onSubmitFormClicked()` llama a `validate()` y luego `executeSave()`, que llama a `creditSvc.save(_creditDto.value)` y hace `popBackStack()`.
- `validate()` y el guardado son asíncronos en corrutinas separadas.

## Cálculo de cuota
`calculateQuote` llama a `ICreditFormPort.calculateQuoteCredit(value, tax, kindOfTax, periods)` → `CreditImpl.calculateQuoteCredit`; el resultado se escribe en el campo **Cuota**.

## Edición
El `id` se obtiene de `CreditFixParams.download(savedStateHandle)` leyendo el query `credit_code`; si `id > 0`, `execute()` carga el crédito y llena todos los campos.
