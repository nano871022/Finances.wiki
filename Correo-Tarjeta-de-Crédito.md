# Correo Tarjeta de Crédito

## Objetivo

Configurar reglas que leen **correos electrónicos de Gmail** para crear automáticamente **compras, avances o compras de cartera** en una tarjeta de crédito. Cada regla define un **remitente**, un **patrón de asunto** y un **patrón de mensaje** que extraen nombre, valor y fecha.

## Ruta desde el inicio

- **Lista de reglas:** Configuración (barra superior) > **Tarjetas de Crédito** > **Correo Electrónico TC**.
- **Crear regla:** Lista de correos > **+**.
- **Editar regla:** menú de la regla > **Editar**.

## Requisitos y permisos

1. **Tarjeta de crédito creada** y **tasas configuradas** para el tipo de compra. Ver [Tarjeta de Crédito — Configuración](Tarjeta-de-Crédito-‐-Configuración) y [Tasas](Tasas).
2. **Cuenta Google iniciada** y autorización de lectura de Gmail desde **Configuración > Configuración > Cuenta Google** (ver [Backup y Restauración](Backup-Y-Restauración)).
3. **Consentimiento de Gmail:** si la app aún no tiene permiso, la pantalla muestra un aviso y el botón **Ir a Inicio de Sesión**. Al validar o leer correos, si Gmail pide autorización se abre el diálogo **Autorización de Gmail**; al aceptar se muestra la pantalla de consentimiento y, al volver, se reintenta la operación.
4. **Regla activa** y conexión a Internet.

## Cómo funciona la lectura

- La app consulta Gmail por remitente en los últimos **días de lectura** configurados.
- Filtra por el **asunto** y aplica el **patrón del mensaje** (cuerpo) para extraer nombre, valor y fecha.
- Si hay coincidencia, crea la compra en la tarjeta configurada con el **tipo de compra** definido en la regla.
- **Deduplicación:** no se duplica una compra con el mismo nombre, fecha y valor.
- Las compras creadas por correo aparecen con el prefijo **(EMAIL)** en el nombre.
- La lectura se lanza con el botón **Leer correo electrónico** del popup de configuración de compras en la lista de compras.

## Lista de Correo Tarjeta de Crédito

- **Ruta:** Configuración (barra superior) > **Tarjetas de Crédito** > **Correo Electrónico TC**.
- **Qué muestra:**
  - Si no hay permiso de Gmail: aviso y botón **Ir a Inicio de Sesión**.
  - Si hay permiso: las reglas con su tarjeta, remitente y patrón de asunto.
  - Las reglas inactivas se resaltan.
- **Acciones:**
  - **+:** crear una regla.
  - Menú de cada regla:
    - **Editar**
    - **Duplicar**
    - **Activar** / **Desactivar**
    - **Eliminar** (con confirmación)

## Formulario de correo Tarjeta de Crédito

| Campo | Descripción |
|-------|-------------|
| **Tarjeta de Crédito** | Tarjeta a la que se cargarán las compras. |
| **Tipo de Tasa / Tipo de compra** | Compra con tarjeta, Avance o Compra de Cartera. |
| **Remitente** | Dirección o remitente del correo. |
| **Patrón Asunto** | Expresión regular o texto que debe cumplir el asunto. |
| **Patrón Mensaje** | Expresión regular sobre el cuerpo del correo con grupos para nombre, valor y fecha. |
| **Días de lectura correo** | Días hacia atrás que se consultarán. |

### Validar los patrones

El botón **Validar** prueba los patrones contra correos reales del remitente:

- Muestra **Resultados de Validación** con filtro **Todos / Coincidencias**, nombre/valor/fecha extraídos o el aviso de no extracción, y contadores de **Correos encontrados** y **Coincidencias**.
- Si Gmail requiere autorización, se dispara el flujo de consentimiento.

### Generar los patrones con IA

Si la conexión LLM está configurada (ver [LLM Conexión](LLM-Conexión)):

1. Pulsar **Generar con IA**.
2. Seleccionar el **modelo de IA** y una o varias muestras de correos recientes del remitente.
3. Pulsar **Generar**.
4. Los patrones de asunto y mensaje se cargan en el formulario; se recomienda validarlos antes de guardar.

## Guardar

- **Limpiar:** vacía el formulario.
- **Guardar:** crea o actualiza la regla. Los campos son obligatorios.

## Notas

- El patrón del **cuerpo** es el que extrae nombre, valor y fecha; el del asunto filtra los correos.
- Para pagos con débito/efectivo leídos por correo, ver [Correo de Pagos](Correo-Pagos).
- Para la lectura por SMS, ver [SMS Tarjeta de Crédito](Sms-‐-Tarjeta-Crédito).
