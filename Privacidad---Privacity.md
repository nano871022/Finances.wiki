# Privacidad

Esta aplicación es de uso personal. La información que se ingresa se almacena en el dispositivo donde está instalada y no se comparte con terceros.

## Datos y almacenamiento

- Los datos financieros (cuentas, pagos, créditos, tarjetas, ingresos, proyecciones, etc.) se guardan localmente en el dispositivo.
- La app puede crear una copia de respaldo en la cuenta de Google Drive del usuario. Esa copia queda bajo su control y solo se usa para restaurar la información en el mismo dispositivo u otro.
- La información no se envía a servidores de terceros.

## Lectura de SMS

La app puede leer los mensajes de texto del dispositivo, pero solo utiliza aquellos que coinciden con las reglas configuradas por el usuario en el módulo de SMS. De cada mensaje coincidente extrae el nombre, el valor y la fecha para crear un pago o una compra. El procesamiento se realiza localmente y el usuario decide qué números y patrones configurar.

## Lectura de correo electrónico (Gmail)

La app puede leer correos electrónicos de la cuenta de Gmail que el usuario autorice, únicamente para buscar los remitentes y patrones configurados por él. La autorización se concede mediante el flujo de Google y se puede revisar o retirar desde la cuenta de Google.

## Inteligencia artificial (LLM)

Si el usuario configura una conexión LLM (proveedor, API Key, URL y modelo), la app envía a ese proveedor los mensajes o textos necesarios para generar patrones de SMS/correo o interpretar una transacción escrita por el usuario. La conexión la configura y controla el propio usuario.

## Google Drive

El acceso a Google Drive se usa únicamente para respaldar y restaurar la base de datos de la aplicación.

---

*This application is for personal use. Your information is kept on your device and is not shared with third parties. SMS and Gmail access is limited to the rules you configure, data is processed locally, and Google Drive is used only for backup and restore. If you configure an LLM provider, the texts you submit are sent to that provider under your own settings.*
