# Periodo de Gracia

## Objetivo
Registrar meses en los que no se paga cuota del crédito.

## Ruta desde el inicio
Detalle de un crédito > menú del crédito > **Periodo de Gracia**.

## Objetivo
Registrar meses en los que no se paga cuota del crédito.

## Campos
- **Periodos:** cantidad de meses de gracia (por defecto 1).
- **Mes Anterior / Mes Actual / Mes Siguiente:** radio para ubicar el inicio de la gracia (por defecto Mes Actual).
- **Fecha Inicio** y **Fecha Fin:** fechas del periodo.

## Acciones
- **Cancelar** y **Guardar**.
- **Efecto:** mientras el crédito está en gracia, en el detalle su cuota se muestra resaltada y el menú cambia: aparece **Eliminar Periodo de Gracia** y se ocultan **Periodo de Gracia** y **Eliminar**.

## Notas
- La Fecha Fin editada en el popup no se usa al guardar; el `endDate` persistido es `start.plusMonths(periods)`.
- Validación de fechas pendiente (`TODO`) y discrepancia entre fecha de fin mostrada y persistida.
