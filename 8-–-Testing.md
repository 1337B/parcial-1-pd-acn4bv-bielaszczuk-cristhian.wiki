## Unit
- **SpeedRule**
  - Surface: asphalt/gravel/dirt
  - Day/Night
  - Precipitación: none/rain/snow
  - Viento: ≤40 y >40
  - Redondeo a 5 km/h
- **WeatherMapper**
  - Mapear `weather_code` a `rain/snow/none`
  - Datos límite: precipitación casi 0, temperaturas ≤0

## Integración / Hooks
- **useWeather**
  - Éxito online → setea `data` y `loading=false`
  - Offline → `error='offline'` y `data` = último clima del historial
  - `refresh()` re-dispara fetch

## UI (manual)
- **Admin**
  - Validación de lat/lon y base
  - Guardado, revert y reset
- **Driver**
  - Empty state sin config
  - Offline banner y cálculo con último clima
  - Refresh agrega ítem al historial; Clear borra todo

## End-to-end (manual corto)
1. Login con admin → configurar base/superficie/día y coordenadas válidas → Save.
2. Logout, login driver → /home → /driver → Refresh → ver resultado y weather.
3. Desconectar red → Refresh → ver banner Offline y cálculo con último clima.
4. Ver History y Clear.
