

## Cuentas demo
- Admin: `admin@fleetsafety.com` / `admin123`
- Driver: registrarse desde `/register` eligiendo rol `driver`.

## Flujo
1) `/login` valida credenciales.
2) Redirección a `/home`.
3) Desde `/home`:  
   - Admin puede ir a `/admin` y `/driver`.  
   - Driver solo a `/driver`.

## Guardas y sesión
- `ProtectedRoute`:
  - `/admin` → requiere `role=admin`; si no, redirige a `/home`.
  - `/driver` → requiere sesión; si no, redirige a `/login`.
- `AuthContext`:
  - Persiste usuario actual en `localStorage`.
  - `logout()` limpia sesión y navega a `/login`.

> **Nota:** es un esquema **demo** (no productivo). No hay backend ni hashing seguro.
