# Simulador Cuota Variable

## Objetivo

Simular un crédito o compra de **cuota variable** (interés sobre el capital pendiente, como ocurre en las compras con tarjeta de crédito) para conocer la cuota, el capital y los intereses de la primera cuota, y ver la tabla de amortización. Es una simulación: **no crea compras ni créditos reales**.

## Ruta desde el inicio

- **Menú lateral > Cuota del Crédito Variable**.
- La tabla de amortización se abre desde la misma pantalla con el botón de amortización, o desde **Menú lateral > Lista calculos almacenados** > menú de la simulación > **Amortización**.

## Qué muestra

- Formulario de simulación.
- Valores de la **primera cuota**: **Capital**, **Interés** y **Valor de la Cuota**.
- Tabla de amortización:
  - Cabecera con valor del crédito, meses, tasa (con su tipo) y capital.
  - Columnas: **Valor** (saldo amortizado), **Capital**, **Interés** y **Cuota**.
  - Separadores anuales cada 12 cuotas y totales al pie.
- Lista de simulaciones guardadas con nombre, meses, tasa, valor del crédito y cuota.

## Campos

| Campo | Descripción |
|-------|-------------|
| **Nombre** | Nombre de la simulación. |
| **Valor del Crédito** | Monto a simular. |
| **Tasa** | Tasa de interés en porcentaje. |
| **Tipo de Tasa** | EA (Efectivo Anual), EM (Efectivo Mensual), NA (Nominal Anual) o NM (Nominal Mensual). |
| **Meses** | Plazo en meses. |

## Acciones

- **Calcular:** calcula capital, interés y cuota de la primera cuota.
- **Ver Amortización:** abre la tabla de amortización de la simulación.
- **Guardar:** abre un diálogo para poner nombre y guardar la simulación.
- **Limpiar:** reinicia el formulario.
- En la lista de simulaciones guardadas: menú con **Amortización** y **Eliminar**.

## Notas

- La tabla de amortización se muestra con el mismo formato que la de las compras reales.
- Las simulaciones se guardan aparte y se consultan en [Listado de Simuladores](Listado-Simuladores).
- Para cuota fija, ver [Simulador Crédito Cuota Fija](Simulador-Crédito-Cuota-Fija).
