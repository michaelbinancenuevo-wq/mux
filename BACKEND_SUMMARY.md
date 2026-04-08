# ✅ BACKEND PHP GENERADO - MUDARKWORLD

## 📦 Archivos Creados

### Backend PHP (Carpeta `/api/`)
```
✅ config.php          - Configuración DB, JWT, CORS, funciones comunes
✅ auth.php           - Endpoint de login (POST)
✅ characters.php     - Endpoint de personajes (GET, requiere token)
✅ status.php         - Endpoint de estado del servidor (GET, público)
✅ .htaccess          - Configuración de seguridad Apache
✅ test.html          - Interfaz de testing visual
✅ README.md          - Documentación completa de la API
```

### Documentación y Ejemplos
```
✅ DEPLOYMENT_GUIDE.md           - Guía completa de despliegue
✅ src/services/api.example.ts   - Código de integración React
```

---

## 🚀 Próximos Pasos

### 1. Subir al Servidor
```bash
# Sube la carpeta api/ a tu servidor Kubernetes
scp -r api/ usuario@tu-servidor:/var/www/html/
```

### 2. Configurar
Edita `api/config.php`:
- Línea 17: Agregar tu dominio a `ALLOWED_ORIGINS`
- Línea 14: Cambiar `JWT_SECRET` por algo aleatorio

### 3. Probar
Abre en navegador: `https://tu-servidor.com/api/test.html`

### 4. Integrar con React
Copia `src/services/api.example.ts` a `src/services/api.ts` y úsalo en tus componentes.

---

## 📡 Endpoints Disponibles

| Endpoint | Método | Auth | Descripción |
|----------|--------|------|-------------|
| `/api/auth.php` | POST | No | Login (devuelve JWT token) |
| `/api/characters.php` | GET | Sí | Lista de personajes del usuario |
| `/api/status.php` | GET | No | Estado del servidor y jugadores online |

---

## 🔐 Autenticación

**Flow:**
1. Usuario hace login → recibe JWT token
2. Token se guarda en `localStorage`
3. Peticiones protegidas envían: `Authorization: Bearer {token}`
4. Token expira en 24 horas

---

## 💻 Ejemplo de Uso desde React

```typescript
// Login
const data = await login('usuario', 'contraseña');
// Token guardado automáticamente

// Obtener personajes
const characters = await getCharacters();
// Usa el token guardado

// Estado del servidor
const status = await getServerStatus();
// No requiere autenticación
```

---

## 🔒 Seguridad Implementada

✅ **Prepared Statements** - Previene SQL injection  
✅ **JWT Tokens** - Autenticación segura sin sesiones  
✅ **CORS configurado** - Solo dominios permitidos  
✅ **Headers de seguridad** - XSS, Clickjacking, etc.  
✅ **Validación de inputs** - Sanitización de datos  
✅ **Error handling** - Logs de errores sin exponer detalles  

---

## 📊 Estructura de Respuestas

**Éxito:**
```json
{
  "success": true,
  "data": { ... }
}
```

**Error:**
```json
{
  "success": false,
  "error": "Mensaje de error"
}
```

---

## 🐛 Troubleshooting

**Error de conexión DB:**
- Verifica credenciales en `config.php`
- Comprueba firewall MySQL (puerto 3306)

**Error CORS:**
- Agrega tu dominio a `ALLOWED_ORIGINS`

**Token inválido:**
- El token expiró (24h)
- Haz login nuevamente

---

## 📞 Testing

**Opción 1:** Abre `api/test.html` en navegador  
**Opción 2:** Usa cURL:
```bash
curl -X POST https://tu-servidor.com/api/auth.php \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"test123"}'
```

---

## ✨ Características

✅ **API REST moderna** con respuestas JSON  
✅ **Compatible con React** (fetch, axios, etc.)  
✅ **Tokens JWT** para autenticación stateless  
✅ **CORS habilitado** para llamadas cross-origin  
✅ **Código limpio** y bien documentado  
✅ **Fácil de mantener** y extender  
✅ **Listo para producción** con seguridad implementada  

---

## 📚 Documentación Completa

Lee los archivos:
- `api/README.md` - Documentación técnica de la API
- `DEPLOYMENT_GUIDE.md` - Guía paso a paso de despliegue
- `src/services/api.example.ts` - Ejemplos de integración React

---

**¡Tu backend PHP está listo!** 🎮⚔️

Sube los archivos, configura, prueba con `test.html`, e integra con React.
