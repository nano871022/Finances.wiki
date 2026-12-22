# Mapa de Navegación

## Objetivo
Mostrar el árbol estructural completo de la navegación de la aplicación, indicando cómo se accede a cada pantalla desde el inicio (menú lateral y menú de configuración de la barra superior).

## Estructura de navegación

### Menú Lateral (icono de hamburguesa)

| Orden | Pantalla | ID del menú | Ruta desde inicio |
|-------|----------|-------------|-------------------|
| 1 | **Resumen** | `item_menu_side_recap` | Destino inicial de la app |
| 2 | **Cuota del Crédito** | `item_menu_side_simulatorCredit` | `credit` módulo > Simulador fijo |
| 3 | **Cuota del Crédito Variable** | `item_menu_side_quoteCreditVariable` | `CreditCardModule` > Simulador variable |
| 4 | **Lista calculos almacenados** | `item_menu_side_listsave` | `ListSimulatorFragment` (`:app`) |
| 5 | **Proyecciones** | `menu_projections` | `Proyecciones` módulo `paid` |
| 6 | **Pagado** | `menu_item_paids` | `PaidsFragment` módulo `paid` |
| 7 | **Creditos a Pagar** | `creditListFragment` | `CreditListFragment` módulo `credit` |
| 8 | **Compra Realizada** | `item_menu_side_boughtmade` | `ListCreditCardQuoteFragment` módulo `CreditCardModule` |
| 9 | **Declaración DIAN** | `item_menu_setting_dian` | `TaxDeclarationFragment` módulo `declaracion_renta_dian` |

### Menú de Configuración (barra superior)

#### Acciones Directas

| Pantalla | ID del menú | Ubicación |
|----------|-------------|-----------|
| **Pagos** | `item_menu_setting_check_payments` | Toolbar > Acciones directas |
| **Costos del Mes** | `item_menu_setting_monthly_costs` | Toolbar > Acciones directas |

#### Submenú "Tarjetas de Crédito" (grupo `settings_group_credit_card`, `menuCategory="secondary"`)

| Pantalla | ID del menú | Ruta |
|----------|-------------|------|
| **Tarjetas de Crédito** | `item_menu_setting_credit_card` | `ListCreditCard` |
| **Tasas Tarjeta Crédito** | `item_menu_setting_taxes` | `ListTaxCreditCardFragment` |
| **SMS Tarjeta Crédito** | `sms_list_credit_card` | `SmsListFragment` (lista SMS Tarjeta Crédito) |
| **Recurrente** | `recurrent_list_credit_card` | `RecurrentBoughtListFragment` |
| **Correo Electrónico TC** | `email_list_credit_card` | `EmailListFragment` |
| **Todos los Registros** | `item_menu_setting_all_bought_records` | `AllBoughtRecordsFragment` |

#### Submenú "Pagados" (grupo `settings_group_paids`, `secondary`)

| Pantalla | ID del menú | Ruta |
|----------|-------------|------|
| **Cuenta** | `item_menu_setting_account` | `AccountListFragment` (lista Cuentas) |
| **SMS Pagos** | `sms_list_paid` | `SmsListFragment` (módulo `paid`, lista SMS Pagos) |
| **Pagados** | `item_menu_setting_check_paids` | `PeriodCheckPaymentsFragment` |
| **Correo Electrónico Pagos** | `email_list_paid` | `EmailListPaidFragment` |

#### Submenú "Configuración" (grupo `settings_group_system`, `menuCategory="system"`)

| Pantalla | ID del menú | Ruta |
|----------|-------------|------|
| **LLM Conección** | `item_menu_setting_llm_connection` | `LLMConnectionSettingFragment` |
| **Configuraciones Aplicación** | `item_menu_setting_settings_application` | `SettingsApp` |
| **Cuenta Google** | `item_menu_setting_google_login` | `GDriveConnectFragment` |
| **Acerca de** | `item_menu_setting_about_it` | `AboutIt` |

### Árbol de navegación profunda

Desde **Resumen** (pantalla inicial):

