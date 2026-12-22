# Configuraciones adicionales de una tarjeta de Crédito

## Objetivo
Administrar configuraciones especiales que se pueden asociar a una compra: **rediferir** y **tasas especiales**.

## Ruta desde el inicio
Lista de tarjetas > menú de la tarjeta > **Configuraciones**; o desde la edición de la tarjeta > **Ir a Configuraciones**.

## Qué muestra
- **Lista de configuraciones:** cada una con su **nombre**, **valor** y **estado** (Activo/Inactivo).
- **+:** crear una nueva configuración.
- Menú de cada configuración: **Editar** y **Eliminar** (con confirmación).

## Formulario de configuración
| Campo | Descripción |
|-------|-------------|
| **Tarjeta de Crédito** | Tarjeta a la que pertenece (selector). |
| **Tipo** | **Rediferir** o **Tasas Especiales**. |
| **Nombre** | Nombre identificador (obligatorio). |
| **Valor** | Valor de la configuración (obligatorio). En tasa especial se usa como tasa especial de la compra. |
| **Activo** | Switch para habilitar/deshabilitar la configuración. |

## Acciones
- **Limpiar:** vacía el formulario.
- **Guardar** (crear) o **Actualizar** (edición): valida campos y persiste; muestra Toast de éxito o error.

## Tipos de configuración
- **Rediferir:** se asocia a una compra para volver a diferir su capital pendiente a nuevas cuotas.
- **Tasas Especiales:** se asocia a una compra para aplicar una tasa distinta de la tasa general de la tarjeta.

## Submódulos y páginas relacionadas
- [Tarjeta de Crédito](Tarjeta-de-Crédito)
- [Tasas](Tasas) — tasas por tipo y período.
- [Configuración](Configuración) — índice general.
