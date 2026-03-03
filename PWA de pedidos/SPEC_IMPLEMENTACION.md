# 🚀 SPEC DE IMPLEMENTACIÓN: PWA TOMA DE PEDIDOS

## 📋 ÍNDICE
1. [Fase 0: Cloudflare Tunnel](#fase-0-cloudflare-tunnel)
2. [Fase 1: Base de Datos](#fase-1-base-de-datos)
3. [Fase 2: Backend](#fase-2-backend)
4. [Fase 3: PWA](#fase-3-pwa)
5. [Fase 4: Interfaz de Revisión](#fase-4-interfaz-de-revisión)
6. [Fase 5: Testing](#fase-5-testing)

---

## FASE 0: CLOUDFLARE TUNNEL

### 0.1 Crear cuenta en Cloudflare
```
1. Ve a: https://dash.cloudflare.com/sign-up
2. Registrate con email o Google
3. Verifica tu email
4. Completa tu perfil
```

### 0.2 Instalar cloudflared

#### Windows (PowerShell como Admin)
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

#### Linux/Mac
```bash
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o cloudflared
chmod +x cloudflared
sudo mv cloudflared /usr/local/bin/
cloudflared --version
```

### 0.3 Autenticarse
```powershell
# Windows
& "C:\Program Files\cloudflared\cloudflared.exe" tunnel login

# Linux/Mac
cloudflared tunnel login
```

### 0.4 Crear túnel
```powershell
# Windows
& "C:\Program Files\cloudflared\cloudflared.exe" tunnel create sistema-plow

# Linux/Mac
cloudflared tunnel create sistema-plow
```

**Guarda el UUID que aparece**

### 0.5 Configurar túnel

Crear archivo: `~/.cloudflared/config.yml`

```yaml
tunnel: [UUID-DEL-TUNEL]
credentials-file: ~/.cloudflared/[UUID].json

ingress:
  - hostname: pedidos.tudominio.com
    service: http://localhost:3000
  - hostname: admin.tudominio.com
    service: http://localhost:3000
  - service: http_status:404
```

### 0.6 Ejecutar túnel
```powershell
# Windows
& "C:\Program Files\cloudflared\cloudflared.exe" tunnel run sistema-plow

# Linux/Mac
cloudflared tunnel run sistema-plow
```

### 0.7 Verificar
```
1. Abre navegador
2. Ve a: https://pedidos.tudominio.com
3. Deberías ver tu aplicación
4. Verifica HTTPS (candado verde)
```

### 0.8 Ejecutar en producción

#### Windows Service
```powershell
& "C:\Program Files\cloudflared\cloudflared.exe" service install
Start-Service cloudflared
```

#### PM2
```bash
npm install -g pm2
pm2 start "cloudflared tunnel run sistema-plow"
pm2 save
pm2 startup
```

### 0.9 URLs finales
```
PWA Vendedores: https://pedidos.tudominio.com
Tu Sistema: https://admin.tudominio.com
O subdominio gratis: https://sistema-plow.trycloudflare.com
```

### Resultado
```
✓ Cloudflare Tunnel configurado
✓ HTTPS automático
✓ Accesible desde internet
✓ Listo para PWA
```

---

## FASE 1: BASE DE DATOS

### 1.1 Crear tabla: pedidos_pendientes
```sql
CREATE TABLE pedidos_pendientes (
  id TEXT PRIMARY KEY,
  vendedor_id TEXT NOT NULL,
  cliente_id TEXT NOT NULL,
  correria_id TEXT NOT NULL,
  porcentaje_of INTEGER NOT NULL,
  porcentaje_rm INTEGER NOT NULL,
  contacto TEXT NOT NULL,
  zona TEXT NOT NULL,
  celular TEXT NOT NULL,
  correo_admin TEXT NOT NULL,
  correo_factura TEXT NOT NULL,
  inicio_despacho DATE NOT NULL,
  fin_despacho DATE NOT NULL,
  observaciones TEXT,
  estado TEXT NOT NULL DEFAULT 'pendiente',
  created_at DATETIME NOT NULL,
  updated_at DATETIME NOT NULL,
  sincronizado_en DATETIME,
  order_id TEXT,
  FOREIGN KEY (vendedor_id) REFERENCES users(id),
  FOREIGN KEY (cliente_id) REFERENCES clients(id),
  FOREIGN KEY (correria_id) REFERENCES correrias(id),
  FOREIGN KEY (order_id) REFERENCES orders(id)
);
```

### 1.2 Crear tabla: pedidos_pendientes_items
```sql
CREATE TABLE pedidos_pendientes_items (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  pedido_id TEXT NOT NULL,
  referencia_id TEXT NOT NULL,
  cantidad_s INTEGER DEFAULT 0,
  cantidad_m INTEGER DEFAULT 0,
  cantidad_l INTEGER DEFAULT 0,
  cantidad_xl INTEGER DEFAULT 0,
  cantidad_2xl INTEGER DEFAULT 0,
  cantidad_3xl INTEGER DEFAULT 0,
  precio_unitario REAL NOT NULL,
  novedad TEXT,
  created_at DATETIME NOT NULL,
  FOREIGN KEY (pedido_id) REFERENCES pedidos_pendientes(id),
  FOREIGN KEY (referencia_id) REFERENCES product_references(id)
);
```

### 1.3 Modificar tabla: users
```sql
ALTER TABLE users ADD COLUMN role TEXT DEFAULT 'general';
-- Valores posibles: admin, general, observer, vendedor
```

### 1.4 Modificar tabla: orders
```sql
ALTER TABLE orders ADD COLUMN porcentaje_of INTEGER;
ALTER TABLE orders ADD COLUMN porcentaje_rm INTEGER;
ALTER TABLE orders ADD COLUMN pedido_pendiente_id TEXT;
ALTER TABLE orders ADD FOREIGN KEY (pedido_pendiente_id) REFERENCES pedidos_pendientes(id);
```

### 1.5 Validaciones en BD
```
✓ pedidos_pendientes.porcentaje_of + pedidos_pendientes.porcentaje_rm = 100
✓ pedidos_pendientes.vendedor_id existe en users
✓ pedidos_pendientes.cliente_id existe en clients
✓ pedidos_pendientes.correria_id existe en correrias
✓ pedidos_pendientes_items.pedido_id existe en pedidos_pendientes
✓ pedidos_pendientes_items.referencia_id existe en product_references
```

---

## FASE 2: BACKEND

### 2.1 Endpoints de Autenticación

#### POST /api/auth/login-vendedor
```
Body:
  {
    login_code: string,
    pin: string
  }

Response:
  {
    success: boolean,
    token: string,
    user: {
      id: string,
      name: string,
      role: string
    }
  }

Validaciones:
  ✓ Usuario existe en BD
  ✓ PIN es correcto
  ✓ Usuario tiene role = "vendedor"
  ✓ Usuario está activo
```

#### POST /api/auth/logout
```
Response:
  {
    success: boolean
  }
```

### 2.2 Endpoints de Correrías

#### GET /api/correrias
```
Response:
  [
    {
      id: string,
      name: string,
      year: string,
      active: integer
    }
  ]
```

#### GET /api/correrias/:id/resumen
```
Response:
  {
    correria: {
      id: string,
      name: string,
      year: string
    },
    total_pedidos: integer,
    pendiente: integer,
    enviado: integer,
    procesado: integer
  }

Nota: Contar pedidos de pedidos_pendientes donde:
  - correria_id = :id
  - vendedor_id = usuario logueado
  - Agrupar por estado
```

### 2.3 Endpoints de Pedidos

#### POST /api/pedidos-pendientes
```
Body:
  {
    cliente_id: string,
    correria_id: string,
    porcentaje_of: integer,
    porcentaje_rm: integer,
    contacto: string,
    zona: string,
    celular: string,
    correo_admin: string,
    correo_factura: string,
    inicio_despacho: date,
    fin_despacho: date,
    observaciones: string[],
    items: [
      {
        referencia_id: string,
        cantidad_s: integer,
        cantidad_m: integer,
        cantidad_l: integer,
        cantidad_xl: integer,
        cantidad_2xl: integer,
        cantidad_3xl: integer,
        precio_unitario: number,
        novedad: string
      }
    ]
  }

Validaciones:
  ✓ porcentaje_of + porcentaje_rm = 100
  ✓ cliente_id existe
  ✓ correria_id existe
  ✓ Al menos un item
  ✓ Cada item tiene cantidad > 0
  ✓ Cada item tiene precio > 0

Response:
  {
    success: boolean,
    id: string,
    estado: string
  }
```

#### GET /api/pedidos-pendientes
```
Query:
  ?correria_id=X&estado=enviado

Response:
  [
    {
      id: string,
      cliente_id: string,
      cliente_nombre: string,
      vendedor_id: string,
      vendedor_nombre: string,
      correria_id: string,
      correria_nombre: string,
      total_value: number,
      estado: string,
      created_at: datetime
    }
  ]
```

#### GET /api/pedidos-pendientes/:id
```
Response:
  {
    id: string,
    vendedor_id: string,
    cliente_id: string,
    cliente_nombre: string,
    cliente_nit: string,
    cliente_direccion: string,
    cliente_ciudad: string,
    correria_id: string,
    correria_nombre: string,
    porcentaje_of: integer,
    porcentaje_rm: integer,
    contacto: string,
    zona: string,
    celular: string,
    correo_admin: string,
    correo_factura: string,
    inicio_despacho: date,
    fin_despacho: date,
    observaciones: string[],
    estado: string,
    created_at: datetime,
    items: [
      {
        id: integer,
        referencia_id: string,
        referencia_descripcion: string,
        cantidad_s: integer,
        cantidad_m: integer,
        cantidad_l: integer,
        cantidad_xl: integer,
        cantidad_2xl: integer,
        cantidad_3xl: integer,
        cantidad_total: integer,
        precio_unitario: number,
        subtotal: number,
        novedad: string
      }
    ],
    total_value: number
  }
```

#### PUT /api/pedidos-pendientes/:id
```
Body: (mismo que POST)

Response:
  {
    success: boolean,
    id: string
  }
```

#### DELETE /api/pedidos-pendientes/:id
```
Response:
  {
    success: boolean
  }

Nota: Solo si estado = "pendiente"
```

#### POST /api/pedidos-pendientes/batch
```
Body:
  {
    pedidos: [
      {
        cliente_id: string,
        correria_id: string,
        porcentaje_of: integer,
        porcentaje_rm: integer,
        contacto: string,
        zona: string,
        celular: string,
        correo_admin: string,
        correo_factura: string,
        inicio_despacho: date,
        fin_despacho: date,
        observaciones: string[],
        items: [...]
      }
    ]
  }

Response:
  {
    success: boolean,
    ids: string[],
    count: integer
  }

Nota: Para sincronización desde PWA
```

#### POST /api/pedidos-pendientes/:id/asentar
```
Body:
  {
    order_number: integer,
    settled_by: string
  }

Proceso:
  1. Obtener pedido de pedidos_pendientes
  2. Obtener items de pedidos_pendientes_items
  3. Validar order_number no vacío
  4. Calcular total_value
  5. Crear en orders
  6. Crear en order_items
  7. Actualizar pedidos_pendientes (estado, order_id)

Response:
  {
    success: boolean,
    order_id: string,
    order_number: integer
  }
```

#### POST /api/pedidos-pendientes/:id/rechazar
```
Body:
  {
    reason: string (opcional)
  }

Proceso:
  1. Actualizar pedidos_pendientes (estado = "rechazado")

Response:
  {
    success: boolean
  }
```

#### GET /api/pedidos-pendientes/:id/generar-excel
```
Response: Archivo Excel descargable

Proceso:
  1. Obtener pedido de pedidos_pendientes
  2. Obtener items de pedidos_pendientes_items
  3. Obtener referencias de product_references
  4. Generar Excel con estructura completa
  5. Incluir desglose por talla
  6. Descargar
```

### 2.4 Endpoints de Clientes

#### GET /api/clients
```
Response:
  [
    {
      id: string,
      name: string,
      nit: string,
      address: string,
      city: string
    }
  ]
```

#### GET /api/clients/:id
```
Response:
  {
    id: string,
    name: string,
    nit: string,
    address: string,
    city: string
  }
```

### 2.5 Endpoints de Referencias

#### GET /api/product-references
```
Query:
  ?correria_id=X

Response:
  [
    {
      id: string,
      description: string,
      price: number
    }
  ]

Nota: Filtrar por correria_id si se proporciona
```

#### GET /api/product-references/:id
```
Response:
  {
    id: string,
    description: string,
    price: number
  }
```

---

## FASE 3: PWA

### 3.1 Estructura del Proyecto
```
pwa-vendedores/
├── src/
│   ├── components/
│   │   ├── Login.tsx
│   │   ├── SelectorCorreria.tsx
│   │   ├── ResumenCorreria.tsx
│   │   ├── TomarPedido.tsx
│   │   ├── VerMisPedidos.tsx
│   │   └── DetallesPedido.tsx
│   ├── pages/
│   │   ├── LoginPage.tsx
│   │   ├── MainPage.tsx
│   │   └── PedidosPage.tsx
│   ├── services/
│   │   ├── api.ts
│   │   ├── indexeddb.ts
│   │   ├── sync.ts
│   │   └── auth.ts
│   ├── hooks/
│   │   ├── useOnlineStatus.ts
│   │   ├── useAuth.ts
│   │   └── usePedidos.ts
│   ├── types/
│   │   └── index.ts
│   ├── App.tsx
│   └── main.tsx
├── public/
│   ├── manifest.json
│   ├── service-worker.js
│   └── icons/
├── vite.config.ts
├── tsconfig.json
└── package.json
```

### 3.2 Pantalla 1: Login
```
Componente: Login.tsx

Elementos:
  - Input: Usuario (login_code)
  - Input: PIN (password)
  - Botón: [INGRESAR]
  - Mensaje de error

Funcionalidad:
  - Validar campos no vacíos
  - Llamar POST /api/auth/login-vendedor
  - Guardar token en localStorage
  - Redirigir a SelectorCorreria
  - Mostrar errores
```

### 3.3 Pantalla 2: Selector de Correría
```
Componente: SelectorCorreria.tsx

Elementos:
  - Saludo: "Bienvenido: [nombre]"
  - Lista de correrías
  - Para cada correría:
    - Nombre
    - Año
    - Cantidad de pedidos
    - Botón [SELECCIONAR]
  - Botón: [CERRAR SESIÓN]

Funcionalidad:
  - Obtener correrías: GET /api/correrias
  - Al seleccionar: Ir a ResumenCorreria
  - Cerrar sesión: Limpiar localStorage
```

### 3.4 Pantalla 3: Resumen de Correría
```
Componente: ResumenCorreria.tsx

Elementos:
  - Título: "Resumen - [nombre correría]"
  - Estadísticas:
    - Pedidos registrados: X
    - ⏳ Pendiente de envío: X
    - 📤 Enviado (esperando): X
    - ✅ Pedido Procesado: X
  - Botones:
    - [+ TOMAR NUEVO PEDIDO]
    - [VER MIS PEDIDOS]
    - [CAMBIAR CORRERÍA]

Funcionalidad:
  - Obtener resumen: GET /api/correrias/:id/resumen
  - Actualizar cada 10 segundos
  - Navegar a TomarPedido
  - Navegar a VerMisPedidos
  - Volver a SelectorCorreria
```

### 3.5 Pantalla 4: Tomar Nuevo Pedido
```
Componente: TomarPedido.tsx

Elementos:
  - Formulario:
    - Cliente (dropdown)
    - Contacto (text)
    - Zona (text)
    - Celular (text)
    - Correo Admin (email)
    - Correo Factura (email)
    - Inicio Despacho (date)
    - Fin Despacho (date)
    - Porcentaje OF (number)
    - Porcentaje RM (number)
    - Tabla de referencias
    - Observaciones (textarea, máx 3)
  - Botones:
    - [GUARDAR PEDIDO]
    - [CANCELAR]

Funcionalidad:
  - Obtener clientes: GET /api/clients
  - Obtener referencias: GET /api/product-references?correria_id=X
  - Validar porcentaje OF + RM = 100
  - Guardar en IndexedDB
  - Intentar sincronizar
  - Mostrar confirmación
  - Volver a ResumenCorreria
```

### 3.6 Pantalla 5: Ver Mis Pedidos
```
Componente: VerMisPedidos.tsx

Elementos:
  - Título: "Mis Pedidos - [correría]"
  - Lista de pedidos:
    - Para cada pedido:
      - Nombre cliente
      - Estado (con icono)
      - Fecha
      - Botón [VER DETALLES]
  - Botón: [VOLVER]

Funcionalidad:
  - Obtener pedidos: GET /api/pedidos-pendientes?correria_id=X
  - Mostrar estado con icono
  - Al hacer click: Ir a DetallesPedido
```

### 3.7 Pantalla 6: Detalles del Pedido
```
Componente: DetallesPedido.tsx

Elementos:
  - Datos del cliente
  - Datos del pedido
  - Tabla de referencias
  - Observaciones
  - Total
  - Botones (según estado):
    - Si pendiente: [EDITAR] [ELIMINAR] [SINCRONIZAR]
    - Si enviado: [VER] [DESCARGAR EXCEL]
    - Si procesado: [VER] [DESCARGAR EXCEL]
    - Si rechazado: [VER] [ELIMINAR]

Funcionalidad:
  - Obtener pedido: GET /api/pedidos-pendientes/:id
  - Editar: Ir a TomarPedido con datos
  - Eliminar: DELETE /api/pedidos-pendientes/:id
  - Sincronizar: POST /api/pedidos-pendientes/batch
  - Descargar Excel: GET /api/pedidos-pendientes/:id/generar-excel
```

### 3.8 Service Worker
```
Archivo: public/service-worker.js

Funcionalidad:
  - Cachear archivos estáticos
  - Interceptar requests
  - Sincronización en background
  - Notificaciones
```

### 3.9 IndexedDB
```
Archivo: src/services/indexeddb.ts

Funcionalidad:
  - Guardar pedidos localmente
  - Guardar items localmente
  - Obtener pedidos no sincronizados
  - Marcar como sincronizados
  - Eliminar pedidos
```

### 3.10 Sincronización
```
Archivo: src/services/sync.ts

Funcionalidad:
  - Detectar conexión
  - Sincronizar automáticamente
  - Sincronización manual
  - Reintentos con backoff exponencial
  - Notificaciones
```

### 3.11 Manifest.json
```json
{
  "name": "PLOW - Tomar Pedidos",
  "short_name": "Pedidos",
  "description": "Sistema de toma de pedidos offline",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#000000",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

---

## FASE 4: INTERFAZ DE REVISIÓN

### 4.1 Pantalla: Lista de Pedidos Pendientes
```
Ubicación: En tu interfaz actual

Elementos:
  - Título: "Pedidos Pendientes de Revisión"
  - Filtros:
    - Correría (dropdown)
    - Vendedor (dropdown)
    - Búsqueda (text)
  - Lista de pedidos:
    - Para cada pedido:
      - Nombre cliente
      - Vendedor
      - Correría
      - Total
      - Fecha
      - Botón [REVISAR]

Funcionalidad:
  - Obtener pedidos: GET /api/pedidos-pendientes?estado=enviado
  - Filtrar por correría y vendedor
  - Buscar por cliente
  - Al hacer click: Abrir modal de revisión
```

### 4.2 Modal: Revisar Pedido
```
Elementos:
  - Datos del cliente
  - Datos del pedido
  - Tabla de referencias
  - Observaciones
  - Total
  - Campo: Número de pedido
  - Botones:
    - [ASENTAR]
    - [RECHAZAR]
    - [DESCARGAR EXCEL]
    - [CERRAR]

Funcionalidad:
  - Obtener pedido: GET /api/pedidos-pendientes/:id
  - Llenar número de pedido
  - Al asentar: POST /api/pedidos-pendientes/:id/asentar
  - Al rechazar: POST /api/pedidos-pendientes/:id/rechazar
  - Descargar Excel: GET /api/pedidos-pendientes/:id/generar-excel
  - Actualizar lista
```

---

## FASE 5: TESTING

### 5.1 Testing Backend
```
Pruebas:
  ✓ Login vendedor
  ✓ Obtener correrías
  ✓ Obtener resumen correría
  ✓ Crear pedido
  ✓ Obtener pedidos
  ✓ Actualizar pedido
  ✓ Eliminar pedido
  ✓ Asentar pedido
  ✓ Rechazar pedido
  ✓ Generar Excel
  ✓ Validaciones
  ✓ Errores
```

### 5.2 Testing PWA
```
Pruebas:
  ✓ Login
  ✓ Selector correría
  ✓ Resumen correría
  ✓ Tomar pedido
  ✓ Validar porcentajes
  ✓ Guardar en IndexedDB
  ✓ Ver pedidos
  ✓ Detalles pedido
  ✓ Sincronización
  ✓ Offline-first
  ✓ Notificaciones
```

### 5.3 Testing Interfaz de Revisión
```
Pruebas:
  ✓ Ver lista de pendientes
  ✓ Filtrar pedidos
  ✓ Abrir modal
  ✓ Asentar pedido
  ✓ Rechazar pedido
  ✓ Descargar Excel
  ✓ Actualizar lista
```

---

## 📊 TIMELINE

```
Fase 0 (Cloudflare): 30 min
Fase 1 (BD): 30 min
Fase 2 (Backend): 4-5 horas
Fase 3 (PWA): 10-12 horas
Fase 4 (Interfaz): 2-3 horas
Fase 5 (Testing): 2-3 horas

TOTAL: 19-24 horas (2-3 días)
```

---

## ✅ CHECKLIST

```
FASE 0:
  □ Crear cuenta en Cloudflare
  □ Instalar cloudflared
  □ Autenticarse
  □ Crear túnel
  □ Configurar config.yml
  □ Ejecutar túnel
  □ Verificar HTTPS
  □ Ejecutar en producción

FASE 1:
  □ Crear tabla pedidos_pendientes
  □ Crear tabla pedidos_pendientes_items
  □ Modificar tabla users (agregar role)
  □ Modificar tabla orders (agregar 3 campos)

FASE 2:
  □ Endpoint login-vendedor
  □ Endpoints correrías
  □ Endpoints pedidos (CRUD)
  □ Endpoints asentar/rechazar
  □ Endpoint generar Excel
  □ Endpoints clientes
  □ Endpoints referencias

FASE 3:
  □ Pantalla Login
  □ Pantalla Selector Correría
  □ Pantalla Resumen Correría
  □ Pantalla Tomar Pedido
  □ Pantalla Ver Pedidos
  □ Pantalla Detalles Pedido
  □ Service Worker
  □ IndexedDB
  □ Sincronización
  □ Manifest.json

FASE 4:
  □ Pantalla Lista Pendientes
  □ Modal Revisar Pedido
  □ Integración con sistema actual

FASE 5:
  □ Testing Backend
  □ Testing PWA
  □ Testing Interfaz
```

---

## 🚀 PRÓXIMOS PASOS

1. Confirmar SPEC
2. Comenzar Fase 1 (BD)
3. Continuar con Fase 2 (Backend)
4. Continuar con Fase 3 (PWA)
5. Continuar con Fase 4 (Interfaz)
6. Finalizar con Fase 5 (Testing)
