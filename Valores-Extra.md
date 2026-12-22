# Valores Extra

## Objetivo
Registrar y consultar pagos extra aplicados a cuotas específicas de un crédito real.

## Ruta desde el inicio
Tabla de amortización del crédito > **Valor extra**.

## Qué muestra
- **Tabla** con el **número de cuota** y el **valor** de cada pago extra aplicado.
- **Pie:** **Total** de valores extra.

## Acciones
- **+:** abre el diálogo para agregar un valor extra.
- En el diálogo: indicar **número de cuota** y **valor**; **Guardar** o **Cancelar**.
- El valor extra se suma al **Capital** de la cuota indicada en la tabla de amortización.

## Diálogo de Agregado
- **Título:** `add_extra_value` ("Add Extra Value").
- **Campos:** `number_of_quotes` (número de cuota) y `value` (moneda/decimal).
- **Guardar:** parsea `toIntOrNull() ?: 0` y `toDoubleOrNull() ?: 0.0`; marca error si son 0.
- **Cancelar:** cierra el diálogo.
