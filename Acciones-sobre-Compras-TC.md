# Acciones sobre compras de Tarjeta de Crédito

## Objetivo
Describir el menú de opciones por cada compra y los diálogos asociados: editar, diferir, cambiar cuotas, actualizar valor, finalizar, copiar, restaurar y eliminar, con sus textos y condiciones exactas.

## Ruta desde el inicio
Menú por cada compra en **Compras del período** (lista de compras del mes) o desde **Compra Realizada**; cada fila de compra muestra un menú de tres puntos (⋮).

## Qué muestra
Al pulsar el menú ⋮ sobre una compra, aparecen las siguientes opciones (disponibilidad depende del tipo y estado de la compra):

### Acciones always available
- **Editar:** abre el formulario correspondiente (compra normal, avance o compra de cartera) con los datos de la compra cargada.
- **Eliminar:** diálogo de confirmación “¿Desea eliminar este registro?”; confirma y borra la compra.
- **Restaurar:** disponible solo cuando la compra fue eliminada o finalizada; recupera el registro en la lista.

### Acciones por tipo de compra
- **Diferir cuotas (Diferir el Capital Restante):** diálogo que recalcula el capital pendiente para un nuevo número de cuotas; el usuario ingresa el nuevo número y la app recalcula capital/interés/total con `rediferirValue = min(pendingToPay, valueItem)`.
- **Cambiar cuotas:** diálogo que modifica el número de cuotas cuando aplica; `changeQuotas`.
- **Actualizar valor:** en compras recurrentes, cambia el valor de la compra; diálogo con campo de nuevo valor.

### Acciones por estado
- **Finalizar:** termina una compra recurrente o un pago normal; diálogo de confirmación.
  - **Si es recurrente:** `AlertDialogOkCancel` con texto `R.string.do_you_want_to_ending_recurrent_payment` = "¿Desea finalizar este registro?"; botón `R.string.ending` = "Finalizar".
  - **Si no es recurrente:** `AlertDialogInputValue` con texto `R.string.do_you_want_to_ending_payment` = "¿Desea finalizar el registro?"; campo de texto para ingresar motivo/valor; botón `R.string.ending` = "Finalizar".
- **Copiar:** duplica la compra manteniendo los datos originales; éxito: Snackbar `R.string.ending_recurrent_copy_payment_successfull`; error: Snackbar `R.string.dont_copy_payment_successfull`.

### Visibilidad condicional (reglas verificadas del `BoughtViewModel`)

| Opción | Enum | Etiqueta visible (ES) | Condición de aparición |
|--------|------|----------------------|------------------------|
| **Editar** | `EDIT` | "Editar" | Se oculta si `createDate` no está en rango de fechas actual |
| **Amortización** | `AMORTIZATION` | "Amortización" | Se oculta si `month <= 1` |
| **Eliminar** | `DELETE` | "Eliminar" | Siempre disponible (salvo condiciones específicas) |
| **Finalizar** | `ENDING` | "Finalizar" | - Si es recurrente y `monthPaid < 1`: visible<br>- Si no es recurrente y `monthPaid < 1`: visible<br>- Se oculta si `recurrent && monthPaid > 0` o `recurrent && createDate en rango` |
| **Actualizar Valor** | `UPDATE_VALUE` | "Actualizar Valor" | Se oculta si `(!recurrent && monthPaid > 0) || (recurrent && createDate en rango)` |
| **Diferir Cuotas** | `DIFFER_INSTALLMENT` | "Diferir el Capital Restante" | - Se oculta si `month <= 1`<br>- Se oculta si `recurrent`<br>- Se oculta si `months > 1 && !recurrent && kind == CREDIT_CARD` |
| **Restaurar** | `RESTORE` | "Restaurar" | Se oculta si `nameItem` no tiene patrón `([0-9]+\\. [0-9]+\\.[0-9]+)` |
| **Cambiar cuotas** | `CHANGE_QUOTAS` | "Cambiar cuotas" | Se oculta si `kind != CREDIT_CARD` o `months <= 1 && !recurrent` |

---

## Diálogos detallados

