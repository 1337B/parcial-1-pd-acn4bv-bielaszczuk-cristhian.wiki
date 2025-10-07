# 1 – Overview

FleetSafety calcula una **velocidad máxima segura** para cada contexto de conducción integrando reglas configurables y clima en tiempo real. El foco es **simplicidad para el driver** (vista de solo lectura) y **control para el admin** (configuración centralizada).

## Navegación de la Wiki
- [[2 – Arquitectura y módulos]]
- [[3 – Informe de pantallas]]
- [[4 – Accesos y roles (auth)]]
- [[5 – Datos y reglas]]
- [[6 – Accesibilidad y UX]]
- [[7 – Convenciones de commits y ramas]]
- [[8 – Testing]]

## Objetivos
- Proveer una **recomendación explicable** de velocidad segura.
- Centralizar parámetros en **Admin** (base, superficie, día/noche y **ubicación por defecto**).
- Integrar **Open-Meteo** con soporte **offline** (fallback al último clima conocido).

## Alcance actual (MVP web)
- **Driver Dashboard** (solo lectura) con botón **Refresh**.
- **Admin Settings** con validación y persistencia en `localStorage`.
- **Login/Register** locales de demo con roles `admin` y `driver`.
- **Historial** de cálculos.
