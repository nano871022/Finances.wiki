# Periodos Pagados

## Objetivo
Mostrar el historial de períodos de facturación pagados/cerrados de una tarjeta de crédito.

## Ruta desde el inicio
Configuración (barra superior) > **Tarjetas de Crédito** > **Todos los Registros** > menú de un período > **Ver**, o desde **Compra Realizada** > botón calendario.

## Qué muestra
- **Agrupación por año** (`BoughtCreditCardPeriodDTO`).
- **Despliegue de meses** con fechas de inicio y fin, capital, interés y total.
- **Acciones:** **Ver** en un período para abrir las compras de ese corte.

## Acciones
- **Ver** → abrir `ListBoughtFragment` en el corte seleccionado.
