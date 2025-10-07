# 2 – Arquitectura y módulos

## Stack
- **TypeScript + Next.js (App Router)**
- **Tailwind CSS** (tema oscuro)
- **Open-Meteo** (HTTP + JSON)
- **localStorage** (wrapper `safeStorage`)

## Estructura del proyecto (resumen)
src/

├─ app/ (Next.js routes: /login, /register, /home, /admin, /driver)

├─ components/

│ ├─ ui/ (AppHeader, BackButton, Skeletons, EmptyState)

│ └─ auth/ProtectedRoute.tsx

├─ contexts/ AuthContext.tsx

├─ domain/ (Road.ts, Weather.ts, SpeedConfig.ts, SpeedRule.ts, index.ts)

├─ hooks/ useWeather.ts

├─ lib/

│ ├─ storage/ safeStorage.ts

│ ├─ mappers/ (surface/dayPeriod/precipitation labels & factors)

│ └─ math/ roundToNearest.ts

└─ services/weather/ (openMeteoClient.ts, WeatherMapper.ts)


## Módulos clave
- **UI (app + components)**  
  Rutas y presentación; Driver es **read-only**. `ProtectedRoute` aplica guardas por rol.
- **contexts/AuthContext**  
  Autenticación local (demo): persiste usuario en `localStorage`, seedea admin por defecto.
- **domain**  
  Modelos/enums (`Surface`, `DayPeriod`, `WeatherSnapshot`, `SpeedConfig`) y clase **`SpeedRule`**.
- **hooks/useWeather**  
  Llama Open-Meteo, maneja **offline** (usa último clima del historial) y expone `refresh()`.
- **services/weather**  
  `OpenMeteoClient` (fetch + manejo de errores) y `WeatherMapper` (API → dominio).
- **lib**  
  `safeStorage` (get/set/remove tipados), `mappers` de factores, util `roundToNearest`.

## Flujo de alto nivel (Driver)
`/driver` (Refresh) → lee `SpeedConfig` → `useWeather(defaultLocation)` → `SpeedRule.compute()` → render (gauge + factores) → **append** a `SAFE_SPEED_HISTORY`.
