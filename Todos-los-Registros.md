# Todos los Registros

## Objetivo
Consultar todos los registros históricos de compras y restaurar compras eliminadas o finalizadas.

## Ruta desde el inicio
Configuración (barra superior) > **Tarjetas de Crédito** > **Todos los Registros**.

## Qué muestra
- **Selector de tarjeta** (`banksList`/`selectedBank`).
- **Buscador** por producto o tarjeta (`searchQuery`).
- **Interruptor:** "Solo restaurables" (`showOnlyRestorable`).
- **Lista filtrada** por tarjeta, texto y restaurabilidad (`restorable`), con total de registros (`total_records`), valor original (`original_value`) y valor pendiente (`pending_value`).

## Acciones
- **Restaurar** (`cio_restore` / R.string.restore) por ítem: recupera una compra eliminada o finalizada.
