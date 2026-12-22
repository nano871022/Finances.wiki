# LLM Conexión e Ingreso con IA

## Objetivo

Configurar uno o varios proveedores de **inteligencia artificial (LLM)** para:

- Registrar compras o pagos desde [Resumen](Resumen) escribiendo una frase en lenguaje natural (**Ingreso con IA**).
- **Generar con IA** los patrones (expresiones regulares) de las reglas de [SMS de Pagos](SMS), [Correo de Pagos](Correo-Pagos), [SMS Tarjeta de Crédito](Sms-‐-Tarjeta-Crédito) y [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito).

## Ruta desde el inicio

- **Configurar LLM:** Configuración (barra superior) > **Configuración** > **LLM Conección**.
- **Usar Ingreso con IA:** pantalla inicial [Resumen](Resumen) > botón flotante **IA** (solo aparece si hay una configuración LLM activa).

## Configuración de LLM Conexión

### Lista de configuraciones

- **Qué muestra:**
  - Cada configuración con su **Nombre**, **Proveedor**, **Modelo** y estado **ACTIVO / INACTIVO**.
  - La configuración por defecto se marca como tal.
  - Si no hay configuraciones: “No hay configuraciones LLM. Presione + para agregar una.”
- **Acciones:**
  - **+:** abre el formulario **Nueva Configuración LLM**.
  - Menú de cada configuración: **Editar**, **Activar**, **Desactivar** y **Eliminar** (con confirmación).
  - Solo puede haber **una configuración activa** a la vez; al activar una se desactiva la anterior.

### Formulario de configuración

| Campo | Descripción |
|-------|-------------|
| **Nombre** | Nombre para identificar la configuración (obligatorio). |
| **Proveedor de IA** | Gemini, DeepSeek, Grok, OpenRouter o Mistral. |
| **API Key** | Clave de acceso del proveedor (obligatoria). Al escribirla se cargan los modelos disponibles. |
| **URL del Servidor** | Dirección del API del proveedor; se precarga según el proveedor seleccionado y se puede editar. |
| **Modelo** | Modelo a usar; se selecciona de la lista cargada y se puede recargar. |
| **Activo** | Marca la configuración como activa (solo una puede estarlo). |

- **Validaciones:** nombre y API Key no vacíos; si falla la carga de modelos se muestra un mensaje de error.
- **Acciones:** **Guardar** (crear o actualizar) y **Cancelar**.
- En OpenRouter los modelos gratuitos se muestran con la etiqueta **(Gratis)**.

## Ingreso con IA

- **Ruta:** [Resumen](Resumen) > botón flotante **IA**.
- **Requisitos:** una configuración LLM activa y conexión a Internet.
- **Cómo se usa:**
  1. Pulsar el botón **IA**.
  2. Escribir una frase con la compra o el pago. Ejemplo: “compra de 70000 en tenis el día de ayer” o “pago servicios públicos 80000 el día de hoy”.
  3. Pulsar **Ingresar**.
- **Qué hace la app:**
  - Envía el texto junto con la fecha actual, las cuentas activas y las tarjetas de crédito al modelo configurado.
  - La IA interpreta si es un **pago** (efectivo/débito) o una **compra** (tarjeta de crédito) y extrae nombre, valor, fecha, cuenta y tarjeta.
  - Si no se indica cuenta o tarjeta y solo hay una, se asigna automáticamente. Si hay varias, conviene especificarla en el texto.
  - Crea el registro correspondiente: pago en [Pagos](Pagos) o compra en [Tarjeta de Crédito](Tarjeta-de-Crédito) con el prefijo **(IA)** en el nombre.
- **Mensajes:** muestra el resultado o un mensaje de error (por ejemplo, cuota agotada, API Key inválida o modelo ocupado) y recarga el Resumen si tuvo éxito.

## Cómo se usa la IA en los patrones de SMS y correo

En los formularios de SMS y correo, cuando hay una configuración LLM activa aparece el botón **Generar con IA**:

1. Se seleccionan una o varias muestras reales de mensajes o correos.
2. Se elige el modelo.
3. La IA devuelve la expresión regular (y en correo, los patrones de asunto y mensaje).
4. El patrón se carga en el formulario para revisarlo y validarlo con **Validar**.

## Privacidad

- La API Key y la configuración se almacenan en el dispositivo.
- Los textos enviados al modelo (mensajes de ejemplo, correos de ejemplo o la frase de Ingreso con IA) se envían al proveedor elegido por el usuario.
- Ver [Privacidad](Privacidad---Privacity).
