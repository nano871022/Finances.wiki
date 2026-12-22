# Lista de Pagos

## Objetivo
Mostrar el listado de pagos registrados para una cuenta y un período (mes/año) seleccionados, con sus totales y acciones disponibles.

## Ruta desde el inicio
Menú lateral > **Pagado** > botón ver (ojo); o desde **Periodos** > Ver en un mes.

## Qué muestra
- **Encabezado:** período seleccionado y su valor total.
- **Pagos agrupados por mes:** cada mes muestra sus pagos con día, nombre del ítem y valor.
- Los **pagos recurrentes** se resaltan con borde rojo.
- Cada ítem tiene un valor total por período.

## Acciones
- **+:** agregar un pago nuevo.
- Menú por cada pago (disponible para los últimos meses):
  - **Editar:** abre formulario de pago.
  - **Eliminar:** confirma y borra.
  - **Copiar:** duplica el pago.
  - **Finalizar:** disponible en pagos recurrentes; deja de generarse en meses siguientes.
- Icono de ajustes de lectura automática:
  - **Días de lectura SMS** y **Días de lectura correo** (si hay configuraciones activas).
  - **Leer correo electrónico:** valida permiso Gmail, lee los últimos días y crea pagos coincidentes; si falta permiso, muestra diálogo.
  - **Guardar:** almacena los días de lectura configurados.

## Submódulos y páginas relacionadas
- [Pagado](Pagado)
- [Formulario de pago](Formulario-de-Pago)
- [Periodos](Periodos-de-Pagos)
- [Verificación de pagos](Verificacion-de-Pagos)
- [SMS de Pagos](SMS)
- [Correo de Pagos](Correo-Pagos)
