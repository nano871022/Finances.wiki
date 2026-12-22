# SMS Tarjeta de Crédito

## Objetivo

Configurar reglas que leen **mensajes de texto (SMS)** de un número emisor y crean automáticamente **compras, avances o compras de cartera** en la tarjeta de crédito. Cada regla usa una **expresión regular** para extraer del mensaje:

- **Nombre** de la compra o comercio.
- **Valor**.
- **Fecha**.

## Ruta desde el inicio

- **Lista de reglas SMS:** Configuración (barra superior) > **Tarjetas de Crédito** > **SMS Tarjeta Crédito**.
- **Crear regla:** Lista de SMS Tarjeta Crédito > **+**.
- **Editar regla:** menú de la regla > **Editar**.

## Requisitos y permisos

1. **Tarjeta de crédito creada** (ver [Tarjeta de Crédito — Configuración](Tarjeta-de-Crédito-‐-Configuración)).
2. **Tasas configuradas** para el tipo de compra que se va a crear (tarjeta, avance o cartera). Ver [Tasas](Tasas).
3. **Permiso de SMS:** al abrir la app se solicita acceso a los mensajes de texto (`READ_SMS` y `RECEIVE_SMS`). Si faltan, aparece el diálogo **“Permiso de SMS requerido”** con el botón **Aceptar** que abre el popup del sistema. Sin permiso no se pueden leer ni recibir SMS.
4. **Regla activa** para que se use al recibir o leer mensajes.

## Cómo funciona la lectura

- **En tiempo real:** cuando llega un SMS, la app compara el número emisor con los números configurados. Si coincide con una regla activa, aplica el patrón; si extrae nombre, valor y fecha, crea la compra en la tarjeta configurada.
- **Por lotes:** al recargar **Compra Realizada**, si hay reglas activas, la app lee los SMS de los últimos **días de lectura** configurados y crea las compras que coincidan.
- **Tipo de registro:** el tipo (compra normal, avance o compra de cartera) lo define la regla.
- **Cuotas:** las compras creadas por SMS se registran con las cuotas configuradas para el tipo (normalmente 1 cuota para compras; el plazo configurado para avances/cartera). Si la compra se pactó a cuotas, se debe editar la compra después para ajustar el número de cuotas, ya que el SMS no trae ese dato.
- **Deduplicación:** si ya existe una compra con el mismo nombre, fecha y valor, no se duplica.
- Las compras creadas automáticamente aparecen con el prefijo **(SMS)** en el nombre.

## Lista de SMS Tarjeta de Crédito

- **Ruta:** Configuración (barra superior) > **Tarjetas de Crédito** > **SMS Tarjeta Crédito**.
- **Qué muestra:**
  - Las reglas configuradas con su tarjeta, número/remitente y patrón.
  - Enlace a la ayuda de la wiki.
- **Acciones:**
  - **+:** crear una regla.
  - Menú de cada regla:
    - **Editar**
    - **Eliminar** (con confirmación)
    - **Activar** / **Desactivar**
    - **Duplicar**

## Formulario de SMS Tarjeta de Crédito

| Campo | Descripción |
|-------|-------------|
| **Tarjeta de Crédito** | Tarjeta a la que se cargarán las compras detectadas. |
| **Tipo de Tasa / Tipo de compra** | Compra con tarjeta, Avance o Compra de Cartera. |
| **Teléfono** | Número emisor de los SMS (por ejemplo, el del banco). |
| **Patrón** | Expresión regular con grupos de captura para nombre, valor y fecha. |
| **Días de lectura SMS** | Días hacia atrás que se leerán al validar o cargar por lotes. |

### Validar el patrón

El botón **Validar** prueba la expresión regular contra los SMS reales del número configurado en los últimos días indicados:

- Muestra la ventana de **Resultados de Validación** con:
  - Filtro **Todos / Coincidencias**.
  - Por cada mensaje: **Nombre**, **Valor** y **Fecha** extraídos, o el aviso de que no se pudieron extraer datos.
  - Contadores de **SMS encontrados** y **Coincidencias**.

### Generar el patrón con IA

Si la conexión LLM está configurada (ver [LLM Conexión](LLM-Conexión)):

1. Pulsar **Generar con IA**.
2. Seleccionar el **modelo de IA** y una o varias muestras de SMS recientes del número.
3. Pulsar **Generar**.
4. La expresión regular generada se carga en el campo **Patrón**; se recomienda revisarla y validarla antes de guardar.

## Guardar

- **Limpiar:** vacía el formulario.
- **Guardar:** crea o actualiza la regla. Los campos son obligatorios y el patrón debe ser válido.

## Notas

- Los SMS se procesan localmente en el dispositivo.
- Para pagos con débito/efectivo leídos por SMS, ver [SMS de Pagos](SMS).
- Para la lectura desde correo, ver [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito).
