# Configuración del Backend PHP - MUDARKWORLD

## 📋 Pasos para conectar el frontend con tu backend PHP

### 1. **Subir archivos PHP a tu servidor**

Sube los siguientes archivos a tu servidor en la carpeta `/api/`:
- `config.php` - Configuración de base de datos y JWT
- `auth.php` - Endpoint de login
- `register.php` - Endpoint de registro (NUEVO)
- `characters.php` - Endpoint de personajes
- `status.php` - Endpoint de estado del servidor
- `.htaccess` - Configuración de Apache

### 2. **Actualizar la URL de la API en el frontend**

Edita el archivo `/workspace/mudarkworld/src/services/api.ts`:

```typescript
// Línea 2: Cambia esta URL por la URL real de tu servidor
const API_BASE_URL = 'https://tu-servidor.com/api'; // ⚠️ CAMBIAR AQUÍ
```

**Ejemplo:**
```typescript
const API_BASE_URL = 'https://mudarkworld.com/api';
```

### 3. **Actualizar CORS en config.php**

Edita `/workspace/mudarkworld/api/config.php` y agrega tu dominio:

```php
define('ALLOWED_ORIGINS', [
    'http://localhost:5173',
    'http://localhost:3000',
    'https://rwm7ibb5hu.skywork.website', // URL actual del sitio
    'https://tu-dominio-final.com', // ⚠️ AGREGAR TU DOMINIO AQUÍ
]);
```

### 4. **Verificar estructura de la tabla `accounts`**

El sistema espera que la tabla `accounts` tenga estas columnas:

```sql
CREATE TABLE IF NOT EXISTS accounts (
    account_id VARCHAR(20) PRIMARY KEY,
    password VARCHAR(255) NOT NULL,
    mail VARCHAR(100),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

**⚠️ IMPORTANTE:** Actualmente el sistema usa contraseñas en **texto plano** para coincidir con tu sistema actual. En producción, deberías cambiar a `password_hash()`.

### 5. **Probar la conexión**

1. Abre la consola del navegador (F12)
2. Intenta registrar una cuenta nueva
3. Verifica que no haya errores de CORS
4. Intenta iniciar sesión

### 6. **Troubleshooting**

**Error de CORS:**
```
Access to fetch at 'https://...' from origin 'https://...' has been blocked by CORS policy
```
**Solución:** Agrega tu dominio en `ALLOWED_ORIGINS` en `config.php`

**Error 404:**
```
Failed to load resource: the server responded with a status of 404
```
**Solución:** Verifica que los archivos PHP estén en la carpeta correcta y que `.htaccess` esté configurado

**Error de conexión a base de datos:**
```
Error de conexión a la base de datos
```
**Solución:** Verifica las credenciales en `config.php`:
- DB_HOST: `217.182.65.7`
- DB_NAME: `muonline`
- DB_USER: `root`
- DB_PASS: `*Kahale15`

## 🔐 Seguridad

### Cambiar en producción:

1. **JWT_SECRET** en `config.php`:
```php
define('JWT_SECRET', 'tu_clave_secreta_muy_larga_y_aleatoria_aqui');
```

2. **Usar password_hash()** en `register.php` y `auth.php`:
```php
// En register.php (línea ~60)
'password' => password_hash($password, PASSWORD_BCRYPT)

// En auth.php (línea ~40)
if (password_verify($password, $account['password'])) {
    // Login exitoso
}
```

## 📝 Endpoints disponibles

### POST /api/auth.php
Login de usuario
```json
{
  "username": "usuario",
  "password": "contraseña"
}
```

### POST /api/register.php (NUEVO)
Registro de usuario
```json
{
  "username": "usuario",
  "email": "email@ejemplo.com",
  "password": "contraseña"
}
```

### GET /api/characters.php
Obtener personajes (requiere token)
```
Authorization: Bearer {token}
```

### GET /api/status.php
Estado del servidor (público)

## ✅ Checklist de despliegue

- [ ] Archivos PHP subidos al servidor
- [ ] URL de API actualizada en `src/services/api.ts`
- [ ] Dominio agregado en CORS (`config.php`)
- [ ] Tabla `accounts` verificada
- [ ] Prueba de registro exitosa
- [ ] Prueba de login exitosa
- [ ] JWT_SECRET cambiado en producción
- [ ] Considerar usar `password_hash()` para seguridad

## 🎮 ¡Listo!

Una vez completados estos pasos, el sistema de registro y login estará completamente funcional y conectado a tu base de datos MySQL.
