# Configuración de compras — Tarjeta de Crédito

## Objetivo
Mostrar y configurar los ajustes que afectan a la creación y gestión de compras con tarjeta de crédito: switch Simulador, días de lectura SMS/Email, botón Leer correo electrónico y diálogo de consentimiento de Gmail.

## Ruta desde el inicio
Popup de configuración de compras en la lista de compras (icono de ajustes en cada compra) o desde **Configuración (barra superior) > Tarjetas de Crédito > Configuraciones**.

## Qué muestra
El popup contiene:

1. **Simulador:** switch que activa una simulación de cambios de cuotas sin afectar los registros; los cambios quedan en memoria y se descartan al cerrar.
2. **Días de lectura SMS:** campo numérico visible si hay reglas SMS activas; indica cuántos días hacia atrás leer al validar o cargar por lotes.
3. **Días de lectura correo:** campo numérico visible si hay reglas de correo activas; mismo concepto que SMS.
4. **Leer correo electrónico:** botón que valida el permiso de Gmail, abre el diálogo de consentimiento si es necesario y lee los correos de los últimos días configurados para crear compras coincidentes.
5. **Popup Recap:** muestra indicadores del período actual:
   - Total compras / Recurrentes / a 1 cuota / a cuotas.
   - Pendiente, cuota, capital actual/cuotas/total.
   - Interés actual/cuotas/total.
   - Cuotas por vencer y valor total.
   - Próximas a vencer y valor total.

## Acciones
- Marcar/desmarcar el switch **Simulador**.
- Ajustar los números de días de lectura SMS y correo.
- Pulsar **Leer correo electrónico**: si faltan permisos, muestra aviso y botón **Ir a Inicio de Sesión**; al aceptar el diálogo de consentimiento, reintenta la lectura y crea las compras.
- Guardar los días configurados; el popup cierra y los cambios persisten en la configuración de la tarjeta.

## Submódulos y páginas relacionadas
- [Tarjeta de Crédito](Tarjeta-de-Crédito)
- [Acciones sobre compras](Acciones-sobre-Compras-TC)
- [SMS Tarjeta de Crédito](Sms-‐-Tarjeta-Crédito)
- [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito)
- [LLM Conexión](LLM-Conexión) — IA en generación de patrones
