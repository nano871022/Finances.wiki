# Proyecciones

## Objetivo

Planear **pagos o compras futuras** calculando cuánto se necesita ahorrar por periodo (cuota de ahorro), cuánto se lleva ahorrado y cuánto falta para la fecha límite.

## Ruta desde el inicio

**Menú lateral > Proyecciones**

Desde la pantalla de Proyecciones:

- Botón **ver (ojo)** → listado completo de proyecciones (**Proyecciones**).
- Botón **+** → crear una proyección.
- En el listado, **+** o **Editar** → formulario de proyección.

## Pantalla de Proyecciones (resumen)

- **Qué muestra:**
  - **Total Proyecciones** y **Total Ahorrado**.
  - Tarjetas por proyección con la fecha límite, el dinero ahorrado y los meses restantes.
- **Acciones:** botón ver (listado) y botón **+** (crear).

## Listado de Proyecciones

- **Qué muestra:**
  - Totales de proyecciones y ahorro.
  - Proyecciones agrupadas por año y mes; cada tarjeta muestra día, nombre y valor.
  - Al tocar una tarjeta se expande y muestra: **Faltantes** (meses), **Cuota** y **Dinero Guardado**.
- **Acciones:**
  - Menú de cada proyección: **Editar** y **Eliminar** (con confirmación).
  - **+**: crear una nueva proyección.

## Formulario de Proyección

- **Campos:**

| Campo | Descripción |
|-------|-------------|
| **Nombre** | Nombre de la proyección (obligatorio). |
| **Fecha de Pago** | Fecha límite del ahorro; no puede ser anterior a hoy. |
| **Periodo Ahorro** | Frecuencia del ahorro (mensual, quincenal, trimestral, etc.). |
| **Valor a Ahorrar** | Monto total objetivo (mayor que cero). |
| **Valor Cuota** | Cuota calculada automáticamente a partir de la fecha, el periodo y el valor a ahorrar. |

- **Validaciones:** todos los campos deben ser válidos; la fecha, el periodo y el valor recalculan la cuota.
- **Acciones:** **Limpiar** y **Guardar** (crear o actualizar).

## Notas

- Los valores se muestran en pesos colombianos (COP).
- Las proyecciones también alimentan la tarjeta de **Proyecciones** en la pantalla inicial [Resumen](Resumen).
