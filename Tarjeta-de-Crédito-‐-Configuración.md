# Tarjeta de Crédito — Configuración

## Objetivo

Crear y administrar las **tarjetas de crédito** y sus **configuraciones adicionales** (tasa especial y rediferir) que luego se asocian a las compras.

## Ruta desde el inicio

- **Lista de tarjetas:** Configuración (barra superior) > **Tarjetas de Crédito** > **Tarjetas de Crédito**.
- **Crear tarjeta:** Lista de tarjetas > **+**.
- **Editar tarjeta:** Lista de tarjetas > menú de la tarjeta > **Editar**.
- **Configuraciones de una tarjeta:** Lista de tarjetas > menú de la tarjeta > **Configuraciones** (o desde la edición de la tarjeta > **Ir a Configuraciones**).

## Lista de tarjetas de crédito

- **Qué muestra:**
  - Cada tarjeta con su **día de corte**, estado y **valor de alerta**.
  - Enlace a la ayuda de la wiki.
- **Acciones:**
  - **+ Agregar Tarjeta de Crédito:** abre el formulario de creación.
  - Menú de cada tarjeta:
    - **Editar**
    - **Configuraciones:** abre las configuraciones adicionales de la tarjeta.
    - **Eliminar:** pide confirmación.

## Formulario de tarjeta de crédito

| Campo | Descripción |
|-------|-------------|
| **Nombre** | Nombre de la tarjeta (obligatorio). |
| **Cuotas Máximas** | Número máximo de cuotas permitido (entero mayor que cero). |
| **Día de Corte** | Día del mes en que corta la facturación (1 a 31). |
| **Valor alerta de cuota** | Tope mensual deseado; la app lo usa para avisar cuando la cuota lo supera (mayor que cero). |
| **Estado** | Activa / inactiva. |
| **No Pagar Interés 1era Cuota** | Si está activo, las compras a 1 cuota no pagan interés en la primera cuota. |
| **Pagar Interés en 2da Cuota** | Si está activo, las compras a varias cuotas no pagan interés en la primera cuota y lo cobran en la segunda. |

- **Acciones:**
  - **Limpiar:** vacía el formulario.
  - **Crear** (tarjeta nueva) o **Actualizar** (edición).
  - **Ir a Configuraciones:** disponible al editar; abre las configuraciones adicionales de la tarjeta.

## Configuraciones adicionales de una tarjeta

- **Ruta:** Lista de tarjetas > menú de la tarjeta > **Configuraciones**.
- **Objetivo:** definir configuraciones especiales que se pueden asociar a una compra.
- **Lista de configuraciones:**
  - Muestra **nombre**, **valor** y **estado** de cada configuración.
  - **+:** crear una configuración.
  - Menú de cada una: **Editar** y **Eliminar** (con confirmación).
- **Formulario de configuración:**

| Campo | Descripción |
|-------|-------------|
| **Tarjeta de Crédito** | Tarjeta a la que pertenece la configuración. |
| **Tipo** | **Rediferir** o **Tasas Especiales**. |
| **Nombre** | Nombre de la configuración (obligatorio). |
| **Valor** | Valor de la configuración (obligatorio). En una tasa especial se usa como tasa especial de la compra. |
| **Activo** | Si la configuración está habilitada. |

- **Acciones:** **Limpiar** y **Guardar** (crear) o **Actualizar** (edición).

### Tipos de configuración

- **Rediferir:** se asocia a una compra para volver a diferir su capital pendiente a nuevas cuotas.
- **Tasas Especiales:** se asocia a una compra para aplicar una tasa distinta de la tasa general de la tarjeta.

## Notas

- El **día de corte** define el período de facturación de la tarjeta y a qué período se asignan las compras.
- La tarjeta debe existir antes de configurar tasas, SMS, correo o compras.
- Las configuraciones adicionales son opcionales: solo se aplican a las compras que las seleccionen.
- Ver también [Tasas](Tasas) y [Tarjeta de Crédito](Tarjeta-de-Crédito).
