# 🌐 CLOUDFLARE TUNNEL: GUÍA PASO A PASO

## 📋 ÍNDICE
1. [Crear cuenta](#crear-cuenta)
2. [Instalar cloudflared](#instalar-cloudflared)
3. [Autenticarse](#autenticarse)
4. [Crear túnel](#crear-túnel)
5. [Configurar](#configurar)
6. [Ejecutar](#ejecutar)
7. [Verificar](#verificar)
8. [Producción](#producción)

---

## 1️⃣ CREAR CUENTA EN CLOUDFLARE

### Paso 1: Ir a Cloudflare
```
1. Abre navegador
2. Ve a: https://dash.cloudflare.com/sign-up
3. Elige: Email o Google
```

### Paso 2: Registrarse
```
1. Ingresa email
2. Crea contraseña
3. Acepta términos
4. Click [Create account]
```

### Paso 3: Verificar email
```
1. Abre tu email
2. Busca email de Cloudflare
3. Click en enlace de verificación
4. Vuelve a Cloudflare
```

### Paso 4: Completar perfil
```
1. Ingresa nombre
2. Selecciona país
3. Click [Save]
```

### Resultado
```
✓ Cuenta creada
✓ Acceso a dashboard
✓ Listo para siguiente paso
```

---

## 2️⃣ INSTALAR CLOUDFLARED

### Windows (PowerShell como Admin)

#### Opción 1: Descargar ejecutable (RECOMENDADO)
```powershell
# Crear carpeta
New-Item -ItemType Directory -Path "C:\Program Files\cloudflared" -Force

# Descargar
$url = "https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.exe"
$output = "C:\Program Files\cloudflared\cloudflared.exe"
Invoke-WebRequest -Uri $url -OutFile $output

# Verificar
& "C:\Program Files\cloudflared\cloudflared.exe" --version
```

#### Opción 2: Usar Chocolatey
```powershell
# Si tienes Chocolatey instalado
choco install cloudflare-warp

# Verificar
cloudflared --version
```

### Linux/Mac

```bash
# Descargar
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o cloudflared

# Hacer ejecutable
chmod +x cloudflared

# Mover a PATH
sudo mv cloudflared /usr/local/bin/

# Verificar
cloudflared --version
```

### Resultado
```
✓ cloudflared instalado
✓ Comando disponible
✓ Versión mostrada
```

---

## 3️⃣ AUTENTICARSE EN CLOUDFLARE

### Paso 1: Ejecutar comando
```powershell
# Windows
& "C:\Program Files\cloudflared\cloudflared.exe" tunnel login

# Linux/Mac
cloudflared tunnel login
```

### Paso 2: Se abre navegador
```
1. Se abre ventana del navegador automáticamente
2. Ves página de Cloudflare
3. Selecciona tu dominio (o crea uno gratis)
```

### Paso 3: Autorizar
```
1. Click [Authorize]
2. Confirma que es tu cuenta
3. Espera confirmación
```

### Paso 4: Guardar credenciales
```
Cloudflared guarda automáticamente:
  Windows: C:\Users\[usuario]\.cloudflared\cert.pem
  Linux/Mac: ~/.cloudflared/cert.pem
```

### Resultado
```
✓ Autenticado en Cloudflare
✓ Credenciales guardadas
✓ Listo para crear túnel
```

---

## 4️⃣ CREAR TÚNEL

### Paso 1: Ejecutar comando
```powershell
# Windows
& "C:\Program Files\cloudflared\cloudflared.exe" tunnel create sistema-plow

# Linux/Mac
cloudflared tunnel create sistema-plow
```

### Paso 2: Copiar información
```
Salida del comando:
  Tunnel UUID: 12345678-1234-1234-1234-123456789012
  Tunnel credentials file: C:\Users\[usuario]\.cloudflared\12345678-1234-1234-1234-123456789012.json
  Created tunnel sistema-plow
```

### Paso 3: Guardar UUID
```
IMPORTANTE: Guarda el UUID
  12345678-1234-1234-1234-123456789012

Lo necesitarás en el siguiente paso
```

### Resultado
```
✓ Túnel creado
✓ UUID obtenido
✓ Credenciales guardadas
```

---

## 5️⃣ CONFIGURAR TÚNEL

### Paso 1: Crear archivo config.yml

#### Windows
```
Ubicación: C:\Users\[usuario]\.cloudflared\config.yml
```

#### Linux/Mac
```
Ubicación: ~/.cloudflared/config.yml
```

### Paso 2: Contenido del archivo
```yaml
# Configuración de Cloudflare Tunnel

# UUID del túnel (reemplaza con el tuyo)
tunnel: 12345678-1234-1234-1234-123456789012

# Archivo de credenciales
credentials-file: /Users/[usuario]/.cloudflared/12345678-1234-1234-1234-123456789012.json

# Rutas de ingreso
ingress:
  # PWA Vendedores
  - hostname: pedidos.tudominio.com
    service: http://localhost:3000
    
  # Sistema Admin (opcional)
  - hostname: admin.tudominio.com
    service: http://localhost:3000
    
  # Fallback (debe ser último)
  - service: http_status:404
```

### Paso 3: Reemplazar valores
```
Reemplaza:
  - 12345678-1234-1234-1234-123456789012 → Tu UUID
  - [usuario] → Tu usuario de Windows/Linux
  - tudominio.com → Tu dominio (o usa subdominio gratis)
  - localhost:3000 → Tu servidor
```

### Paso 4: Guardar archivo
```
1. Abre editor de texto
2. Copia el contenido
3. Guarda como config.yml
4. En la ubicación correcta
```

### Resultado
```
✓ Archivo config.yml creado
✓ Configuración correcta
✓ Listo para ejecutar
```

---

## 6️⃣ EJECUTAR TÚNEL

### Opción 1: Prueba (Foreground)

#### Windows
```powershell
& "C:\Program Files\cloudflared\cloudflared.exe" tunnel run sistema-plow
```

#### Linux/Mac
```bash
cloudflared tunnel run sistema-plow
```

### Salida esperada
```
2024-03-02T10:00:00Z INF Starting tunnel
2024-03-02T10:00:01Z INF Registered tunnel connection
2024-03-02T10:00:02Z INF Tunnel running
```

### Verificar que funciona
```
1. Abre otra terminal
2. Ejecuta: curl https://pedidos.tudominio.com
3. Deberías ver tu aplicación
```

### Detener
```
Presiona: Ctrl + C
```

### Resultado
```
✓ Túnel ejecutándose
✓ Conexión establecida
✓ Accesible desde internet
```

---

## 7️⃣ VERIFICAR QUE FUNCIONA

### Paso 1: Verificar desde navegador
```
1. Abre navegador
2. Ve a: https://pedidos.tudominio.com
3. Deberías ver tu aplicación
```

### Paso 2: Verificar HTTPS
```
1. Abre DevTools (F12)
2. Ve a "Security"
3. Deberías ver: "Secure" con candado verde
4. Certificado: Let's Encrypt (Cloudflare)
```

### Paso 3: Verificar desde celular
```
1. Abre navegador en celular
2. Ve a: https://pedidos.tudominio.com
3. Deberías ver tu aplicación
4. Chrome pregunta: "¿Instalar app?"
5. Click "Instalar"
```

### Paso 4: Verificar desde internet
```
1. Usa VPN o móvil con datos
2. Ve a: https://pedidos.tudominio.com
3. Deberías acceder sin problemas
```

### Resultado
```
✓ Accesible desde navegador
✓ HTTPS funcionando
✓ PWA instalable
✓ Accesible desde internet
```

---

## 8️⃣ EJECUTAR EN PRODUCCIÓN

### Opción 1: Windows Service (RECOMENDADO)

#### Instalar servicio
```powershell
& "C:\Program Files\cloudflared\cloudflared.exe" service install
```

#### Iniciar servicio
```powershell
Start-Service cloudflared
```

#### Verificar estado
```powershell
Get-Service cloudflared
```

#### Ver logs
```powershell
Get-EventLog -LogName Application -Source cloudflared -Newest 10
```

#### Detener servicio
```powershell
Stop-Service cloudflared
```

### Opción 2: PM2 (Node.js)

#### Instalar PM2
```bash
npm install -g pm2
```

#### Crear archivo pm2-cloudflare.config.js
```javascript
module.exports = {
  apps: [
    {
      name: 'cloudflared',
      script: 'cloudflared',
      args: 'tunnel run sistema-plow',
      autorestart: true,
      watch: false,
      max_memory_restart: '500M',
      error_file: './logs/cloudflare-error.log',
      out_file: './logs/cloudflare-out.log'
    }
  ]
};
```

#### Iniciar con PM2
```bash
pm2 start pm2-cloudflare.config.js
```

#### Guardar configuración
```bash
pm2 save
```

#### Hacer que inicie con el sistema
```bash
pm2 startup
```

### Opción 3: Script Batch (Windows)

#### Crear archivo start-cloudflare.bat
```batch
@echo off
REM start-cloudflare.bat

cd C:\Users\[usuario]\.cloudflared\
"C:\Program Files\cloudflared\cloudflared.exe" tunnel run sistema-plow

REM Para ejecutar en background:
REM start /B "C:\Program Files\cloudflared\cloudflared.exe" tunnel run sistema-plow
```

#### Ejecutar
```
1. Doble click en start-cloudflare.bat
2. Se abre ventana
3. Túnel ejecutándose
```

### Resultado
```
✓ Túnel ejecutándose en background
✓ Se reinicia automáticamente
✓ Logs disponibles
✓ Listo para producción
```

---

## 📊 RESUMEN DE PASOS

```
1. ✓ Crear cuenta en Cloudflare
2. ✓ Instalar cloudflared
3. ✓ Autenticarse
4. ✓ Crear túnel
5. ✓ Configurar (config.yml)
6. ✓ Ejecutar (prueba)
7. ✓ Verificar
8. ✓ Ejecutar en producción
```

---

## 🔗 URLS FINALES

### Tu sistema (red local)
```
http://192.168.1.100:3000
```

### Tu sistema (desde internet)
```
https://admin.tudominio.com
```

### PWA Vendedores
```
https://pedidos.tudominio.com
```

### O si usas subdominio gratis
```
https://sistema-plow.trycloudflare.com
```

---

## ⚠️ TROUBLESHOOTING

### Problema: "Tunnel not found"
```
Solución:
1. Verifica que el UUID sea correcto en config.yml
2. Verifica que el archivo de credenciales exista
3. Intenta crear un nuevo túnel
```

### Problema: "Connection refused"
```
Solución:
1. Verifica que tu servidor esté corriendo en puerto 3000
2. Verifica que sea accesible localmente: curl http://localhost:3000
3. Cambia puerto en config.yml si es necesario
```

### Problema: "Certificate error"
```
Solución:
1. Espera 5 minutos (Let's Encrypt tarda)
2. Limpia caché del navegador
3. Intenta en navegador privado
4. Verifica que el dominio sea correcto
```

### Problema: "Timeout"
```
Solución:
1. Verifica tu conexión a internet
2. Verifica que Cloudflare esté corriendo
3. Aumenta timeout en config.yml
```

---

## 📝 CHECKLIST FINAL

```
□ Cuenta creada en Cloudflare
□ cloudflared instalado
□ Autenticado en Cloudflare
□ Túnel creado
□ config.yml configurado
□ Túnel ejecutándose
□ Accesible desde navegador
□ HTTPS funcionando
□ PWA instalable
□ Accesible desde internet
□ Ejecutándose en producción
□ Logs disponibles
```

---

## 🚀 PRÓXIMOS PASOS

1. Sigue estos pasos en orden
2. Verifica cada paso
3. Una vez funcionando, continúa con backend y PWA
4. Usa la URL de Cloudflare en tu PWA

---

## 💡 TIPS

- Guarda el UUID en un lugar seguro
- Guarda la URL final (pedidos.tudominio.com)
- Verifica que funciona antes de continuar
- Los logs son útiles para troubleshooting
- Cloudflare es gratis para este uso

---

## ✅ ESTADO

- ✅ Guía paso a paso completa
- ✅ Todos los pasos explicados
- ✅ Troubleshooting incluido
- ✅ Listo para usar
