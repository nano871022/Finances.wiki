# Módulo de Pagos

## Objetivo

Registrar y controlar los **pagos realizados desde cuentas bancarias o en efectivo** (débito, QR, PSE, retiros, pagos automáticos, etc.). El módulo permite:

- Llevar el listado de pagos por cuenta y por mes.
- Consultar los periodos (años/meses) en los que se han registrado pagos y sus montos.
- Crear pagos manualmente con el botón **+**.
- Cargar pagos automáticamente desde **SMS**, **correo electrónico (Gmail)** o mediante **IA**.
- Administrar las cuentas y los ingresos asociados.
- Planear gastos futuros con **Proyecciones**.

> En la app conviven varios nombres parecidos. Para evitar confusiones:
>
> - **Pagado** (menú lateral): resumen mensual de pagos por cuenta. Es la entrada principal al módulo.
> - **Pagos** (Configuración, barra superior): lista de verificación de pagos del mes actual (pagos registrados + recurrentes pendientes).
> - **Pagados** (Configuración > Pagados > Pagados): histórico agregado de solo lectura por año y mes.

## Ruta desde el inicio

La pantalla inicial de la app es **Resumen**. Desde allí:

| Pantalla | Ruta |
|----------|------|
| Pagado (resumen mensual por cuenta) | Menú lateral > **Pagado** |
| Proyecciones | Menú lateral > **Proyecciones** |
| Lista de pagos del mes | Menú lateral > **Pagado** > botón ver (ojo) |
| Periodos con pagos | Menú lateral > **Pagado** > botón calendario |
| Crear pago manual | Menú lateral > **Pagado** > botón **+** |
| Pagos (verificación del mes) | Configuración (barra superior) > **Pagos** |
| Lista de cuentas | Configuración (barra superior) > **Pagados** > **Lista Cuentas** |
| SMS de Pagos | Configuración (barra superior) > **Pagados** > **SMS Pagos** |
| Correo de Pagos | Configuración (barra superior) > **Pagados** > **Correo Electrónico Pagos** |
| Pagados (histórico) | Configuración (barra superior) > **Pagados** > **Pagados** |

También se puede crear un pago en efectivo desde **Resumen** con el botón **+**.

## Pantallas del módulo

### Pagado — resumen mensual por cuenta

- **Ruta:** Menú lateral > **Pagado**.
- **Qué muestra:**
  - Selector de **Cuenta** (cuentas activas).
  - **Periodo** actual (mes y año), **Cantidad** de pagos, **Total Pagos**, **Total Ingresos** e **Ingresos − Pagos** (en verde si es positivo).
  - Gráfico circular con la distribución de pagos por nombre de ítem.
- **Acciones (botones flotantes):**
  - 👁 Ver: abre la **Lista de Pagos** de la cuenta y el mes.
  - 📅 Periodos: abre los periodos con pagos de la cuenta.
  - **+**: abre el formulario para agregar un pago.
- **Carga automática:** al recargar, si hay configuraciones de SMS activas, se leen los SMS de los últimos días configurados y se crean los pagos que coincidan.
- **Si no hay cuentas:** la app pide crear una cuenta antes de usar el módulo.

### Lista de Pagos

- **Ruta:** Menú lateral > **Pagado** > botón ver (ojo); o desde Periodos > Ver.
- **Qué muestra:**
  - Encabezado con el **Periodo** y el **Valor** total.
  - Pagos agrupados por mes, con el total de cada mes.
  - Cada pago muestra el día, el nombre del ítem y el valor. Los pagos recurrentes se resaltan con borde rojo.
- **Acciones:**
  - **+**: agregar un pago.
  - Menú de cada pago:
    - **Editar:** abre el formulario (disponible para pagos de los últimos meses).
    - **Eliminar:** confirma y borra el pago.
    - **Copiar:** crea una copia del pago.
    - **Finalizar:** disponible en pagos recurrentes; deja de generarlo en los meses siguientes.
  - Icono de ajustes de lectura automática:
    - **Días de lectura SMS** y **Días de lectura correo** (se muestran si hay configuraciones activas).
    - Botón **Leer correo electrónico**: valida el permiso de Gmail, lee los correos de los últimos días y crea los pagos coincidentes. Si Gmail requiere autorización, muestra un diálogo para concederla.
    - **Guardar:** almacena los días de lectura configurados.

### Formulario de pago (crear / editar)

- **Ruta:** Lista de Pagos o Pagado > **+**; también desde **Resumen** > **+** > pago en efectivo.
- **Campos:**
  - **Cuenta** (obligatoria).
  - **Fecha de pago** (por defecto hoy).
  - **Nombre del ítem** (obligatorio).
  - **Valor** (mayor que cero).
  - **Recurrente** (casilla).
- **Acciones:** **Limpiar** y **Guardar**. Al guardar un pago nuevo o una edición se vuelve a la pantalla anterior.
- Los pagos creados automáticamente por SMS o correo llevan el prefijo **(SMS)** o **(EMAIL)** en el nombre.

### Periodos

- **Ruta:** Menú lateral > **Pagado** > botón calendario.
- **Qué muestra:**
  - Cantidad total de pagos y valor total de la cuenta.
  - Lista de años expandible; al abrir un año se ven los meses con su cantidad y valor.
- **Acciones:** expandir/colapsar años y usar **Ver** en un mes para abrir la Lista de Pagos de ese mes.

### Pagos — verificación del mes

- **Ruta:** Configuración (barra superior) > **Pagos**.
- **Objetivo:** revisar y marcar los pagos del **mes actual**.
- **Qué muestra:**
  - Totales **A Pagar** y **Pagado**.
  - Lista de pagos del mes (registrados y recurrentes pendientes) con casilla de verificación, nombre, valor y fecha/días restantes.
- **Acciones:**
  - Marcar o desmarcar la casilla de cada pago.
  - **Guardar:** crea los pagos recurrentes pendientes y actualiza los marcados.
  - **Pulsación larga** sobre un pago: muestra la opción **Eliminar** con confirmación.

### Pagados — histórico por año y mes

- **Ruta:** Configuración (barra superior) > **Pagados** > **Pagados**.
- **Qué muestra:** cantidad y **Total Pagado**; lista de años expandible y, dentro de cada año, los meses con su cantidad y total.
- **Acciones:** solo expandir/colapsar. Es una pantalla de consulta.

## Submódulos y páginas relacionadas

- [Cuentas](Cuentas) — creación y administración de cuentas.
- [Ingresos](Ingresos) — ingresos recurrentes por cuenta.
- [SMS de Pagos](SMS) — lectura automática de pagos desde mensajes de texto.
- [Correo de Pagos](Correo-Pagos) — lectura automática de pagos desde Gmail.
- [Proyecciones](Proyecciones) — metas y ahorro programado.

## Notas

- Los pagos cargados automáticamente se deduplican por nombre, valor y fecha: si el mismo pago ya existe, no se vuelve a crear.
- La lectura de SMS se hace tanto en tiempo real (cuando llega un mensaje) como por lotes al recargar la vista mensual.
- La **Cuenta** es el eje del módulo: los pagos, ingresos y configuraciones de SMS/correo se asocian a una cuenta.
