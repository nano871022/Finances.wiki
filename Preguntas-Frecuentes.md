# Preguntas frecuentes

## Pago/SMS: “No me llegan los SMS automáticos”
- ¿Los permisos SMS están concedidos? Al abrir la app aparece el diálogo “Permiso de SMS requerido”; pulse **Aceptar**.
- ¿Hay reglas SMS configuradas? Ir a **Configuración > Tarjetas de Crédito > SMS Tarjeta Crédito** o **Pagados > SMS Pagos**.
- ¿Las tasas están configuradas? Las compras automáticas necesitan tasa para el tipo (tarjeta, avance o cartera).
- ¿El día de corte de la tarjeta coincide con el período del SMS? El corte determina a qué período pertenece cada compra.

## Gmail: “No lee mis correos automáticos”
- ¿Hay sesión de Google iniciada? Ir a **Cuenta Google > Perfil**.
- ¿Está concedido el permiso de **Leer Correos Electrónicos**? En la misma pantalla, si falta, pulse **Garantizar permisos**.
- ¿Falta el consentimiento? Pulse **Ir a Inicio de Sesión** y acepte el diálogo de Gmail.
- ¿Los días de lectura son suficientes? Ajuste el número en la regla.

## IA: “El botón IA no aparece o no funciona”
- ¿Hay una configuración LLM activa? Ir a **Configuración > Configuración > LLM Conexión**.
- ¿La API Key es válida y los modelos se cargaron? Escribir la clave y esperar a que aparezca la lista.
- ¿El modelo tiene suficiente “cuota”? Algunos modelos gratuitos tienen límites diarios.
- ¿El texto está lo suficientemente descriptivo? Pruebe con frases como “compra de X en Y el día de ayer”.

## Cuentas y respaldo: “Cambié de teléfono y perdí mis datos”
- ¿Hizo un **backup** antes? Ir a **Cuenta Google > Perfil > Backup** y confirmar que subió a Drive.
- ¿El nuevo dispositivo está configurado como **Esclavo**? En la misma pantalla, activar sincronización y restaurar desde el backup.
- ¿Usó la misma cuenta Google? El backup está asociado a la cuenta y la carpeta privada de la app.

## Configuración de tarjeta: “No me deja guardar el día de corte”
- El día de corte debe ser entre 1 y 31; valores fuera de rango son inválidos.
- Si la tarjeta ya tiene compras, cambiar el corte afecta a períodos futuros; los pasados se mantienen.

## Tablas de amortización: “Por qué las columnas cambian de posición”
- El ancho de la pantalla determina modo compacto vs amplio.
- En modo compacto (pantallas pequeñas o landscape), se ocultan **Capital** (en tarjetas y simulaciones variable) o **Cuota** (en algunas vistas).

## Backup y restauración: “Restauró y se borraron los datos nuevos”
- La restauración **reemplaza** los datos locales con los del backup de Drive.
- Si quiere conservar los datos nuevos, hágalo un **backup manual** antes de restaurar, o asegúrese de que el rol sea **Maestro** y los datos nuevos ya fueron respaldados.

## Compra recurrente: “No sé si mi compra se repetirá el próximo mes”
- En el menú de la compra, verifique el estado **Recurrente** (casilla activada).
- Si ya no quiere que se repita, use **Finalizar** en el mismo menú; dejará de generarse en los meses siguientes.

## Otras dudas
- Si tiene más preguntas, revise la sección **Ayuda** de cada módulo o consulte la **[Lista de Desarrollos](Lista-Desarrollos)** para ver qué funcionalidades están en desarrollo.
