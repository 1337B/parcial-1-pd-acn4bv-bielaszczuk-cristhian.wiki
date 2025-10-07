## 5.1 Modelos principales

```ts
// domain/SpeedConfig.ts
export type SpeedConfig = {
  baseSpeedLimit: number;
  surface: 'asphalt' | 'gravel' | 'dirt';
  dayPeriod: 'day' | 'night';
  enableExternalWeather: true;
  defaultLocation: { lat: number; lon: number }; // requerido
};

// domain/Weather.ts
export type WeatherSnapshot = {
  tempC: number;
  precipitationMm: number;
  precipitationType: 'none' | 'rain' | 'snow';
  windKph: number;
  timeISO: string;
};
```
## 5.2 Motor de reglas (SpeedRule)

- **Surface:** asphalt x 1.0, gravel x 0.8, dirt x 0.7  
- **Day/Night:** day x 1.0, night x 0.9  
- **Precipitación:** none x 1.0, rain x 0.85, snow x 0.7  
- **Viento:** si `windKph > 40` -> x 0.9  
- **Redondeo:** al múltiplo de **5 km/h** más cercano.

**Fórmula general:**  
`max = round5(base x surface x day x precip x wind)`

---

## 5.3 Open-Meteo

**Endpoint**  
`/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,precipitation,weather_code,wind_speed_10m`

**WeatherMapper**  
Traduce `weather_code + precipitation + temperature` -> `precipitationType`.

- **Lluvia:** códigos 50-67, 80-82  
- **Nieve:** códigos 71-77, 85-86  
- **Si no:** none

---

## 5.4 Persistencia

- **SAFE_SPEED_CONFIG:** configuración Admin (incluye `defaultLocation`)  
- **SAFE_SPEED_HISTORY:** lista de cálculos realizados  
- **SAFE_SPEED_USERS:** usuarios de demo (auth local)
