# Módulo de Créditos

## Objetivo
Gestionar los **créditos reales** que el usuario tiene pendientes (normalmente de cuota fija): consultar cuánto se paga cada mes, el detalle por crédito, los periodos, la tabla de amortización, los cobros adicionales, los valores extra y los periodos de gracia.

> **No confundir con los simuladores.** El **Simulador Cuota Fija** (menú lateral > **Cuota del Crédito**) y el **Simulador Cuota Variable** sirven para calcular escenarios y **no crean créditos reales** ni afectan esta sección. Ver [Simuladores](Simuladores).

## Ruta desde el inicio
**Menú lateral > Creditos a Pagar**.

Desde el resumen de créditos:

| Pantalla | Ruta |
|----------|------|
| Detalle de créditos | Menú lateral > **Creditos a Pagar** > botón **Detalle** (ojo) |
| Periodos | Menú lateral > **Creditos a Pagar** > botón **Periodos** (calendario) |
| Agregar crédito | Menú lateral > **Creditos a Pagar** > botón **Agregar Crédito** |
| Editar crédito | Detalle > menú del crédito > **Editar** |
| Tabla de amortización | Detalle > menú del crédito > **Amortización** |
| Adicionales | Detalle > menú del crédito > **Adicional**, o desde la tabla de amortización > **Adicional a Pagar** |
| Valores extra | Tabla de amortización del crédito > **Valor extra** |
| Periodo de gracia | Detalle > menú del crédito > **Periodo de Gracia** |

## Pantallas del módulo

### Creditos a Pagar — resumen de créditos
- **Ruta:** Menú lateral > **Creditos a Pagar**.
- **Qué muestra:**
  - **Cantidad** de créditos activos.
  - **Mes de Pago** (mes y año del periodo consultado; normalmente el actual).
  - **Valor de la Cuota** (suma de cuotas, incluyendo adicionales).
  - **Valor Intereses**, **Valor a Capital** y **Pendiente por Pagar**.
  - **Valor Adicional** (suma de cobros adicionales).
  - Gráfico circular con la distribución de la cuota por crédito.
- **Acciones:**
  - **Periodos:** ver el histórico agregado por año y mes.
  - **Detalle:** abrir la lista de créditos.
  - **Agregar Crédito:** crear un crédito nuevo.
- **Estados:** "Cargando Datos" y "No hay data que mostrar".

### Detalle — lista de créditos
- **Ruta:** Menú lateral > **Creditos a Pagar** > botón **Detalle**.
- **Qué muestra:**
  - Resumen superior: **Deuda Total**, cantidad **#** de créditos y **Cuota Total**.
  - Créditos agrupados por año y mes de la fecha del crédito.
  - Cada tarjeta muestra día, nombre y **meses pagados / total de meses**.
  - Al expandir un crédito: **Valor** del crédito, **Intereses** (tasa y tipo), **Cuota** (se muestra resaltada si el crédito está en periodo de gracia).
- **Acciones:**
  - **+ Agregar Crédito.**
  - Menú de cada crédito:
    - **Editar.**
    - **Adicional:** lista de cobros adicionales del crédito.
    - **Amortización:** tabla de amortización.
    - **Periodo de Gracia:** abre popup para registrar uno.
    - **Eliminar:** confirma y borra el crédito.
    - **Eliminar Periodo de Gracia:** aparece cuando el crédito está en gracia; confirma y elimina el periodo.

### Periodos de créditos
- **Ruta:** Menú lateral > **Creditos a Pagar** > botón **Periodos**.
- **Qué muestra:**
  - Tarjetas por año con **Cantidad** de créditos y **Valor Pagado**.
  - Al expandir un año: filas por mes con cantidad, nombre del mes y valor en COP.
- **Acciones:** solo expandir/colapsar. Es una vista de consulta de los valores agregados por mes.

### Formulario de crédito (crear / editar)
- **Ruta:** Desde **Creditos a Pagar** > **Agregar Crédito**, o Detalle > menú del crédito > **Editar**.
- **Campos:**

| Campo | Descripción |
|-------|-------------|
| **Fecha del Crédito** | Fecha de inicio del crédito. |
| **Tipo de Pago** | Mensual, Bi-Mensual, Trimestral, Cuatrimestral, Semestral o Anual. |
| **Nombre** | Nombre del crédito (obligatorio). |
| **Valor** | Valor del crédito (mayor que cero). |
| **Tasa** | Tasa de interés (mayor que cero). |
| **Tipo de Tasa** | Efectivo Anual (EA), Efectivo Mensual (EM), Nominal Anual (NA) o Nominal Mensual (NM). |
| **Meses** | Número de meses o cuotas. |
| **Valor de la Cuota** | Cuota calculada; se puede editar manualmente. |

