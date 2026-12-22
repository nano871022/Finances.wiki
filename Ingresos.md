# Ingresos

## Objetivo

Registrar los **ingresos recurrentes** de cada cuenta para que la app sepa cuánto dinero entra y pueda compararlo con los pagos y gastos del mes.

## Ruta desde el inicio

- **Configuración (barra superior) > Pagados > Lista Cuentas** y, dentro de la tarjeta de cada cuenta, el listado de ingresos.
- También mediante la pantalla de **Lista Ingresos** de una cuenta (desde la lista de cuentas).

## Qué muestra

- Cabecera con:
  - **Número de ingresos** y **Total**.
  - Resumen **Mensual** / **Semestral** y **Total anual** (calculados a partir de la frecuencia de cada ingreso).
- Ingresos agrupados por año y mes; cada tarjeta muestra día, nombre y valor en COP.
- Menú por ingreso con las opciones **Editar**, **Actualizar valor** y **Eliminar**.

## Acciones

- **+ (botón con símbolo de dinero):** abre el formulario para agregar un ingreso a la cuenta.
- **Editar:** abre el formulario con los datos del ingreso.
- **Actualizar valor:** abre un diálogo para cambiar solo el valor del ingreso.
- **Eliminar:** borra el ingreso y recarga el listado.

## Formulario de ingreso

| Campo | Descripción |
|-------|-------------|
| **Fecha** | Fecha del ingreso (por defecto, la actual). |
| **Tipo** | Frecuencia: Mensual, Quincenal, Trimestral, Cuatrimestral, Semestral o Anual. |
| **Nombre** | Nombre o descripción del ingreso (obligatorio). |
| **Valor** | Valor del ingreso. |

- **Acción:** **Guardar**.
- Al guardar, el ingreso queda vigente desde la fecha actual sin fecha de finalización (se repite según su frecuencia).

## Notas

- El tipo de ingreso se usa para calcular cuántas veces entra en el mes y en el año, tanto en esta pantalla como en [Costos del Mes](Costos-del-Mes).
- Un ingreso con frecuencia **Quincenal** se refleja dos veces en el desglose quincenal de Costos del Mes.
