# Formulario de pago (crear / editar)

## Objetivo
Registrar un nuevo pago manual o editar uno existente.

## Ruta desde el inicio
Lista de Pagos o Pagado > **+**; también desde **Resumen** > **+** > pago en efectivo.

## Campos
- **Cuenta** (obligatoria): selector de cuenta activa.
- **Fecha de pago** (por defecto hoy).
- **Nombre del ítem** (obligatorio): texto descriptivo.
- **Valor** (mayor que cero): campo numérico con formato moneda.
- **Recurrente** (casilla): marca si el pago se repetirá cada mes.

## Acciones
- **Limpiar:** vacía el formulario.
- **Guardar:** valida los campos y guarda el pago nuevo o los cambios; vuelve a la pantalla anterior.
- Al guardar un pago nuevo o una edición, el registro queda asociado a la cuenta seleccionada.

## Notas
- Los pagos creados automáticamente por SMS o correo llevan el prefijo **(SMS)** o **(EMAIL)** en el nombre.
- Solo está disponible edición para pagos de los últimos meses.
