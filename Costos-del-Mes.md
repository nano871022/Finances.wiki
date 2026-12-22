# Costos del Mes (Costos e Ingresos del Mes)

## Objetivo

Ver el consolidado mensual de **ingresos y egresos** del mes seleccionado: ingresos de cuentas, cuotas de créditos, cuotas de tarjetas de crédito y pagos de cuentas/efectivo, con el saldo resultante y el desglose por quincenas.

## Ruta desde el inicio

**Configuración (barra superior) > Costos del Mes**

## Qué muestra

- Selector de **Mes** y **Año** (rango de cinco años hacia atrás y adelante del año actual).
- Dos pestañas:
  - **Resumen Mensual**
  - **Desglose Quincenal**
- **Resumen Mensual:**
  - **Ingresos:** ingresos recurrentes de cuentas activas según su frecuencia, con el día del mes.
  - **Créditos:** cuota de cada crédito habilitado para el mes, con la fecha de pago.
  - **Tarjetas de Crédito:** cuota de cada tarjeta activa, con la fecha de pago (calculada a partir del día de corte).
  - **Pagos Cuenta / Efectivo:** pagos registrados en el mes por cuenta, agrupados por nombre.
  - **Total Entradas**, **Total Salidas** y **Saldo (Entradas − Salidas)**.
  - Color y mensaje del saldo:
    - Verde: “Recibes más de lo que pagas”.
    - Naranja: “Entradas iguales a salidas”.
    - Rojo: “Pagas más de lo que recibes”.
- **Desglose Quincenal:**
  - **Quincena 1 (1 al 14)** y **Quincena 2 (15 al fin del mes)**.
  - Las mismas secciones (Ingresos, Créditos, Tarjetas, Pagos) y su saldo por quincena.
- Si no hay movimientos: “No hay datos para este mes”.

## Acciones

- Cambiar mes y año para consultar otro período.
- Alternar entre **Resumen Mensual** y **Desglose Quincenal**.
- No crea ni edita registros; es una vista de consulta que se alimenta de los demás módulos.

## Notas

- Los ingresos **quincenales** aparecen dos veces en el mes (día 1 y último día) y se reparten en las dos quincenas.
- Las tarjetas de crédito se ubican en el mes según su fecha de pago derivada del día de corte.
- Los pagos y créditos se toman de [Pagos](Pagos), [Créditos](Créditos) y [Tarjeta de Crédito](Tarjeta-de-Crédito).
