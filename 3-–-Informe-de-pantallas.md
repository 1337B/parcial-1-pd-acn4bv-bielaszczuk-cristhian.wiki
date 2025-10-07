# 3 – Informe de pantallas

## MOCKS SCREENS
> Mock:
<img width="706" height="1600" alt="AdminABM" src="https://github.com/user-attachments/assets/21f47387-980e-45e1-a9ea-59e026f140eb" />
<img width="681" height="1600" alt="AdminSpeed" src="https://github.com/user-attachments/assets/eee06aa1-4adf-4b58-b6ff-bf5d83d71b49" />
<img width="706" height="1600" alt="DriverDashb" src="https://github.com/user-attachments/assets/9776b9d0-0644-494f-8f01-3f6d43c79a93" />
<img width="706" height="1600" alt="Login" src="https://github.com/user-attachments/assets/ed0796e7-0cd7-4ab6-a478-fd2c48036118" />
<img width="706" height="1600" alt="MainDash" src="https://github.com/user-attachments/assets/ea0d2211-5aa5-46ba-80e3-8135767c8c11" />


## DEV SCREENS
> Dev: 
<img width="642" height="1730" alt="admin" src="https://github.com/user-attachments/assets/5823afeb-12ca-4e3b-80b7-a057132f7290" />
<img width="642" height="2059" alt="driverd" src="https://github.com/user-attachments/assets/66adc0b4-517d-4f14-970b-710f61bede70" />
<img width="642" height="1364" alt="logind" src="https://github.com/user-attachments/assets/6744ac38-9659-49e0-8d62-43c847c0af60" />
<img width="642" height="1276" alt="maind" src="https://github.com/user-attachments/assets/a54ef181-b29d-4590-aec6-6934cc7cd542" />
<img width="642" height="1364" alt="registerd" src="https://github.com/user-attachments/assets/e1931190-9ae5-4859-8dc2-4fd21654514b" />

---


## 3.1 Home (/home)
**Objetivo:** elegir tablero según rol.  
**Componentes:** tarjetas “Driver Dashboard” y (si es admin) “Admin Settings”.  
**Acciones:** navegación; botón Back en header vuelve a `/home`.

## 3.2 Admin Settings (/admin)
**Objetivo:** definir parámetros globales.
- **Base Speed (km/h)**
- **Road Surface:** Asphalt / Gravel / Dirt
- **Day Period:** Day / Night
- **Default Location:** `lat` / `lon` (**obligatorio**)
- **External Weather:** siempre **Enabled (forzado)**

**Validaciones**
- Base `[1..200]`
- Lat `[-90..90]`, Lon `[-180..180]`
- Toast de éxito, revert de cambios, reset a defaults.

**Vista previa**
- Gauge con cálculo en vivo y **factores aplicados**.

> _Capturas:_ `docs/screens/admin.png`

---

## 3.3 Driver Dashboard (/driver)
**Objetivo:** mostrar **velocidad segura** en **solo lectura**.
- **Location & Speed:** muestra lat/lon configurados y velocidad actual (informativa).
- **Max Safe Speed:** gauge grande + factores (surface, day/night, precipitación, viento).
- **Refresh:** única acción → re-consulta clima y recalcula.
- **Current Weather:** temperatura, precipitación, viento, timestamp.
- **Calculation History:** lista descendente; botón **Clear**.

**Estados**
- **Offline:** banner “Weather Service Offline”, fallback a último clima conocido.
- **Sin configuración:** empty state con CTA a `/admin`.

> _Capturas:_ `docs/screens/driver.png`
