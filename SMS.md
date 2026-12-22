# SMS de Pagos

## Objetivo

Configurar la lectura automática de **mensajes de texto (SMS)** para crear pagos en una cuenta sin tener que ingresarlos manualmente. Por cada número emisor se define una **expresión regular** que extrae del mensaje:

- **Nombre** del pago o comercio.
- **Valor**.
- **Fecha**.

Cuando llega un SMS que coincide con alguna configuración activa, la app crea automáticamente el pago asociado a la cuenta configurada.

## Ruta desde el inicio

- **Configuración (barra superior) > Pagados > SMS Pagos** — lista y administración de configuraciones.
- **Configuración (barra superior) > Pagados > SMS Pagos > +** — crear una configuración.
- Menú de cada configuración > **Editar** — modificar una configuración existente.

## Requisitos y permisos

1. **Permiso de SMS:** al abrir la app se solicita acceso a los mensajes de texto. Si faltan los permisos `READ_SMS` / `RECEIVE_SMS`, aparece el diálogo **“Permiso de SMS requerido”** con el botón **Aceptar**, que abre el popup del sistema para concederlos. Si se niegan, no se pueden leer ni recibir SMS para cargar pagos.
2. **Teléfono con servicio de SMS:** la app escucha los SMS entrantes mediante un receptor registrado para `SMS_RECEIVED`.
3. **Configuración activa:** la regla de SMS debe estar activa para que se use al recibir mensajes.

## Cómo funciona la lectura

- **En tiempo real:** cuando llega un SMS, la app compara el número emisor con los números configurados. Si coincide con una regla activa, aplica la expresión regular al mensaje; si obtiene nombre, valor y fecha, crea el pago en la cuenta configurada.
- **Por lotes:** al recargar la pantalla **Pagado** (resumen mensual), si hay reglas activas, la app lee los SMS de los **últimos N días** configurados y crea los pagos que coincidan.
- **Deduplicación:** si ya existe un pago con el mismo nombre, valor y fecha, no se vuelve a crear.
- Los pagos creados automáticamente aparecen con el prefijo **(SMS)** en el nombre.

## Lista de SMS Pagos

- **Ruta:** Configuración (barra superior) > **Pagados** > **SMS Pagos**.
- **Qué muestra:**
  - Un carrusel por cuenta; cada tarjeta muestra el nombre de la cuenta.
  - Las reglas de SMS de esa cuenta con el número/teléfono y el patrón configurado.
  - Las reglas inactivas se resaltan con borde rojo.
- **Acciones:**
  - **+**: crear una regla.
  - Menú de cada regla:
    - **Editar**
    - **Eliminar** (con confirmación)
    - **Activar** / **Desactivar** según el estado
    - **Duplicar**: crea una copia de la configuración

## Formulario de SMS Pagos

- **Ruta:** Lista de SMS Pagos > **+** o **Editar**.

| Campo | Descripción |
|-------|-------------|
| **Cuenta** | Cuenta a la que se asignarán los pagos detectados. |
| **Teléfono** | Número emisor de los SMS (por ejemplo, el número del banco). |
| **Patrón** | Expresión regular con grupos de captura para nombre, valor y fecha. |

### Validación del patrón

El botón **Validar** prueba la expresión regular contra los SMS reales del teléfono para el número configurado:

- Muestra un popup con:
  - Campo para ajustar los **días de lectura**.
  - Filtro **Todos / Coinciden**.
  - Resultados por mensaje: nombre, valor y fecha extraídos, o el aviso de que no se pudieron extraer datos.
  - Contadores de **SMS encontrados** y **Coincidencias**.
- Permite comprobar y corregir el patrón antes de guardar.

### Generar el patrón con IA

Si la conexión LLM está configurada (ver [LLM Conexión](LLM-Conexión)):

1. Pulsar **Generar con IA**.
2. Seleccionar el **modelo de IA** y una o varias muestras de SMS recientes del número configurado.
3. Pulsar **Generar**.
4. La IA devuelve una expresión regular que se carga en el campo **Patrón**; se recomienda revisarla y validarla antes de guardar.

## Guardar

- **Limpiar:** borra el formulario.
- **Guardar:** crea o actualiza la regla. El teléfono, el patrón y la cuenta son obligatorios.

## Cómo escribir la expresión regular

- Debe usar grupos de captura `( ... )` para los datos que se quieren extraer.
- La app identifica automáticamente:
  - Un grupo con formato de **fecha** como fecha del pago.
  - Un grupo con formato **numérico** como valor.
  - Un grupo de texto como **nombre**.
- Se puede probar la expresión en herramientas como [Regex 101](https://regex101.com/).

## Notas

- Los días de lectura de SMS se configuran en la propia validación o desde el icono de ajustes de la **Lista de Pagos**.
- Esta funcionalidad es local: los mensajes se procesan en el dispositivo y no se comparten.
- Para la lectura equivalente desde correo electrónico, ver [Correo de Pagos](Correo-Pagos).