```
Resumen
├── FAB + (pago en efectivo / tarjeta / avance)
├── FAB IA (ingreso con IA, requiere LLM configurado)
├── Menú lateral > Pagado
│   ├── Ver (lista de pagos)
│   ├── Periodos (años/meses)
│   └── + (nuevo pago)
├── Menú lateral > Proyecciones
│   ├── Listado de proyecciones
│   └── Formulario de proyección
├── Menú lateral > Créditos a Pagar
│   ├── Detalle de créditos
│   ├── Periodos de créditos
│   ├── Agregar crédito
│   └── Formulario de crédito
├── Menú lateral > Compra Realizada
│   ├── Ver compras del período
│   ├── Ver períodos pagados
│   ├── Agregar compra
│   ├── Agregar avance
│   └── Agregar compra de cartera
├── Menú lateral > Simuladores
│   ├── Cuota del Crédito (fijo)
│   ├── Cuota del Crédito Variable
│   └── Listado de simulaciones
├── Configuración (barra superior) > Pagos
│   └── Verificación del mes
├── Configuración (barra superior) > Costos del Mes
│   ├── Resumen mensual
│   └── Desglose quincenal
├── Configuración (barra superior) > Tarjetas de Crédito
│   ├── Tarjetas de Crédito
│   ├── Tasas Tarjeta Crédito
│   ├── SMS Tarjeta Crédito
│   ├── Correo Electrónico TC
│   ├── Recurrente
│   └── Todos los Registros
├── Configuración (barra superior) > Pagados
│   ├── Cuenta (lista de cuentas)
│   ├── SMS Pagos
│   ├── Pagados (histórico)
│   └── Correo Electrónico Pagos
├── Configuración (barra superior) > Configuración
│   ├── Configuraciones de Aplicación
│   ├── LLM Conexión e Ingreso con IA
│   ├── Cuenta Google, Backup y Restauración
│   └── Acerca de
└── Widget "Resumen de Pagos" (launcher)
```

### Detalle de flujos principales

1. **Para registrar un pago:**
   - Desde **Resumen** > **+** → elegir tipo (efectivo, tarjeta, avance)
   - O desde **Menú lateral > Pagado** > **+**
   - O desde **Configuración > Pagados** > lista de verificación

2. **Para configurar SMS automático:**
   - **Configuración > Tarjetas de Crédito > SMS Tarjeta Crédito**
   - O **Configuración > Pagados > SMS Pagos**

3. **Para usar IA en el Resumen:**
   - **Configuración > Configuración > LLM Conexión** (configurar proveedor y modelo)
   - **Resumen** > botón **IA** (escribir frase natural)
   - La IA interpreta y crea el registro correspondiente

4. **Para backup y sincronización:**
   - **Configuración (barra superior) > Cuenta Google**
   - Pestaña **Perfil** → switch **Sincronizar automática**
   - Pestaña **Sincronizar** → ver estado, último backup, tamaño
   - Pestaña **Base de Datos** → consultar tablas y totales

5. **Para declarar DIAN:**
   - **Menú lateral > Declaración DIAN**
   - La app muestra proyección del Formulario 210 del año actual
   - Alternar "Mostrar Cálculos" para ver/ocultar líneas con valor cero

### Niveles de acceso

- **Público (sin restricciones):** Resumen, Costos del Menú, Acerca de, Conceptos básicos, Glosario
- **Requiere login/perfil:** Cuenta Google (backup/restore), LLM Conexión (configurar API key)
- **Requiere permisos SMS:** Módulo Pagos (SMS de Pagos), Tarjeta de Crédito (SMS Tarjeta Crédito)
- **Requiere permisos Gmail:** Módulo Tarjeta de Crédito (Correo Tarjeta de Crédito), Módulo Pagos (Correo de Pagos)

### Enlaces rápidos por sección

| Sección | Página principal | Índice/hijas principales |
|---------|-----------------|-------------------------|
| **Pagos** | `Pagos.md` | `Pagado.md`, `Lista-de-Pagos.md`, `Formulario-de-Pago.md`, `Periodos-de-Pagos.md` |
| **Créditos** | `Créditos.md` | `Detalle-de-Creditos.md`, `Formulario-de-Credito.md`, `Amortizacion-de-Credito.md` |
| **Tarjeta de Crédito** | `Tarjeta-de-Crédito.md` | `Compras-del-Periodo.md`, `Formulario-de-Compra.md`, `Formulario-de-Avance.md` |
| **Simuladores** | `Simuladores.md` | `Simulador-Crédito-Cuota-Fija.md`, `Simulador-Cuota-Variable.md` |
| **Generales** | `Home.md` | `Resumen.md`, `Costos-del-Mes.md`, `Declaración-DIAN.md` |

### Notas de navegación

- El **menú lateral** (drawer) siempre comienza en `item_menu_side_recap` (Resumen).
- El **menú de configuración** (toolbar) permite acceso directo a acciones frecuentes (Pagos, Costos del Mes).
- Los grupos `CATEGORY_SECONDARY` en el menú de configuración no hacen `popUpTo` al inicio, apilan vistas.
- El **widget "Resumen de Pagos"** es independiente de la navegación interna; se agrega desde el launcher de Android.
- Todas las rutas en esta wiki se escriben como aparecen en la aplicación (nombres de strings visibles).
