# Permisos y consentimientos

## Objetivo
Describir los permisos que solicita la aplicación al abrirse y los diálogos de consentimiento que el usuario debe autorizar para usar funciones de SMS, correo y Google Drive, con los textos exactos de la app.

## SMS (al abrir la app)
- Al iniciar la aplicación, si faltan los permisos `READ_SMS` y `RECEIVE_SMS`, aparece un diálogo **“Permiso de SMS requerido”** con:
  - **Título:** `permission_sms_rationale_title` (texto de la app)
  - **Mensaje:** `permission_sms_rationale_message` (texto de la app)
  - **Botón:** **Aceptar**, que ejecuta `ActivityCompat.requestPermissions(..., requestCode=1)`.
- Si el usuario **niega** los permisos: Toast `"Permissions not granted to SMS"` (`onRequestPermissionsResult`) y la lectura automática de SMS queda inhabilitada.
- Después de denegar, el menú **Configuración > Tarjetas de Crédito > SMS Tarjeta Crédito** y **Configuración > Pagados > SMS Pagos** muestran que no hay permisos activos.
- Para **reconcederlos**, el usuario debe ir a la configuración de Android y otorgar los permisos manualmente; la próxima apertura de la app vuelve a solicitarlos.

## Gmail (consentimiento para leer correos)
- Si la app aún no tiene permiso para leer Gmail, la pantalla muestra un aviso y el botón **Ir a Inicio de Sesión**.
- Al pulsar **Validar** o **Leer correo electrónico** en configuraciones de SMS/correo/Tarjeta, si Gmail pide autorización se abre el diálogo **Autorización de Gmail** con:
  - **Título:** `email_consent_title` = "Autorización de Gmail"
  - **Mensaje:** `email_consent_message` = "Para leer tus correos necesitas autorizar el acceso a Gmail. ¿Quieres continuar?"
  - **Botón Confirmar:** `email_consent_confirm` = "Autorizar"
  - **Botón Dismiss:** `email_consent_dismiss` = "Ahora no"
  - **No disponible:** `email_consent_unavailable` = "No se pudo abrir la pantalla de autorización. Ve a Inicio de sesión para conceder el permiso."
- Al aceptar, se guarda el consentimiento y la app puede leer correos; al denegar, se muestra aviso y se vuelve al estado de “sin permiso”.
- El permiso se verifica en `EmailListCreditCardViewModel.checkEmailAccess()` y `EmailCreditCardViewModel.validateAccess()`.

## Google Drive (backup, restauración y sincronización automática)
- En **Cuenta Google > Perfil**, la sección **Permissions & Status** muestra filas:
  - **Google Drive:** si falta, aparece **Garantizar permisos**; al aceptar se solicita `DRIVE_APPDATA`.
  - **Leer Correos Electrónicos:** visible solo con sesión iniciada; mismo patrón “Garantizar permisos” → `GMAIL_READONLY`.
  - **SMS:** siempre visible; `grantSmsPermission()` solicita los permisos de SMS.
- Si el usuario **deniega** algún permiso, la funcionalidad asociada (backup, restauración, lectura automática de correo) queda inhabilitada hasta que se reconceda.

## Nota sobre permisos en Cuenta Google
- `GoogleLoginService.isSmsAccessGranted()` devuelve `true` fijo; la solicitud real ocurre en `MainActivity` al abrir la app.
- El switch de **Sincronización automática** se deshabilita si `!isGoogleDriveGranted`, con un aviso para conceder el permiso de Drive.

## Submódulos y páginas relacionadas
- [Cuenta Google, Backup y Restauración](Backup-Y-Restauración)
- [LLM Conexión](LLM-Conexión)
- [Privacidad---Privacity.md](Privacidad---Privacity)
- [SMS de Pagos](SMS) y [SMS Tarjeta de Crédito](Sms-‐-Tarjeta-Crédito)
- [Correo de Pagos](Correo-Pagos) y [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito)
