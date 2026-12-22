# Configuración de compras — Tarjeta de Crédito

## Objetivo
Mostrar y configurar los ajustes que afectan a la creación y gestión de compras con tarjeta de crédito: switch Simulador, días de lectura SMS/Email, botón Leer correo electrónico y diálogo de consentimiento de Gmail, con los textos exactos de la app.

## Ruta desde el inicio
Popup de configuración de compras en la lista de compras (icono de ajustes en cada compra) o desde **Configuración (barra superior) > Tarjetas de Crédito > Configuraciones**.

## Qué muestra
El popup contiene los siguientes elementos, en orden de aparición:

### 1. Switch Simulador
- **Etiqueta/Label:** `R.string.simulator` = "Simulador"
- **Descripción:** `R.string.description_simulator` = "Permite realizar simulaciones de cambios de cuotas sin que afecte los registros; esto queda en memoria y se eliminan cuando se cambie el botón o se cierre la aplicación"
- **Estado:** On/Off; persiste en `simulatorState` y `prefs.simulator`

### 2. Campo Días leer SMS
- **Etiqueta/Label:** `R.string.days_sms_read` = "Días leer SMS"
- **Cuándo aparece:** Solo si hay reglas SMS activas (`hasActiveSms()`)
- **Función:** Indica cuántos días hacia atrás leer al validar o cargar por lotes
- **Persistencia:** `prefs.creditCardSMSDaysRead`

### 3. Campo Días leer Correo Electrónico
- **Etiqueta/Label:** `R.string.days_email_read` = "Días leer Correo Electrónico"
- **Cuándo aparece:** Solo si hay reglas de correo activas (`hasActiveEmail()`)
- **Función:** Mismo concepto que días SMS, pero para correos
- **Persistencia:** `prefs.creditCardEmailDaysRead`

### 4. Botón Leer correo electrónico
- **Etiqueta/Label:** `R.string.read_email` (visible solo cuando `hasActiveEmail` es true)
- **Función:** Valida el permiso de Gmail, abre el diálogo de consentimiento si es necesario y lee los correos de los últimos días configurados para crear compras coincidentes
- **Flujo si falta permiso:** Muestra aviso y botón **Ir a Inicio de Sesión**; al aceptar el diálogo de consentimiento, reintenta la lectura y crea las compras

### 5. Popup Recap (indicadores del período)
Muestra al final del popup los siguientes indicadores del período actual:

| Indicador | Descripción |
|-----------|-------------|
| **Total compras** | Número total de compras del período |
| **Recurrentes** | Cantidad de compras recurrentes |
| **a 1 cuota** | Compras realizadas a una sola cuota |
| **a cuotas** | Compras a múltiples cuotas |
| **Pendiente** | Monto aún por pagar |
| **Cuota** | Valor de la cuota actual |
| **Capital actual/cuotas/total** | Desglose de capital y cuotas |
| **Interés actual/cuotas/total** | Desglose de intereses |
| **Cuotas por vencer** | Cuotas que quedan por pagar |
| **Valor total** | Valor total de las compras pendientes |

### Acciones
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
