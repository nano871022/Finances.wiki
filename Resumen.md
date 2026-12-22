# Resumen (pantalla inicial)

## Objetivo

Es el tablero principal de la aplicación y la **pantalla que se abre al iniciar**. Muestra de un vistazo los totales del mes (ingresos, pagos, créditos y tarjeta de crédito), el avance de las proyecciones y accesos rápidos para registrar movimientos, incluido el registro con IA.

## Ruta desde el inicio

- Es el **destino inicial** de la app.
- También se llega desde el **menú lateral > Resumen**.

## Qué muestra

La información se presenta en un carrusel de tarjetas deslizables:

1. **Resumen**
   - **Total Ingresos**.
   - **Total Pagos** = pagos + créditos + tarjeta de crédito.
   - **Ingresos − Pagos** (en color primario si es positivo y en rojo si es cero o negativo).
2. **Proyecciones**
   - **Valor Total Ahorrado**.
   - **Valor Ahorrado Cercano** (próxima meta).
3. **Pagos Efectivo y Créditos**
   - **Total Pagado**, **Total Créditos** y su suma.
   - **Ingresos − Pagos** considerando pagos y créditos (sin tarjeta de crédito).
4. **Tarjetas de Crédito**
   - **Total Créditos** (cuota total de tarjetas).
   - **Valor alerta cuota** configurado y **Límite** (alerta − total); en rojo si se supera el límite.

Además muestra un **gráfico circular** con la distribución entre Ingresos, Pagos, Créditos y Tarjeta de Crédito.

## Acciones

- **+ (agregar):** abre el asistente de creación rápida. Permite:
  - **Pagos con Tarjeta débito o Efectivo:** abre el formulario de pago del módulo [Pagos](Pagos).
  - **Pagos con Tarjeta Crédito:** permite elegir **Agregar Compra** o **Agregar Avance** y, si hay varias tarjetas, seleccionar la tarjeta. Lleva a los formularios de [Tarjeta de Crédito](Tarjeta-de-Crédito).
  - Si no hay cuentas ni tarjetas, la opción no se muestra.
- **IA (Ingreso con IA):** visible solo cuando hay una configuración LLM activa. Abre un diálogo para escribir una compra o pago en lenguaje natural; la IA interpreta el texto y crea el registro correspondiente (compra o pago). Ver [LLM Conexión](LLM-Conexión).

## Widget «Resumen de Pagos»

- **Dónde:** se agrega desde el launcher de Android como widget de pantalla de inicio.
- **Qué muestra:** título **A Pagar**, filas de **Pagos**, **Créditos** y **Tarjeta de Crédito**, y el **Total** de los tres conceptos. El formato se adapta al tamaño del widget (valores abreviados en K/M en tamaños pequeños).
- **Actualización:** el sistema lo actualiza periódicamente; es solo informativo.

## Notas

- Los valores corresponden al mes en curso.
- Los totales de pagos provienen del módulo [Pagos](Pagos), los de créditos de [Créditos](Créditos) y los de tarjetas de [Tarjeta de Crédito](Tarjeta-de-Crédito).
- Para el detalle mensual consolidado con quincenas, ver [Costos del Mes](Costos-del-Mes).
