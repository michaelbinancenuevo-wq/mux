# ✅ CHECKLIST DE DESPLIEGUE - MUDARKWORLD BACKEND

## 📋 Pre-Despliegue

### Archivos Locales
- [ ] Todos los archivos PHP generados están en `/workspace/mudarkworld/api/`
- [ ] Revisaste `config.php` y entiendes cada configuración
- [ ] Leíste `README.md` y `DEPLOYMENT_GUIDE.md`

### Servidor
- [ ] Tienes acceso SSH/FTP a tu servidor Kubernetes
- [ ] PHP 8.x está instalado y funcionando
- [ ] MySQL está accesible desde el servidor PHP
- [ ] Apache/Nginx está configurado correctamente

---

## 🚀 Despliegue

### Paso 1: Subir Archivos
- [ ] Subiste la carpeta `api/` completa al servidor
- [ ] Los archivos están en la ubicación correcta (ej: `/var/www/html/api/`)
- [ ] Los permisos son correctos (755 para carpetas, 644 para archivos)

### Paso 2: Configurar config.php
- [ ] Agregaste tu dominio de producción a `ALLOWED_ORIGINS` (línea 17)
- [ ] Cambiaste `JWT_SECRET` por una clave aleatoria segura (línea 14)
- [ ] Verificaste las credenciales MySQL (líneas 9-12)
- [ ] Guardaste los cambios

### Paso 3: Verificar Base de Datos
- [ ] La tabla `accounts` existe y tiene las columnas `account_id` y `password`
- [ ] La tabla `Character` existe con las columnas necesarias
- [ ] La tabla `web_server_status` existe y tiene datos
- [ ] Puedes conectarte a MySQL desde el servidor PHP

### Paso 4: Testing Inicial
- [ ] Abriste `https://tu-servidor.com/api/test.html` en el navegador
- [ ] Configuraste la URL de la API en test.html
- [ ] Probaste el endpoint `/api/status.php` (debe funcionar sin login)
- [ ] Probaste el login con un usuario real
- [ ] Probaste obtener personajes con el token

---

## 🔧 Configuración Avanzada

### Apache (.htaccess)
- [ ] El archivo `.htaccess` está en la carpeta `api/`
- [ ] `mod_rewrite` está habilitado en Apache
- [ ] `mod_headers` está habilitado en Apache
- [ ] Los headers CORS se están enviando correctamente

### PHP
- [ ] `display_errors` está en `Off` en producción
- [ ] `log_errors` está en `On`
- [ ] Sabes dónde están los logs de PHP
- [ ] PDO MySQL extension está instalada

### MySQL
- [ ] El usuario `root` puede conectarse desde la IP del servidor PHP
- [ ] El firewall permite conexiones al puerto 3306
- [ ] Las tablas tienen los índices necesarios para rendimiento

---

## 🔗 Integración con React

### Frontend
- [ ] Copiaste `src/services/api.example.ts` a `src/services/api.ts`
- [ ] Cambiaste `API_URL` por la URL real de tu servidor
- [ ] Instalaste las dependencias necesarias
- [ ] Probaste el login desde React
- [ ] Probaste obtener personajes desde React
- [ ] El estado del servidor se actualiza correctamente

### CORS
- [ ] Las peticiones desde React no dan error de CORS
- [ ] El navegador muestra los headers CORS correctamente
- [ ] Puedes hacer peticiones POST y GET sin problemas

---

## 🔒 Seguridad

### Configuración
- [ ] Cambiaste `JWT_SECRET` a algo aleatorio y largo (mínimo 32 caracteres)
- [ ] HTTPS está habilitado en producción (certificado SSL válido)
- [ ] Los archivos PHP no son accesibles directamente (solo a través de la API)
- [ ] `config.php` no es accesible desde el navegador

### Contraseñas
- [ ] Entiendes que las contraseñas están en texto plano (según tu especificación)
- [ ] Planeas migrar a `password_hash()` en el futuro
- [ ] Los usuarios tienen contraseñas seguras

### Monitoreo
- [ ] Sabes cómo ver los logs de PHP
- [ ] Sabes cómo ver los logs de Apache/Nginx
- [ ] Tienes un sistema de alertas para errores críticos

---

## 🧪 Testing en Producción

### Endpoints
- [ ] `POST /api/auth.php` funciona correctamente
- [ ] `GET /api/characters.php` devuelve personajes del usuario
- [ ] `GET /api/status.php` muestra el estado real del servidor
- [ ] Los errores devuelven códigos HTTP correctos (401, 404, 500, etc.)

### Casos de Prueba
- [ ] Login con usuario válido → devuelve token
- [ ] Login con usuario inválido → devuelve error 401
- [ ] Obtener personajes sin token → devuelve error 401
- [ ] Obtener personajes con token válido → devuelve lista
- [ ] Obtener personajes con token expirado → devuelve error 401
- [ ] Estado del servidor → devuelve datos correctos

### Performance
- [ ] Las respuestas son rápidas (< 500ms)
- [ ] No hay memory leaks en PHP
- [ ] La conexión a MySQL es estable
- [ ] El servidor soporta múltiples peticiones concurrentes

---

## 📊 Post-Despliegue

### Monitoreo
- [ ] Configuraste logs de acceso y errores
- [ ] Tienes un dashboard para ver métricas
- [ ] Recibes alertas si algo falla
- [ ] Haces backups regulares de la base de datos

### Documentación
- [ ] El equipo sabe cómo usar la API
- [ ] Tienes documentación de los endpoints
- [ ] Sabes cómo hacer rollback si algo falla
- [ ] Tienes un plan de mantenimiento

### Optimización
- [ ] Consideras agregar caché (Redis, Memcached)
- [ ] Consideras agregar rate limiting
- [ ] Consideras agregar CDN para assets
- [ ] Monitorizas el uso de recursos del servidor

---

## 🐛 Troubleshooting

### Si algo falla:

1. **Revisa los logs:**
   ```bash
   tail -f /var/log/php_errors.log
   tail -f /var/log/apache2/error.log
   ```

2. **Prueba la conexión MySQL:**
   ```bash
   mysql -h 217.182.65.7 -u root -p muonline
   ```

3. **Verifica CORS:**
   - Abre DevTools → Network → Headers
   - Busca `Access-Control-Allow-Origin`

4. **Prueba con cURL:**
   ```bash
   curl -v https://tu-servidor.com/api/status.php
   ```

5. **Usa test.html:**
   - Abre `https://tu-servidor.com/api/test.html`
   - Prueba cada endpoint individualmente

---

## ✅ Despliegue Completado

Una vez que todos los checkboxes estén marcados:

- [ ] **Backend funcionando** ✅
- [ ] **Frontend integrado** ✅
- [ ] **Testing completo** ✅
- [ ] **Seguridad verificada** ✅
- [ ] **Monitoreo activo** ✅

**¡Tu API está lista para producción!** 🎮⚔️🚀

---

## 📞 Contacto

Si necesitas ayuda:
1. Revisa `api/README.md` para documentación técnica
2. Lee `DEPLOYMENT_GUIDE.md` para guía paso a paso
3. Usa `test.html` para debugging
4. Revisa los logs del servidor

**¡Éxito con tu servidor MUDARKWORLD!** 🌟
