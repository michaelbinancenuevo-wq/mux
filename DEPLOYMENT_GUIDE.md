# 🚀 MUDARKWORLD - Guía de Despliegue del Backend PHP

## ✅ Archivos Generados

```
api/
├── config.php          # ⚙️ Configuración y funciones comunes (JWT, DB, CORS)
├── auth.php           # 🔐 Endpoint de login
├── characters.php     # 👤 Endpoint de personajes del usuario
├── status.php         # 🖥️ Endpoint de estado del servidor
├── .htaccess          # 🔒 Configuración de seguridad Apache
├── test.html          # 🧪 Interfaz de testing
└── README.md          # 📖 Documentación completa
```

---

## 📋 Pasos para Desplegar

### 1️⃣ Subir archivos al servidor

Sube la carpeta completa `api/` a tu servidor Kubernetes con PHP-FPM.

**Ubicación recomendada:**
```
/var/www/html/api/
```

O donde tengas configurado tu document root.

### 2️⃣ Configurar permisos

```bash
# Dar permisos de lectura/ejecución
chmod 755 /var/www/html/api
chmod 644 /var/www/html/api/*.php
chmod 644 /var/www/html/api/.htaccess
```

### 3️⃣ Editar config.php

Abre `api/config.php` y modifica:

**a) Agregar tu dominio de producción (línea 17):**
```php
define('ALLOWED_ORIGINS', [
    'http://localhost:5173',
    'https://3xpis97497.skywork.website',
    'https://mudarkworld.com',  // ← TU DOMINIO AQUÍ
]);
```

**b) Cambiar JWT_SECRET (línea 14):**
```php
define('JWT_SECRET', 'tu_clave_super_secreta_aleatoria_aqui_2026');
```

**c) Verificar credenciales MySQL (líneas 9-12):**
```php
define('DB_HOST', '217.182.65.7');  // ✅ Ya configurado
define('DB_NAME', 'muonline');      // ✅ Ya configurado
define('DB_USER', 'root');          // ✅ Ya configurado
define('DB_PASS', '*Kahale15');     // ✅ Ya configurado
```

### 4️⃣ Verificar nombres de tablas

**auth.php (línea 35):**
```php
// Si tu tabla de cuentas tiene otro nombre, cámbialo aquí
SELECT account_id, password FROM accounts WHERE account_id = :username
```

**characters.php (línea 47):**
```php
// Si tu tabla de personajes tiene otro nombre, cámbialo aquí
SELECT name, cLevel as level, resets, Class as class_id FROM Character WHERE AccountID = :account_id
```

**status.php (línea 26):**
```php
// Si tu tabla de estado tiene otro nombre, cámbialo aquí
SELECT * FROM web_server_status ORDER BY last_update DESC LIMIT 1
```

### 5️⃣ Probar la API

**Opción A: Usar test.html**

1. Abre en tu navegador: `https://tu-servidor.com/api/test.html`
2. Configura la URL de la API
3. Prueba cada endpoint

**Opción B: Usar cURL**

```bash
# Test de login
curl -X POST https://tu-servidor.com/api/auth.php \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"test123"}'

# Test de estado (no requiere auth)
curl https://tu-servidor.com/api/status.php
```

---

## 🔗 Integrar con React

### Paso 1: Crear servicio API

Crea el archivo `src/services/api.ts`:

```typescript
const API_URL = 'https://tu-servidor.com/api';

export interface LoginResponse {
  token: string;
  account_id: string;
  expires_in: number;
}

export interface Character {
  name: string;
  level: number;
  resets: number;
  class_id: number;
  class_name: string;
  class_image: string;
}

export interface ServerStatus {
  status: 'online' | 'offline';
  status_text: string;
  players_online: number;
  max_players: number;
  server_name: string;
  last_update: string;
  uptime: string;
}

// Login
export async function login(username: string, password: string): Promise<LoginResponse> {
  const response = await fetch(`${API_URL}/auth.php`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ username, password }),
  });

  const data = await response.json();
  
  if (!data.success) {
    throw new Error(data.error || 'Error en login');
  }

  // Guardar token
  localStorage.setItem('auth_token', data.data.token);
  localStorage.setItem('account_id', data.data.account_id);
  
  return data.data;
}

// Obtener personajes
export async function getCharacters(): Promise<Character[]> {
  const token = localStorage.getItem('auth_token');
  
  if (!token) {
    throw new Error('No autenticado');
  }

  const response = await fetch(`${API_URL}/characters.php`, {
    method: 'GET',
    headers: { 'Authorization': `Bearer ${token}` },
  });

  const data = await response.json();
  
  if (!data.success) {
    throw new Error(data.error || 'Error al obtener personajes');
  }

  return data.data.characters;
}

// Estado del servidor
export async function getServerStatus(): Promise<ServerStatus> {
  const response = await fetch(`${API_URL}/status.php`);
  const data = await response.json();
  
  if (!data.success) {
    throw new Error(data.error || 'Error al obtener estado');
  }

  return data.data;
}

// Logout
export function logout(): void {
  localStorage.removeItem('auth_token');
  localStorage.removeItem('account_id');
}

// Verificar si está autenticado
export function isAuthenticated(): boolean {
  return !!localStorage.getItem('auth_token');
}
```