### 1. Diferir cuotas (DIFFER_INSTALLMENT)
- **Archivo:** `Dialogs.kt:111-123`
- **Título:** `R.string.pending_to_pay` (valor pendiente)
- **Campos:**
  - `R.string.periodos` - número de cuotas inicial
  - `R.string.capital_quotes` - capital por cuota (calculado)
  - `R.string.interest_value` - interés (calculado)
  - `R.string.total_quote` - total por cuota (capital + interés)
- **Botones:**
  - Cancelar: `R.string.cancel` = "Cancelar"
  - Aplicar: `R.string.ccio_differ_quotes` = "Diferir Cuotas"
- **Comportamiento:** Permite cambiar el número de cuotas y recalcula capital/interest por cuota.

### 2. Cambiar cuotas (CHANGE_QUOTAS)
- **Archivo:** `Dialogs.kt:135-149`
- **Título:** `R.string.quotas_title`
- **Campo:** entrada para nuevo número de cuotas
- `R.string.values_first_quote` - valor de la primera cuota (calculado)
- **Botones:**
  - Cancelar: `R.string.cancel` = "Cancelar"
  - Guardar: `R.string.save` = "Guardar"
- **Comportamiento:** Cambia el número total de cuotas, recalcula el valor por cuota.

### 3. Actualizar valor recurrente (UPDATE_VALUE)
- **Archivo:** `Dialogs.kt:96-109`
- **Título:** Posible typo: `R.string.update_value_recurrent_paymner` = "Actualizar Valor Recurrent Paymentner"
- **Campo:** campo de texto para nuevo valor
- **Botones:**
  - Cancelar: `R.string.cancel` = "Cancelar"
  - Actualizar: Posible typo `R.string.update_value_paymnet` = "Actualizar"

### 4. Finalizar (ENDING)
- **Si es recurrente** (Dialogs.kt:71-80):
  - `AlertDialogOkCancel` con `R.string.do_you_want_to_ending_recurrent_payment` = "¿Desea finalizar este registro?"
  - Botón: `R.string.ending` = "Finalizar"
- **Si no es recurrente** (Dialogs.kt:82-94):
  - `AlertDialogInputValue` con `R.string.do_you_want_to_ending_payment` = "¿Desea finalizar el registro?"
  - Campo de texto para ingresar motivo/valor
  - Botón: `R.string.ending` = "Finalizar"

### 5. Restaurar (RESTORE)
- **Archivo:** `Dialogs.kt:124-134`
- **Diálogo:** `AlertDialogOkCancel`
- **Texto:** `R.string.do_you_want_to_restore_this_record` = "¿Desea restaurar este registro?"
- **Botón:** `R.string.restore` = "Restaurar"

### 6. Eliminar (DELETE)
- **Archivo:** `Dialogs.kt:59-68`
- **Diálogo:** `AlertDialogOkCancel`
- **Texto:** `R.string.do_you_want_to_delete_this_record` = "¿Desea eliminar el registro?" (ES) / "Do you want to delete this record?" (EN)
- **Botón:** `R.string.delete` = "Eliminar"

### 7. Copiar (CLONE)
- **Comportamiento:** En `BoughtViewModel.clone()` (línea 161-185)
- **Éxito:** Snackbar con `R.string.ending_recurrent_copy_payment_successfull`
- **Error:** Snackbar con `R.string.dont_copy_payment_successfull`

### 8. Editar (EDIT)
- **Comportamiento:** `goToEditBought()` en BoughtViewModel (línea 187-211)
- **Navegación:** Según `bought.kind` (CREDIT_CASH, CASH_ADVANCE, WALLET_BUY) navega a diferentes listas de cotizaciones.

---

## Submódulos y páginas relacionadas
- [Compras del período](Compras-del-Periodo)
- [Formulario de compra normal](Formulario-de-Compra)
- [Formulario de avance](Formulario-de-Avance)
- [Formulario de compra de cartera](Formulario-de-Compra-de-Cartera)
- [Compras recurrentes](Compras-Recurrentes)
- [Todos los registros](Todos-los-Registros)
- [Tasas](Tasas)
