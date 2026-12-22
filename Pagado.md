# Pagado — resumen mensual por cuenta

## Objetivo
Mostrar el resumen mensual de pagos realizados con una cuenta seleccionada: cantidad total, total de pagos, total de ingresos y diferencia (ingresos − pagos).

## Ruta desde el inicio
Menú lateral > **Pagado**.

## Qué muestra
- **Selector de Cuenta:** lista de cuentas activas.
- **Periodo actual:** mes y año.
- **Cantidad:** número total de pagos.
- **Total Pagos:** suma de todos los valores de pago.
- **Total Ingresos:** suma de ingresos asociados a la cuenta.
- **Ingresos − Pagos:** diferencia con color verde si es positivo y rojo si es cero o negativo.
- **Gráfico circular:** distribución de pagos por nombre de ítem.
- FABs flotantes:
  - 👁 Ver: abre Lista de Pagos del período.
  - 📅 Periodos: abre Periodos de la cuenta.
  - +: abre formulario de pago manual.

## Acciones
- FAB Ver → abrir Lista de Pagos.
- FAB Periodos → abrir listado de años/meses.
- FAB + → formulario de pago nuevo.
- Al recargar, si hay reglas SMS activas, leer SMS automático.
- Si no hay cuentas, la app solicita crear una antes de usar.

## Formulario de pago (manual)
Cuenta obligatoria, fecha por defecto hoy, nombre del ítem obligatorio, valor mayor que cero, casilla Recurrente.
- Guardar vuelve a la pantalla anterior.
- Los pagos creados por SMS/correo llevan prefijo **(SMS)** o **(EMAIL)**.

## Periodos
Lista expandible por años; cada año contiene meses con cantidad y valor. Desde aquí se puede **Ver** en un mes para abrir Lista de Pagos de ese mes.

## Verificación de pagos (mensual)
Barra superior en toolbar **Pagos** (Configuración): totales A Pagar y Pagado, lista de pagos del mes con casillas, Guardar para crear recurrentes y pulsación larga → Eliminar.

## Histórico de pagos (solo lectura)
Configuración > Pagados > Pagados: cantidad y Total Pagado por año y mes, lista expandible, solo consulta.

## Submódulos y páginas relacionadas
- [Lista de Pagos](Lista-de-Pagos)
- [Formulario de pago](Formulario-de-Pago)
- [Periodos](Periodos-de-Pagos)
- [Pagos (verificación)](Verificacion-de-Pagos)
- [Cuentas](Cuentas)
- [Ingresos](Ingresos)
- [SMS de Pagos](SMS)
- [Correo de Pagos](Correo-Pagos)
- [Proyecciones](Proyecciones)
