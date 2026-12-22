# Correo de Pagos

## Objetivo

Configurar reglas que leen **correos electrónicos de Gmail** para crear pagos automáticamente en una cuenta. Cada regla define un **remitente**, un **patrón de asunto** y un **patrón de mensaje** (expresión regular) que extrae nombre, valor y fecha de la compra o pago.

## Ruta desde el inicio

- **Configuración (barra superior) > Pagados > Correo Electrónico Pagos** — lista de reglas.
- **Configuración (barra superior) > Pagados > Correo Electrónico Pagos > +** — crear una regla.
- Menú de cada regla > **Editar**.

## Requisitos y permisos

1. **Cuenta Google iniciada:** la app debe tener una sesión de Google activa y con autorización de lectura de Gmail. Se gestiona desde **Configuración > Configuración > Cuenta Google** (ver [Backup y Restauración](Backup-Y-Restauración)).
2. **Autorización de Gmail:** si aún no se concedió, la pantalla muestra el aviso de que no hay permisos y un botón **Ir a Inicio de Sesión**. Si al validar o leer correos Gmail pide autorización, la app muestra un diálogo de **Autorización de Gmail**; al aceptar se abre la pantalla de consentimiento y, al volver, se reintenta la operación.
3. **Conexión a Internet** y una regla activa.

## Cómo funciona la lectura

- La app consulta Gmail por remitente y por los últimos **N días** configurados (máximo 20 correos por consulta).
- Filtra localmente por el **asunto** (coincidencia parcial, sin distinguir mayúsculas).
- Aplica el **patrón del cuerpo** del correo para extraer:
  - **Nombre**
  - **Valor**
  - **Fecha**
- Si hay coincidencia, crea el pago en la cuenta configurada con el prefijo **(EMAIL)** en el nombre.
- **Deduplicación:** si ya existe un pago con el mismo nombre, valor y fecha, no se duplica.
- La lectura se lanza desde la **Lista de Pagos** con el botón **Leer correo electrónico**, usando los días de lectura configurados.

## Lista de Correo de Pagos

- **Ruta:** Configuración (barra superior) > **Pagados** > **Correo Electrónico Pagos**.
- **Qué muestra:**
  - Si no hay permiso de Gmail: mensaje de error y botón **Ir a Inicio de Sesión**.
  - Si hay permiso: un carrusel agrupado por cuenta con las reglas de esa cuenta y su remitente/asunto.
  - Las reglas inactivas se resaltan.
- **Acciones:**
  - **+**: crear una regla.
  - Menú de cada regla:
    - **Editar**
    - **Duplicar**
    - **Activar** / **Desactivar**
    - **Eliminar** (con confirmación)

## Formulario de correo de pago

| Campo | Descripción |
|-------|-------------|
| **Cuenta** | Cuenta a la que se asignarán los pagos detectados. |
| **Remitente** | Dirección o remitente del correo (por ejemplo, el banco). |
| **Patrón Asunto** | Expresión regular o texto que debe cumplir el asunto. |
| **Patrón Mensaje** | Expresión regular sobre el cuerpo del correo con grupos para nombre, valor y fecha. |

### Validación del patrón

El botón **Validar** prueba los patrones contra correos reales del remitente:

- Popup con:
  - Campo para los **días de lectura** de correo.
  - Filtro **Todos / Coinciden**.
  - Resultados con nombre, valor y fecha extraídos o el aviso de no extracción.
  - Contadores de **Correos encontrados** y **Coincidencias**.
- Si Gmail requiere autorización, se dispara el flujo de consentimiento descrito arriba.

### Generar los patrones con IA

Si la conexión LLM está configurada (ver [LLM Conexión](LLM-Conexión)):

1. Pulsar **Generar con IA**.
2. Seleccionar el **modelo de IA** y una o varias muestras de correos recientes del remitente.
3. Pulsar **Generar**.
4. La IA devuelve los patrones de asunto y cuerpo; se cargan en el formulario y es recomendable validarlos antes de guardar.

## Guardar

- **Limpiar:** borra el formulario.
- **Guardar:** crea o actualiza la regla. Cuenta, remitente, patrón de asunto y patrón de mensaje son obligatorios.

## Notas

- Los días de lectura de correo se configuran en la validación o desde el icono de ajustes de la **Lista de Pagos**.
- El patrón del **cuerpo** es el que extrae nombre, valor y fecha; el patrón de asunto filtra los correos.
- La lectura de correo es equivalente a la de [SMS de Pagos](SMS), pero usando Gmail.
