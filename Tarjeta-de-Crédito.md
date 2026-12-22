# Módulo de Tarjeta de Crédito

## Objetivo

Registrar y controlar las **compras realizadas con tarjeta de crédito**: compras normales (a 1 o varias cuotas, recurrentes), avances de efectivo y compras de cartera. El módulo calcula capital, intereses y cuota con **cuota variable y tasa variable**, muestra el resumen del período de corte, la tabla de amortización y permite cargar compras automáticamente desde **SMS**, **correo electrónico** o **IA**.

Antes de usar el módulo se deben configurar:

1. La **tarjeta de crédito** (día de corte, máximo de cuotas, valor de alerta).
2. Las **tasas de interés** del mes para tarjeta, avances y compra de cartera.

Si falta alguna, la app avisa y ofrece ir a configurarla.

## Ruta desde el inicio

**Menú lateral > Compra Realizada** abre el resumen mensual de la tarjeta.

| Pantalla | Ruta |
|----------|------|
| Compra Realizada (resumen mensual) | Menú lateral > **Compra Realizada** |
| Compras del período | Menú lateral > **Compra Realizada** > botón ver (compras pagadas) |
| Períodos pagados | Menú lateral > **Compra Realizada** > botón calendario |
| Agregar compra | Menú lateral > **Compra Realizada** > **+** > Agregar compra |
| Agregar avance | Menú lateral > **Compra Realizada** > **+** > Agregar avance |
| Agregar compra de cartera | Menú lateral > **Compra Realizada** > **+** > Agregar compra de cartera |
| Tarjetas de crédito | Configuración (barra superior) > **Tarjetas de Crédito** > **Tarjetas de Crédito** |
| Configuraciones de compras | Configuración > **Tarjetas de Crédito** > **Tarjetas de Crédito** > menú de la tarjeta > **Configuraciones** |
| Tasas de tarjeta | Configuración > **Tarjetas de Crédito** > **Tasas Tarjeta Crédito** |
| SMS Tarjeta de Crédito | Configuración > **Tarjetas de Crédito** > **SMS Tarjeta Crédito** |
| Compras recurrentes | Configuración > **Tarjetas de Crédito** > **Recurrente** |
| Correo Tarjeta de Crédito | Configuración > **Tarjetas de Crédito** > **Correo Electrónico TC** |
| Todos los registros | Configuración > **Tarjetas de Crédito** > **Todos los Registros** |
| Simulador cuota variable | Menú lateral > **Cuota del Crédito Variable** (ver [Simulador Cuota Variable](Simulador-Cuota-Variable)) |

## Pantallas del módulo

### Compra Realizada — resumen mensual de la tarjeta

- **Ruta:** Menú lateral > **Compra Realizada**.
- **Qué muestra:**
  - Selector de **tarjeta de crédito**.
  - **Día de corte** y días restantes para la fecha de corte.
  - Resumen del período actual: total, capital, intereses, valor de alerta, compras a cuotas, compras a 1 cuota y límite.
  - Resumen del mes anterior: último mes pagado, total, capital sin cuotas, capital a cuotas e intereses.
  - Gráficos de compras y lista de compras del período.
- **Acciones (botones flotantes):**
  - Ver compras del período.
  - Ver períodos pagados.
  - Agregar compra.
  - Agregar avance.
  - Agregar compra de cartera.
  - Ir a tasas (si falta la configuración de tasas del período).
- **Carga automática:** al recargar, si hay reglas de SMS activas, lee los SMS de los últimos días configurados y crea las compras coincidentes.
- **Si la tarjeta no existe:** la app solicita crearla. **Si no hay tasas del período:** avisa y permite ir a configurarlas.

### Compras del período (lista de compras)

- **Ruta:** Menú lateral > **Compra Realizada** > botón ver compras; o desde Períodos pagados > Ver.
- **Qué muestra:**
  - Barra de búsqueda para filtrar compras.
  - Compras agrupadas por **año → mes**, con totales por año y mes.
  - Cada compra muestra: etiqueta, día, nombre, cuotas pagadas / total, tasa, capital, interés, cuota y pendiente por pagar. El color del borde indica el tipo o estado: recurrente, con configuración especial, compra de cartera, avance o compra a varias cuotas.
  - Acceso al menú de configuración de compras (icono de ajustes).
- **Acciones por compra:**
  - **Editar:** abre el formulario correspondiente (compra, avance o compra de cartera).
  - **Amortización:** abre la tabla de amortización de la compra.
  - **Diferir cuotas (Diferir el Capital Restante):** recalcula el capital pendiente para un nuevo número de cuotas.
  - **Cambiar cuotas:** modifica el número de cuotas cuando aplica.
  - **Actualizar valor:** en compras recurrentes, cambia el valor de la compra.
  - **Finalizar:** termina una compra recurrente o un pago.
  - **Copiar:** duplica la compra.
  - **Restaurar:** recupera una compra eliminada o finalizada cuando está disponible.
  - **Eliminar:** confirma y borra la compra.
  - La disponibilidad de cada opción depende del tipo de compra y de su estado (recurrente, finalizada, etc.).
- **Configuración de compras (popup):**
  - **Simulador:** permite simular cambios de cuotas sin afectar los registros; los cambios quedan en memoria y se descartan al cerrar.
  - **Días de lectura SMS** y **Días de lectura correo** (si hay reglas activas).
  - **Leer correo electrónico:** valida el permiso de Gmail y lee los correos de los últimos días para crear compras. Si Gmail requiere autorización, muestra el diálogo de consentimiento.

### Formulario de compra normal

- **Ruta:** Compra Realizada > **+** > Agregar compra; o Compras del período > **+**; o menú de una compra > **Editar**.
- **Campos:**

