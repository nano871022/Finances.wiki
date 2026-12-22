# Ingreso con IA

## Objetivo
Registrar una compra o pago desde la pantalla Resumen escribiendo una frase en lenguaje natural, usando un modelo LLM configurado.

## Ruta desde el inicio
Pantalla principal **Resumen** > botón flotante **IA** (solo visible si hay una configuración LLM activa).

## Qué muestra
Diálogo modal con:
- **Título:** “Ingrese información de su compra o pago”.
- **Campo de texto multilínea** con placeholder de ejemplo (p. ej., “compra de 70000 en tenis el día de ayer”).
- **Leyenda:** “Debe especificar cuenta y tarjeta de crédito usadas. Si no se especifica y solo tiene una, se asignará a esa automáticamente.”
- **Mensajes de estado/error** durante el procesamiento.
- **Botones:** “Cancelar” e “Ingresar” (habilitado si el texto no está vacío y no está procesando).

## Cómo funciona
1. El usuario escribe una frase natural que describe la transacción.
2. La app envía el texto junto con la fecha actual, las cuentas activas y las tarjetas al modelo LLM configurado.
3. La IA interpreta si es un **pago** (efectivo/débito) o una **compra** (tarjeta de crédito) y extrae:
   - **Cuenta** usada (si hay varias, conviene especificar en el texto).
   - **Tarjeta de crédito** usada.
   - **Nombre** del producto/servicio.
   - **Valor** numérico.
   - **Fecha** de la transacción.
4. Si el análisis tiene éxito:
   - **Tipo pago:** crea un registro de pago en el módulo [Pagos](Pagos) con prefijo **(IA)** en el nombre.
   - **Tipo compra:** crea una compra en el módulo [Tarjeta de Crédito](Tarjeta-de-Crédito) con prefijo **(IA)**.
   - Se muestra un Toast de éxito, se limpian los campos y se recarga el Resumen.
5. Si falla (cuota agotada, API Key inválida, modelo ocupado):
   - Se muestra un mensaje de error (`aiErrorMessage`).
   - La app reintenta una vez si el modelo está ocupado.
   - El diálogo permanece abierto y el usuario puede corregir el texto.

## Requisitos
- Configuración LLM activa (ver [LLM Conexión](LLM-Conexión)).
- Permiso **Internet** para conectarse al proveedor.
- La app puede requerir permisos SMS/Gmail dependiendo del tipo de registro creado.

## Submódulos y páginas relacionadas
- [Resumen](Resumen) — donde se accede.
- [LLM Conexión](LLM-Conexión) — para configurar el proveedor y modelo.
- [Privacidad---Privacity.md](Privacidad---Privacity) — qué datos se envían.
