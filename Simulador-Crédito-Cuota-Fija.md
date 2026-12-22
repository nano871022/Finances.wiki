# Simulador Crédito Cuota Fija

## Objetivo

Calcular cómo quedaría un crédito de **cuota fija** antes de tomarlo o para comparar escenarios: valor de la cuota, capital e intereses de la primera cuota, y la tabla de amortización mes a mes. Es una simulación: **no crea un crédito real** ni afecta el módulo de [Créditos](Créditos).

## Ruta desde el inicio

- **Menú lateral > Cuota del Crédito**.
- La tabla de amortización de una simulación se abre desde la misma pantalla con el botón **Tabla Amortización**, o desde **Menú lateral > Lista calculos almacenados** > menú de la simulación > **Tabla Amortización**.

## Qué muestra

- Formulario de cálculo.
- Al calcular:
  - **Capital** (capital de la primera cuota).
  - **Interés** (interés de la primera cuota).
  - **Valor de la Cuota**.
- La pantalla de tabla de amortización muestra:
  - Encabezado con **Valor Crédito**, **Meses** y **Tasa** (con su tipo).
  - Tabla con **Valor** (saldo pendiente), **Capital**, **Interés** y **Cuota**.
  - Separadores anuales con la suma de capital, interés y cuota.
  - Pie con **Total** y sumas de capital, intereses y cuota.

## Campos

| Campo | Descripción |
|-------|-------------|
| **Valor Crédito** | Monto a financiar (mayor que cero). |
| **Tasa Interés** | Tasa de interés en porcentaje (mayor que cero). |
| **Tipo Tasa Interés** | Efectivo Anual (EA), Efectivo Mensual (EM), Nominal Anual (NA) o Nominal Mensual (NM). |
| **Meses** | Plazo en meses (mayor que cero). |
| **Nombre** | Solo al guardar la simulación: nombre para identificarla. |

## Acciones

- **Calcular:** habilitado cuando el valor, la tasa y los meses son válidos; calcula y muestra los resultados.
- **Limpiar:** reinicia valor, tasa, meses y tipo de tasa.
- **Tabla Amortización:** disponible después de calcular; abre la tabla de la simulación actual.
- **Guardar:** disponible después de calcular; pide un **Nombre** y almacena la simulación para consultarla después en [Listado de Simuladores](Listado-Simuladores).

## Notas

- El cálculo usa cuota fija con interés sobre saldo pendiente.
- La simulación guardada no genera créditos, cuotas ni pagos en el módulo de Créditos.
- Para simular compras con tasa variable (por ejemplo, tarjeta de crédito), usar el [Simulador Cuota Variable](Simulador-Cuota-Variable).
