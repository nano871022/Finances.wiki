# Acciones sobre compras de Tarjeta de Crédito

## Objetivo
Describir el menú de opciones por cada compra y los diálogos asociados: editar, diferir, cambiar cuotas, actualizar valor, finalizar, copiar, restaurar y eliminar.

## Ruta desde el inicio
Menú por cada compra en **Compras del período** (lista de compras del mes) o desde **Compra Realizada**; cada fila de compra muestra un menú de tres puntos (⋮).

## Qué muestra
Al pulsar el menú ⋮ sobre una compra, aparecen las siguientes opciones (disponibilidad depende del tipo y estado de la compra):

### Acciones always available
- **Editar:** abre el formulario correspondiente (compra normal, avance o compra de cartera) con los datos de la compra cargados.
- **Eliminar:** diálogo de confirmación “¿Desea eliminar este registro?”; confirma y borra la compra.
- **Restaurar:** disponible solo cuando la compra fue eliminada o finalizada; recupera el registro en la lista.

### Acciones por tipo de compra
- **Diferir cuotas (Diferir el Capital Restante):** diálogo que recalcula el capital pendiente para un nuevo número de cuotas; el usuario ingresa el nuevo número y la app recalcula capital/interés/total con `rediferirValue = min(pendingToPay, valueItem)`.
- **Cambiar cuotas:** diálogo que modifica el número de cuotas cuando aplica; `changeQuotas`.
- **Actualizar valor:** en compras recurrentes, cambia el valor de la compra; diálogo con campo de nuevo valor.

### Acciones por estado
- **Finalizar:** termina una compra recurrente o un pago normal; diálogo de confirmación.
  - Si es recurrente: deja de generarse en los meses siguientes.
  - Si es normal: confirma y finaliza el pago.
- **Copiar:** duplica la compra manteniendo los datos originales.

### Visibilidad condicional (reglas verificadas)
- `CHANGE_QUOTAS` se oculta cuando `(months > 1 && !recurrent && kind == CREDIT_CARD) || kind != CREDIT_CARD`.
- `RESTORE` solo aparece cuando la compra es restaurable.
- `AMORTIZATION`, `DIFFER_INSTALLMENT`, `ENDING`, `EDIT`, `UPDATE_VALUE` tienen condiciones propias por estado de pago/finalización.

## Submódulos y páginas relacionadas
- [Compras del período](Compras-del-Periodo)
- [Formulario de compra normal](Formulario-de-Compra)
- [Formulario de avance](Formulario-de-Avance)
- [Formulario de compra de cartera](Formulario-de-Compra-de-Cartera)
- [Compras recurrentes](Compras-Recurrentes)
- [Todos los registros](Todos-los-Registros)
- [Tasas](Tasas)
