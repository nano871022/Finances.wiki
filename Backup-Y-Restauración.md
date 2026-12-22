# Cuenta Google, Backup y Restauración

## Objetivo

Iniciar sesión con Google para:

- Hacer **backup** de la base de datos local en Google Drive (carpeta privada de la app) y **restaurarla** en este u otro dispositivo.
- Conceder permiso de **lectura de Gmail** para las reglas de correo de Pagos y Tarjeta de Crédito.
- Configurar la **sincronización automática** diaria entre el dispositivo y Drive.

## Ruta desde el inicio

**Configuración (barra superior) > Configuración > Cuenta Google**

## Pantallas y pestañas

La pantalla tiene tres pestañas inferiores (cuando no hay una operación en curso):

### 1. Perfil

- **Si no hay sesión:** tarjeta **Conectarse con la nube** con el estado (“No ha Iniciado Sesión”) y el botón **Iniciar Sesión**.
- **Si hay sesión:** foto, nombre, correo, etiqueta **Miembro VIP** y fecha de la última sincronización.
- **Sincronización automática:**
  - Interruptor para activarla (requiere permiso de Google Drive; si falta, muestra un aviso para concederlo).
  - **Rol de este dispositivo:**
    - **Maestro:** respalda en Drive cuando hay datos locales nuevos.
    - **Esclavo:** restaura desde Drive cuando el respaldo es más reciente.
  - **Hora de sincronización:** hora del día (0 a 23) en que se ejecuta la sincronización diaria.
- **Permisos y estado** («Permissions & Status»):
  - **Google Drive** y **Leer Correos Electrónicos** (con sesión iniciada) y **SMS**.
  - Si un permiso falta, aparece **Garantizar permisos**; al aceptar se solicita el acceso a Drive y a Gmail de solo lectura.
- **Administración de Cuenta:**
  - **Seguridad & Privacidad:** descripción de cómo se tratan los datos (ver [Privacidad](Privacidad---Privacity)).
  - **Finalizar Sesión:** cierra la sesión de Google.

### 2. Sincronizar

Disponible con sesión iniciada. Muestra:

- **Estado de Sincronización:** Actualizado, Desactualizado, Sin sincronizar o Sin verificar, con su icono y color.
- **Cuenta Conectada**.
- **Almacenamiento** usado y disponible en Drive, con porcentaje.
- **Último Backup:** fecha, hora y tamaño.
- **Acciones con los datos:**
  - **Backup:** pide confirmación y sube la base de datos local a Google Drive.
  - **Restaurar:** pide confirmación (advierte que todos los datos locales serán reemplazados), descarga la copia de Drive y la carga en el dispositivo.

### 3. Base de Datos

- Tabla con el **nombre y la cantidad de registros** de cada tabla local.
- Total de registros al pie.
- Estados de carga y “No hay datos que mostrar”.

## Sincronización automática

- Se ejecuta **una vez al día** a la hora configurada, con conexión a Internet.
- Según el rol:
  - **Maestro:** hace backup si hay datos locales nuevos y el respaldo remoto no es más reciente.
  - **Esclavo:** restaura si el respaldo remoto es más reciente que los datos locales (o si no hay datos locales).
- El estado se muestra en la tarjeta de sincronización de la pestaña Sincronizar.

## Requisitos y permisos

- Cuenta de Google en el dispositivo.
- Permiso de **Google Drive (solo datos de la app)** para backup/restauración y sincronización.
- Permiso de **Gmail de solo lectura** para las reglas de correo.
- Conexión a Internet.

## Notas

- El backup se guarda en la carpeta privada de la aplicación en Google Drive, bajo la cuenta del usuario.
- La restauración reemplaza los datos locales; conviene hacer un backup antes si se quiere conservar el estado actual.
- Para las reglas de correo, ver [Correo de Pagos](Correo-Pagos) y [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito).