### Paso 2: Actualizar componente ServerStatus

Modifica `src/components/ServerStatus.tsx` para usar la API real:

```typescript
import { useEffect, useState } from 'react';
import { getServerStatus, type ServerStatus } from '@/services/api';

export function ServerStatus() {
  const [status, setStatus] = useState<ServerStatus | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchStatus() {
      try {
        const data = await getServerStatus();
        setStatus(data);
      } catch (error) {
        console.error('Error fetching status:', error);
      } finally {
        setLoading(false);
      }
    }

    fetchStatus();
    
    // Actualizar cada 30 segundos
    const interval = setInterval(fetchStatus, 30000);
    return () => clearInterval(interval);
  }, []);

  if (loading) return <div>Cargando...</div>;
  if (!status) return <div>Error al cargar estado</div>;

  return (
    <div>
      <p>Estado: {status.status_text}</p>
      <p>Jugadores: {status.players_online}</p>
      <p>Uptime: {status.uptime}</p>
    </div>
  );
}
```

---

## 🔒 Seguridad

### ✅ Ya implementado:
- ✅ Prepared Statements (previene SQL injection)
- ✅ CORS configurado
- ✅ JWT para autenticación
- ✅ Headers de seguridad en .htaccess
- ✅ Validación de inputs

### ⚠️ Recomendaciones adicionales:

1. **HTTPS obligatorio en producción**
2. **Cambiar JWT_SECRET** a algo aleatorio y largo
3. **Rate limiting** (limitar peticiones por IP)
4. **Logs de auditoría** para accesos
5. **Migrar contraseñas** de texto plano a `password_hash()`

---

## 🐛 Troubleshooting

### Error: "Database Connection Error"
```bash
# Verificar conectividad MySQL
mysql -h 217.182.65.7 -u root -p muonline

# Verificar firewall
telnet 217.182.65.7 3306
```

### Error: "CORS blocked"
- Agrega tu dominio a `ALLOWED_ORIGINS` en `config.php`
- Verifica que `mod_headers` esté habilitado en Apache

### Error: "Token inválido"
- El token expiró (24h de vida)
- Verifica que `JWT_SECRET` no haya cambiado
- Haz login nuevamente

### Error: 500 Internal Server Error
```bash
# Ver logs de PHP
tail -f /var/log/php_errors.log

# O logs de Apache
tail -f /var/log/apache2/error.log
```

---

## 📊 Monitoreo

### Logs importantes:

```bash
# Errores PHP
tail -f /var/log/php_errors.log

# Accesos Apache
tail -f /var/log/apache2/access.log

# Errores Apache
tail -f /var/log/apache2/error.log
```

### Métricas a monitorear:
- Tiempo de respuesta de endpoints
- Número de logins exitosos/fallidos
- Errores de conexión a MySQL
- Uso de CPU/RAM del servidor PHP

---

## 📞 Soporte

Si tienes problemas:

1. **Revisa los logs** de PHP y Apache
2. **Usa test.html** para probar cada endpoint
3. **Verifica CORS** en la consola del navegador
4. **Comprueba MySQL** con las credenciales

---

## ✨ Próximos Pasos

Una vez que la API funcione:

1. ✅ Integrar login en el frontend React
2. ✅ Mostrar personajes del usuario
3. ✅ Actualizar estado del servidor en tiempo real
4. ✅ Agregar rankings desde MySQL
5. ✅ Implementar panel de administración

---

**¡Tu backend PHP está listo para producción!** 🎮⚔️

Sube los archivos, configura `config.php`, y empieza a consumir la API desde React.
