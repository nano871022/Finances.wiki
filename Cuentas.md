# Cuentas

## Objetivo

Crear y administrar las **cuentas** (por ejemplo, cuenta de ahorros, efectivo) que se usan para registrar ingresos y pagos. La cuenta es la referencia a la que se asocian los pagos, los ingresos y las reglas de lectura de SMS o correo.

## Ruta desde el inicio

**Configuración (barra superior) > Pagados > Lista Cuentas**

- También se puede llegar a una cuenta desde el botón de cuenta de **Pagado** cuando la app solicita crear una cuenta.
- El ingreso a la lista de ingresos de una cuenta se hace desde la propia tarjeta de la cuenta o desde **Lista Cuentas**.

## Qué muestra

- Un carrusel con una tarjeta por cuenta registrada.
- En cada tarjeta:
  - **Nombre** de la cuenta.
  - Menú de opciones (editar / eliminar).
  - El listado de **Ingresos** de esa cuenta, incrustado en la misma pantalla.

## Acciones

- **+**: abre el formulario para crear una cuenta.
- Menú de la cuenta:
  - **Editar:** abre el formulario con los datos de la cuenta.
  - **Eliminar:** pide confirmación y borra la cuenta.
- En los ingresos incrustados: agregar, editar, actualizar valor y eliminar ingresos (ver [Ingresos](Ingresos)).

## Formulario de cuenta

| Campo | Descripción |
|-------|-------------|
| **Nombre** | Nombre de la cuenta (obligatorio). |
| **Activo** | Si la cuenta está habilitada para su uso en el módulo. |

- **Acción:** **Guardar** (crea o actualiza y vuelve atrás).

## Notas

- Las cuentas activas son las que aparecen en los selectores de pago, ingresos y configuración de SMS.
- Eliminar una cuenta es una acción destructiva; la confirmación que muestra la app es la genérica de borrado.
