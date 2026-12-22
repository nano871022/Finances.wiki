# Carga automática de registros (SMS, correo e IA)

## Objetivo
Explicar cómo la aplicación crea compras y pagos automáticamente a partir de mensajes de texto, correos electrónicos y la inteligencia artificial, y cómo el usuario puede corregir o ajustar estos registros.

## Tres canales de carga automática

### 1. SMS (mensajes de texto)
- **Configuración:** `Configuración > Tarjetas de Crédito > SMS Tarjeta Crédito` (o `Pagados > SMS Pagos`).
- **Cómo funciona:**
  - Al abrir la app, si faltan permisos `READ_SMS`/`RECEIVE_SMS`, se solicita al usuario.
  - En tiempo real: cuando llega un SMS, la app compara el número emisor con las reglas configuradas; si coincide, aplica el patrón y crea la compra.
  - Por lotes: al recargar **Compra Realizada** o **Pagado**, si hay reglas activas, se leen los SMS de los últimos **días de lectura** configurados y se crean las compras coincidentes.
- **Tipo de registro:** el modelo (compra normal, avance o compra de cartera) lo define la regla configurada.
- **Cuotas:** las compras por SMS se registran con las cuotas configuradas para el tipo (generalmente 1 cuota); si se pactaron más, hay que editar la compra después.
- **Deduplicación:** si ya existe una compra con el mismo nombre, fecha y valor, no se vuelve a crear.
- **Prefijo:** las compras automáticas llevan **(SMS)** en el nombre.

### 2. Correo electrónico (Gmail)
- **Configuración:** `Configuración > Tarjetas de Crédito > Correo Electrónico TC` (o `Pagados > Correo Electrónico Pagos`).
- **Requisitos:** cuenta Google iniciada y **consentimiento de Gmail** (si falta, avisa y ofrece **Ir a Inicio de Sesión**).
- **Cómo funciona:**
  - La app consulta Gmail por remitente en los últimos **días de lectura** configurados.
  - Filtra por el **asunto** (patrón definido en la regla) y aplica el **patrón del mensaje** (cuerpo) para extraer nombre, valor y fecha.
  - Por cada coincidencia, crea la compra en la tarjeta configurada con el **tipo** definido en la regla.
- **Deduplicación:** no se duplica una compra con el mismo nombre, fecha y valor.
- **Prefijo:** las compras automáticas llevan **(EMAIL)** en el nombre.
- **Lectura manual:** desde el popup de configuración de compras, botón **Leer correo electrónico**.

### 3. IA (Inteligencia Artificial)
- **Configuración:** una configuración LLM activa (ver [LLM Conexión](LLM-Conexión)).
- **Ingreso con IA:** desde **Resumen** > botón **IA**, el usuario escribe una frase natural (p. ej., “compra de 70000 en tenis el día de ayer”).
  - La IA interpreta si es pago o compra, extrae cuenta, tarjeta, nombre, valor y fecha.
  - Si no se indica cuenta o tarjeta y hay solo una, se asigna automáticamente; si hay varias, conviene mencionarlas.
  - Las compras creadas por IA llevan el prefijo **(IA)**.
- **Generación de patrones con IA:** en los formularios de SMS y correo, cuando hay una configuración LLM activa aparece el botón **Generar con IA**:
  1. Se seleccionan una o varias muestras reales de mensajes/correos.
  2. Se elige el modelo de IA.
  3. Pulsar **Generar**: la IA devuelve la expresión regular (y en correo, los patrones de asunto y mensaje).
  4. El patrón se carga en el formulario para revisarlo y pulsar **Validar**.

## Deduplicación global
- Independientemente del canal (SMS, correo o IA), la app evita crear registros duplicados: mismo nombre, misma fecha de compra/pago y mismo valor → no se crea otro.

## ¿Cómo corregir un registro creado automáticamente?
1. Entrar a la compra o pago en la lista correspondiente.
2. Usar el menú **Editar** para modificar campos (nombre, valor, fecha, cuotas).
3. Si el patrón fue incorrecto, actualizar la regla en **Configuración** y volver a leer (SMS/correo) o reescribir la frase (IA).
4. Si el registro es erroneo, usar **Eliminar** del menú por ítem.

## Submódulos y páginas relacionadas
- [SMS de Pagos](SMS) y [SMS Tarjeta de Crédito](Sms-‐-Tarjeta-Crédito)
- [Correo de Pagos](Correo-Pagos) y [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito)
- [Ingreso con IA](Ingreso-con-IA)
- [LLM Conexión](LLM-Conexión)
- [Privacidad---Privacity.md](Privacidad---Privacity)
