<div align="center">

<img src="https://github.com/nano871022/Finances/blob/master/app/src/main/ic_Finanzas_bg-playstore.png" width="140"/>


# App Finanzas

</div>

Aplicación Android de **finanzas personales** para llevar el control de ingresos, pagos, créditos y tarjetas de crédito, simular escenarios y planear gastos futuros. Los datos se almacenan en el dispositivo y se pueden respaldar en la cuenta de Google del usuario.

> Aplicación de uso personal. Ver [Condiciones de uso](Condiciones---Conditional) y [Privacidad](Privacidad---Privacity).

## ¿Por dónde empiezo?

Al abrir la app se muestra la pantalla **[Resumen](Resumen)**, con los totales del mes y dos botones principales:

- **+**: crear un pago en efectivo, una compra con tarjeta o un avance.
- **IA**: registrar una compra o pago escribiendo una frase (requiere configurar un proveedor LLM).

Desde allí se navega de dos formas:

| Menú | Cómo se abre | Qué contiene |
|------|--------------|--------------|
| **Menú lateral** | Icono de hamburguesa | Resumen, simuladores, lista de cálculos guardados, Proyecciones, Pagado, Créditos a Pagar, Compra Realizada, Declaración DIAN, y ahora también: **[Pagado](Pagado)**, **[Lista de Pagos](Lista-de-Pagos)**, **[Periodos de Pagos](Periodos-de-Pagos)**, **[Verificación de pagos](Verificacion-de-Pagos)**, **[Histórico de pagos](Historico-de-Pagos)**, **[Créditos](Créditos)**, **[Detalle de Créditos](Detalle-de-Creditos)**, **[Formulario de Crédito](Formulario-de-Credito)**, **[Amortización de Crédito](Amortizacion-de-Credito)**, **[Adicionales de Crédito](Adicionales-de-Credito)**, **[Valores Extra](Valores-Extra)**, **[Periodo de Gracia](Periodo-de-Gracia)**, **[Periodos de Créditos](Periodos-de-Creditos)**, **[Tarjeta de Crédito](Tarjeta-de-Crédito)**, **[Compras del período](Compras-del-Periodo)**, **[Formulario de compra](Formulario-de-Compra)**, **[Formulario de avance](Formulario-de-Avance)**, **[Formulario de compra de cartera](Formulario-de-Compra-de-Cartera)**, **[Periodos pagados](Periodos-Pagados)**, **[Compras recurrentes](Compras-Recurrentes)**, **[Todos los registros](Todos-los-Registros)**, **[Configuraciones adicionales](Configuraciones-adicionales-Tarjeta)**, **[Primeros pasos](Primeros-Pasos)**, **[Carga automática](Carga-Automatica)**, **[Preguntas frecuentes](Preguntas-Frecuentes)** |
| **Menú de configuración** | Barra superior (icono de opciones) | Pagos (verificación), Costos del Mes, y los grupos **Tarjetas de Crédito**, **Pagados**, **Configuración** y **Acerca de** |

En cada página de esta wiki se indica la **ruta exacta** desde el inicio.

## Módulos

### [Pagos](Pagos)
Pagos realizados con tarjeta débito, efectivo, QR, PSE o débitos automáticos.
Incluye [Pagado](Pagado), [Cuentas](Cuentas), [Ingresos](Ingresos), [SMS de Pagos](SMS), [Correo de Pagos](Correo-Pagos) y [Proyecciones](Proyecciones).

### [Créditos](Créditos)
Créditos reales de cuota fija: resumen, detalle, cuotas, tabla de amortización, adicionales, valores extra y períodos de gracia.

### [Tarjeta de Crédito](Tarjeta-de-Crédito)
Compras normales, avances de efectivo y compras de cartera. Incluye [configuración de tarjetas](Configuraciones-adicionales-Tarjeta), [Tasas](Tasas), [SMS Tarjeta de Crédito](Sms-‐-Tarjeta-Crédito), [Correo Tarjeta de Crédito](Correo-Tarjeta-de-Crédito), compras recurrentes y todos los registros.

### [Simuladores](Simuladores)
Cálculos de cuota fija y cuota variable sin afectar los datos reales:
[Cuota Fija](Simulador-Crédito-Cuota-Fija), [Cuota Variable](Simulador-Cuota-Variable) y [Listado de Simuladores](Listado-Simuladores).

### Herramientas generales
- [Resumen](Resumen) — pantalla inicial y widget «Resumen de Pagos».
- [Costos del Mes](Costos-del-Mes) — ingresos y egresos del mes con desglose quincenal.
- [Declaración DIAN](Declaración-DIAN) — proyección de la declaración de renta.
- [Configuración](Configuración) — [Configuraciones de Aplicación](Configuraciones-de-Aplicación), [LLM Conexión e Ingreso con IA](LLM-Conexión), [Cuenta Google, Backup y Restauración](Backup-Y-Restauración), [Acerca de](Acerca-de) y permisos.
- [Primeros pasos](Primeros-Pasos) — guía de ingreso inicial.
- [Carga automática](Carga-Automatica) — SMS, correo e IA.
- [Preguntas frecuentes](Preguntas-Frecuentes).

### Conceptos y ayuda
- [Conceptos básicos](Basicos)
- [Glosario](Glosario)
- [Lista de Desarrollos](Lista-Desarrollos)
- [Condiciones de uso](Condiciones---Conditional)
- [Privacidad](Privacidad---Privacity)

## Permisos que solicita la app

- **SMS:** para leer y recibir mensajes que coincidan con las reglas configuradas y cargar pagos o compras automáticamente.
- **Google Drive:** para backup, restauración y sincronización automática.
- **Gmail (solo lectura):** para las reglas de lectura de correo.
- **Internet:** para Google Drive, Gmail y la conexión LLM.

## Notas sobre esta wiki

- La documentación se basa en el código actual de la rama `feature/credit-fix-recap` del repositorio `nano871022/finances`.
- Los nombres de menús y pantallas se mantienen tal como aparecen en la aplicación.
- Las capturas de versiones anteriores se conservan cuando siguen siendo útiles; algunas pantallas pueden verse algo distintas según la versión instalada.
- Las páginas con U+2010 `‐` en el nombre se conservaron para no romper enlaces externos: `Sms-‐-Tarjeta-Crédito.md`, `Tarjeta-de-Crédito-‐-Configuración.md`.