- **Acciones:**
  - **Calcular cuota:** al completar valor, tasa, tipo de tasa y meses, la app calcula la cuota y la muestra en **Valor de la Cuota**.
  - **Limpiar:** borra los campos (la fecha vuelve a hoy).
  - **Guardar:** valida los campos, guarda el crédito nuevo o los cambios y vuelve atrás. Los campos deben estar completos y la cuota debe ser mayor que cero.

### Tabla de amortización del crédito
- **Ruta:** Detalle > menú del crédito > **Amortización**.
- **Qué muestra:**
  - Encabezado con **Fecha del Crédito**, **Periodos** y **Tasa** (con su tipo).
  - Sección expandible con **Adicional Mensual** (suma de adicionales) y **Valor de la Cuota**.
  - Tabla mes a mes con: **Valor** (saldo pendiente), **Capital**, **Interés** y **Cuota**.
  - Separadores por año con la suma de capital e intereses; pie con **Total**, total de capital, intereses y cuota.
  - Se resalta la fila correspondiente a las cuotas pagadas.
- **Acciones:**
  - **Valor extra:** abre la pantalla de valores extra del crédito.
  - **Adicional a Pagar:** abre la lista de adicionales del crédito.

### Adicionales del crédito
- **Ruta:** Detalle > menú del crédito > **Adicional**, o Tabla de amortización > **Adicional a Pagar**.
- **Qué muestra:**
  - Tabla con **#**, **Nombre** y **Valor** de cada cobro adicional.
  - Pie con la cantidad de registros y el **Valor Total**.
- **Acciones:**
  - **+ Agregar:** abre el formulario de adicional.
  - Menú de cada fila: **Editar** y **Eliminar** (con confirmación).
- **Formulario de Adicional:**

| Campo | Descripción |
|-------|-------------|
| **Fecha Inicio** | Fecha desde la que aplica el adicional (por defecto hoy). |
| **Nombre** | Nombre del cobro adicional (obligatorio). |
| **Valor** | Valor del adicional (mayor que cero). |

- **Acciones:** **Limpiar** y **Guardar**.
- El adicional se suma a la cuota del crédito en el resumen y en el detalle.

### Valores extra
- **Ruta:** Tabla de amortización del crédito > **Valor extra**.
- **Qué muestra:**
  - Tabla con el **número de cuota** y el **valor** de cada pago extra aplicado.
  - Pie con el **Total** de valores extra.
- **Acciones:**
  - **+:** abre el diálogo para agregar un valor extra.
  - En el diálogo: indicar **número de cuota** y **valor**; **Guardar** o **Cancelar**.
- El valor extra se suma al **Capital** de la cuota indicada en la tabla de amortización.

### Periodo de gracia
- **Ruta:** Detalle > menú del crédito > **Periodo de Gracia**.
- **Objetivo:** registrar meses en los que no se paga cuota del crédito.
- **Campos:**
  - **Periodos:** cantidad de meses de gracia (por defecto 1).
  - **Mes Anterior / Mes Actual / Mes Siguiente:** radio para ubicar el inicio de la gracia (por defecto Mes Actual).
  - **Fecha Inicio** y **Fecha Fin:** fechas del periodo.
- **Acciones:** **Cancelar** y **Guardar**.
- **Efecto:** mientras el crédito está en gracia, en el detalle su cuota se muestra resaltada y el menú cambia: aparece **Eliminar Periodo de Gracia** y se ocultan **Periodo de Gracia** y **Eliminar**.

## Conceptos clave
- **Cuota fija:** la cuota del crédito es la misma cada mes.
- **Tasa:** se puede ingresar como EA, EM, NA o NM; la app la convierte para el cálculo de intereses. Ver [Glosario](Glosario).
- **Adicionales:** cobros que se suman a la cuota (por ejemplo, seguros).
- **Valores extra:** abonos extraordinarios a una cuota que reducen capital.
- **Periodo de gracia:** meses sin pago de cuota.

## Submódulos y páginas relacionadas
- [Créditos](Créditos) — módulo principal
- [Detalle de Créditos](Detalle-de-Creditos)
- [Formulario de Crédito](Formulario-de-Credito)
- [Amortización de Crédito](Amortizacion-de-Credito)
- [Adicionales de Crédito](Adicionales-de-Credito)
- [Valores Extra](Valores-Extra)
- [Periodo de Gracia](Periodo-de-Gracia)
- [Periodos de Créditos](Periodos-de-Creditos)
- [Glosario](Glosario)
