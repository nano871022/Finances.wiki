# Tasas de Tarjeta de Crédito

## Objetivo

Configurar las **tasas de interés** por tarjeta y por mes/año para cada tipo de operación:

- **Tarjeta de Crédito** (compras normales).
- **Avances Tarjeta de Crédito**.
- **Compra Cartera**.

Las tasas se usan para calcular capital, intereses y cuota de las compras y para habilitar el registro de compras, avances y compras de cartera del período.

## Ruta desde el inicio

- **Lista de tasas:** Configuración (barra superior) > **Tarjetas de Crédito** > **Tasas Tarjeta Crédito**.
- **Crear tasa:** Lista de tasas > **+**.
- **Editar tasa:** Lista de tasas > menú de la tasa > **Editar**.
- También se llega desde **Compra Realizada** con el botón de ir a tasas cuando falta la tasa del período.

## Lista de tasas

- **Qué muestra:** tarjeta, tipo de tasa, mes/año y valor (y meses para avances cuando aplica).
- **Acciones:**
  - **+ Agregar Tasa:** abre el formulario.
  - Menú de cada tasa: **Editar**, **Activar**, **Desactivar**, **Duplicar** y **Eliminar** (con confirmación).

## Formulario de tasa

| Campo | Descripción |
|-------|-------------|
| **Tarjeta de Crédito** | Tarjeta a la que aplica la tasa. |
| **Tipo de Tasa** | Tarjeta de Crédito, Avance Tarjeta de Crédito o Compra Cartera. |
| **Año** | Año de vigencia. |
| **Mes** | Mes de vigencia. |
| **Tasa** | Valor de la tasa en porcentaje. |
| **Tipo de Tasa de Interés** | **EA** (Efectivo Anual), **EM** (Efectivo Mensual), **NA** (Nominal Anual) o **NM** (Nominal Mensual). |
| **Meses** | Plazo en meses (aplica para avances). |

- **Acción:** **Guardar** (crear o actualizar). Valida tarjeta, tipo, año, mes, tasa y tipo de tasa.

## Cómo se usan las tasas

- Para una compra se busca la tasa del **período** correspondiente a la tarjeta y al tipo de operación; si no existe la del período, se toma la del mes actual.
- La app convierte las tasas **EA**, **EM** y **NA** a **NM** para los cálculos de intereses.
- Si un tipo de operación no tiene tasa configurada en el período, la opción correspondiente (compra, avance o compra de cartera) no queda habilitada y la app avisa que falta la tasa.
- Una **tasa especial** configurada para la tarjeta (ver [Configuración de Tarjeta de Crédito](Tarjeta-de-Crédito-‐-Configuración)) puede reemplazar la tasa general en una compra concreta.

## Notas

- Las tasas son mensuales en su vigencia: se recomienda registrarlas todos los meses si el banco las actualiza.
- Para conocer los tipos de tasa, ver [Glosario](Glosario).