| Campo | Descripción |
|-------|-------------|
| **Tarjeta de crédito** | Tarjeta con la que se hizo la compra. |
| **Fecha de compra** | Fecha de la transacción. |
| **Nombre del producto** | Nombre o descripción de la compra. |
| **Valor** | Valor de la compra. |
| **Cuotas (meses)** | Número de cuotas (entero mayor que cero). |
| **Etiqueta** | Opcional; permite crear o eliminar etiquetas. |
| **Configuración** | Opcional; configuración especial o rediferir asociada a la compra. |
| **Recurrente** | Marca la compra como recurrente (se repite cada mes). |
| **Tasa** | Tasa de interés del período y tipo de tasa (se toma de las tasas configuradas). |
| **Capital**, **Interés**, **Cuota** | Valores calculados de solo lectura. |

- **Acciones:** **Limpiar**, **Guardar**, **Guardar y volver**; en edición, **Actualizar**.
- Al calcular, la app muestra el valor a capital, a intereses y la cuota de la compra.
- Si no hay tasa configurada para el mes/año, avisa y vuelve a la pantalla anterior.

### Formulario de avance de efectivo

- **Ruta:** Compra Realizada > **+** > Agregar avance; o menú de un avance > **Editar**.
- **Campos:** tarjeta, fecha, nombre del producto (se autocompleta como “Avance”), valor, cuotas, tasa y valores calculados (capital, interés, cuota).
- No permite recurrencia, etiquetas ni configuración especial.
- Usa la tasa configurada para **Avances Tarjeta de Crédito**.
- **Acciones:** Limpiar, Guardar, Guardar y volver / Actualizar.

### Formulario de compra de cartera

- **Ruta:** Compra Realizada > **+** > Agregar compra de cartera; o menú de una compra de cartera > **Editar**.
- **Campos:** tarjeta, fecha, nombre (se autocompleta como “Compra de Cartera”), valor, cuotas, tasa y valores calculados.
- No permite recurrencia, etiquetas ni configuración especial.
- Usa la tasa configurada para **Compra Cartera**.
- **Acciones:** Limpiar, Guardar, Guardar y volver / Actualizar.

### Períodos pagados

- **Ruta:** Menú lateral > **Compra Realizada** > botón calendario.
- **Qué muestra:** períodos de facturación agrupados por año; al expandir se ven los meses con fechas de inicio y fin, capital, interés y total.
- **Acciones:** **Ver** en un período para abrir las compras de ese corte.

### Tabla de amortización de una compra o simulación

- **Ruta:** Compras del período > menú de la compra > **Amortización**; o desde el [Simulador Cuota Variable](Simulador-Cuota-Variable).
- **Qué muestra:**
  - Cabecera con valor del crédito, meses, tasa (con tipo) y capital.
  - Tabla con columnas: **Valor** (saldo amortizado), **Capital**, **Interés** y **Cuota**.
  - Separadores anuales cada 12 cuotas con totales; pie con totales generales.

### Compras recurrentes

- **Ruta:** Configuración (barra superior) > **Tarjetas de Crédito** > **Recurrente**.
- **Qué muestra:**
  - Selector de tarjeta.
  - **Total Recurrentes Activas**.
  - Filtro **Todos / Activos / Inactivos**.
  - Listado de compras recurrentes ordenado por fecha de compra.
- **Acciones por compra:** **Editar**, **Alterar**, **Activar**, **Desactivar**, **Copiar**, **Eliminar**.

### Todos los Registros

- **Ruta:** Configuración (barra superior) > **Tarjetas de Crédito** > **Todos los Registros**.
- **Qué muestra:**
  - Selector de tarjeta.
  - Buscador por nombre o tarjeta.
  - Interruptor para mostrar solo registros restaurables.
  - Total de registros, valor original y valor pendiente.
- **Acciones:** **Restaurar** registros eliminados o finalizados.

## Carga automática de compras

### SMS Tarjeta de Crédito

- **Ruta:** Configuración > **Tarjetas de Crédito** > **SMS Tarjeta Crédito**.
- Configura tarjeta, tipo de compra (tarjeta, avance o cartera), número emisor, expresión regular y días de lectura. Ver detalle en [SMS Tarjeta de Crédito](Sms-‐-Tarjeta-Crédito).
- Las compras creadas por SMS llevan el prefijo **(SMS)** en el nombre y usan la última tasa configurada para el tipo de compra.

### Correo Tarjeta de Crédito

- **Ruta:** Configuración > **Tarjetas de Crédito** > **Correo Electrónico TC**.
- Configura tarjeta, tipo de compra, remitente, patrones de asunto y mensaje, días de lectura y autorización de Gmail. Ver detalle en [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito).
- Las compras creadas por correo llevan el prefijo **(EMAIL)**.

### IA

- Con la conexión LLM configurada (ver [LLM Conexión](LLM-Conexión)), los formularios de SMS y correo pueden **generar los patrones con IA** a partir de ejemplos reales.
- Desde [Resumen](Resumen) se pueden registrar transacciones escribiendo una frase en lenguaje natural (por ejemplo, una compra); las compras creadas por este medio llevan el prefijo **(IA)**.

## Notas

- Las compras con tarjeta usan **cuota variable y tasa variable**.
- Las compras automáticas se deduplican por nombre, fecha y valor.
- Para que una compra pueda crearse deben existir tasas configuradas para el tipo correspondiente (tarjeta, avance o compra de cartera) en el período.
- La **fecha de corte** de la tarjeta determina a qué período pertenece cada compra.
- El simulador de cuota variable es independiente de las compras reales. Ver [Simuladores](Simuladores).
