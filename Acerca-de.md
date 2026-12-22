# Acerca de

## Objetivo
Mostrar información de la aplicación: versión, descripción, sitio web y otras aplicaciones del desarrollador.

## Ruta desde el inicio
Toolbar (barra superior) > **Acerca de** (icono o menú **Acerca de**).

## Qué muestra
Composable `About(versionDetail = BuildConfig.VERSION_NAME, applicationId = BuildConfig.APPLICATION_ID)`:
- **Logo y nombre:** `finanzaspersonales` (logo de la app).
- **Texto:** `fiances` (descripción que aparece en la app).
- **Versión:** `VERSION_NAME` (ej. “2.0.1”).
- **Copyright:** © 2022 Developer.
- **Sitio web:** botón **Website** que abre `url_website_finances` en el navegador predeterminado.
- **Sección AppBrothers:** otras aplicaciones del mismo desarrollador (determinada por `KindApp` por `applicationId`).
- **Copyright y marca:** información legal al pie.

## Acciones
- **Website:** abre el sitio web oficial en el navegador (`Intent.ACTION_VIEW`).
- No tiene edición ni configuración; es solo lectura/informativa.

## Submódulos y páginas relacionadas
- [Configuración](Configuración) — índice de ajustes de la app.
