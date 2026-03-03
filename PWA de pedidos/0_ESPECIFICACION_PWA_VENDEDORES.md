# 📱 ESPECIFICACIÓN: PWA TOMA DE PEDIDOS VENDEDORES

## 🎯 OBJETIVO

Crear una Progressive Web App que permita a vendedores tomar pedidos offline, sincronizarlos cuando tengan conexión, y que puedan ver el estado de sus pedidos.

---

## 1️⃣ AUTENTICACIÓN

### Nuevo Rol: "vendedor"
- Rol exclusivo para el sistema de toma de pedidos
- No tiene acceso al resto del sistema
- Solo puede usar la PWA de toma de pedidos

### Tabla: users (Estructura existente)
```
Campos:
  - id (TEXT): ID único
  - name (TEXT): Nombre del vendedor
  - login_code (TEXT): Código de login (ej: VEN001)
  - pin_hash (TEXT): PIN hasheado
  - role (TEXT): "vendedor" (nuevo rol)
  - active (INTEGER): 1 = activo, 0 = inactivo
  - created_at (DATETIME)
  - updated_at (DATETIME)
```

### Flujo de Login
```
1. Vendedor abre PWA: https://pedidos.tudominio.com
2. Ve pantalla de login
3. Ingresa:
   - Usuario (login_code)
   - PIN (4-6 dígitos)
4. Sistema valida contra tabla users
5. Si es correcto y role = "vendedor":
   - Genera JWT token
   - Guarda en localStorage
   - Redirige a selector de correría
6. Si es incorrecto:
   - Muestra error
   - Permite reintentar
```

### Validaciones
```
✓ Usuario existe en BD
✓ PIN es correcto
✓ Usuario tiene role = "vendedor"
✓ Usuario está activo (active = 1)
✓ Token expira en 24 horas
```

---

## 2️⃣ PANTALLA PRINCIPAL (Después del login)

### Selector de Correría
```
┌─────────────────────────────────────┐
│  🏢 PLOW - Tomar Pedidos           │
│  Bienvenido: John Efrain Bolivar   │
├─────────────────────────────────────┤
│                                     │
│  Selecciona una correría:           │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ Inicio de año (2026)        │   │
│  │ 5 pedidos registrados       │   │
│  │ [SELECCIONAR]               │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ Madres (2026)               │   │
│  │ 2 pedidos registrados       │   │
│  │ [SELECCIONAR]               │   │
│  └─────────────────────────────┘   │
│                                     │
│  [CERRAR SESIÓN]                    │
│                                     │
└─────────────────────────────────────┘
```

### Datos mostrados
- Nombre de la correría
- Año de la correría
- **Cantidad de pedidos de esa correría** (conteo de pedidos_pendientes donde correria_id = X)

---

## 3️⃣ PANTALLA DE RESUMEN DE CORRERÍA

### Después de seleccionar correría
```
┌─────────────────────────────────────┐
│  📊 Resumen - Inicio de año (2026) │
├─────────────────────────────────────┤
│                                     │
│  Pedidos registrados: 5             │
│                                     │
│  Estado de tus pedidos:             │
│  ┌─────────────────────────────┐   │
│  │ ⏳ Pendiente de envío: 2    │   │
│  │ 📤 Enviado (esperando): 2   │   │
│  │ ✅ Pedido Procesado: 1      │   │
│  └─────────────────────────────┘   │
│                                     │
│  [+ TOMAR NUEVO PEDIDO]             │
│  [VER MIS PEDIDOS]                  │
│  [CAMBIAR CORRERÍA]                 │
│                                     │
└─────────────────────────────────────┘
```

### Datos mostrados
- **Pedidos registrados**: COUNT(*) de pedidos_pendientes donde correria_id = X y vendedor_id = usuario
- **Pendiente de envío**: COUNT(*) donde estado = "pendiente"
- **Enviado (esperando)**: COUNT(*) donde estado = "enviado"
- **Pedido Procesado**: COUNT(*) donde estado = "procesado"

### Estados de pedidos
```
1. "pendiente" - Guardado localmente, no sincronizado
2. "enviado" - Sincronizado, esperando revisión del usuario
3. "procesado" - Asentado en tabla orders (pedido aprobado)
4. "rechazado" - Rechazado por el usuario
```

---

## 4️⃣ PANTALLA: TOMAR NUEVO PEDIDO

### Flujo
```
[+ TOMAR NUEVO PEDIDO]
    ↓
Abre formulario de pedido
    ↓
Vendedor llena datos
    ↓
Valida porcentajes (OF + RM = 100%)
    ↓
[GUARDAR PEDIDO]
    ↓
Se guarda en IndexedDB
    ↓
Se intenta sincronizar
    ↓
Vuelve a pantalla de resumen
```

### Formulario (igual a especificación anterior)
```
- Cliente (dropdown, obtiene de BD)
- Contacto
- Zona
- Celular
- Correo Administración
- Correo Factura
- Inicio Despacho
- Fin Despacho
- Porcentaje OF (validar suma = 100%)
- Porcentaje RM (validar suma = 100%)
- Referencias (tabla con tallas)
- Observaciones (0-3)
```

---

## 5️⃣ PANTALLA: VER MIS PEDIDOS

### Lista de pedidos
```
┌─────────────────────────────────────┐
│  📦 Mis Pedidos - Inicio de año    │
├─────────────────────────────────────┤
│                                     │
│  1. Almacén La 14                   │
│     Estado: ⏳ Pendiente de envío   │
│     Fecha: 02/03/2024               │
│     [VER DETALLES]                  │
│                                     │
│  2. Almacén 20                      │
│     Estado: 📤 Enviado              │
│     Fecha: 02/03/2024               │
│     [VER DETALLES]                  │
│                                     │
│  3. Almacén 30                      │
│     Estado: ✅ Procesado            │
│     Fecha: 01/03/2024               │
│     [VER DETALLES]                  │
│                                     │
│  [VOLVER]                           │
│                                     │
└─────────────────────────────────────┘
```

### Datos mostrados
- Nombre del cliente
- Estado del pedido (con icono)
- Fecha de creación
- Botón para ver detalles

### Estados con iconos
```
⏳ Pendiente de envío - Guardado localmente
📤 Enviado (esperando) - Sincronizado, esperando revisión
✅ Pedido Procesado - Asentado en orders
❌ Rechazado - Rechazado por usuario
```

---

## 6️⃣ PANTALLA: DETALLES DEL PEDIDO

### Modal/Página de detalles
```
┌─────────────────────────────────────┐
│  Detalles del Pedido                │
├─────────────────────────────────────┤
│                                     │
│  Cliente: Almacén La 14             │
│  Estado: ⏳ Pendiente de envío      │
│  Fecha: 02/03/2024                  │
│                                     │
│  REFERENCIAS:                       │
│  ┌─────────────────────────────┐   │
│  │ 12129: CROPTO MULTICOLORES  │   │
│  │ S: 10 | M: 15 | L: 20       │   │
│  │ XL: 5 | 2XL: 0 | 3XL: 0    │   │
│  │ Total: 50 unidades          │   │
│  │ Precio: $27,900 c/u         │   │
│  │ Subtotal: $1,395,000        │   │
│  └─────────────────────────────┘   │
│                                     │
│  Total Pedido: $1,395,000           │
│                                     │
│  [EDITAR] [ELIMINAR] [VOLVER]      │
│                                     │
└─────────────────────────────────────┘
```

### Acciones según estado
```
Si estado = "pendiente":
  - [EDITAR] - Permite modificar
  - [ELIMINAR] - Permite eliminar
  - [SINCRONIZAR] - Intenta enviar

Si estado = "enviado":
  - [VER] - Solo lectura
  - [DESCARGAR EXCEL] - Descarga para imprimir

Si estado = "procesado":
  - [VER] - Solo lectura
  - [DESCARGAR EXCEL] - Descarga para imprimir

Si estado = "rechazado":
  - [VER] - Solo lectura
  - [ELIMINAR] - Permite eliminar
```

---

## 7️⃣ SINCRONIZACIÓN

### Automática
```
Cuando vendedor:
  - Toma un pedido
  - Edita un pedido
  - Conecta a internet
  
Sistema:
  - Detecta conexión
  - Obtiene pedidos no sincronizados de IndexedDB
  - Envía a servidor
  - Marca como sincronizados
  - Muestra notificación
```

### Manual
```
Botón: [SINCRONIZAR AHORA]
  - Intenta enviar todos los pedidos pendientes
  - Muestra resultado
```

### Indicadores
```
✅ Conectado - Sincronización automática activa
⚠️ Sin conexión - Datos guardados localmente
🔄 Sincronizando... - En proceso
✓ Sincronizado - Completado
```

---

## 8️⃣ TABLA: pedidos_pendientes (Nueva)

### Estructura
```
Campos:
  - id (UUID): ID único del pedido
  - vendedor_id (TEXT): FK a users.id
  - cliente_id (TEXT): FK a clients.id
  - correria_id (TEXT): FK a correrias.id
  - porcentaje_of (INTEGER): 0-100
  - porcentaje_rm (INTEGER): 0-100
  - contacto (TEXT)
  - zona (TEXT)
  - celular (TEXT)
  - correo_admin (TEXT)
  - correo_factura (TEXT)
  - inicio_despacho (DATE)
  - fin_despacho (DATE)
  - observaciones (TEXT): JSON array
  - estado (TEXT): pendiente, enviado, procesado, rechazado
  - created_at (DATETIME)
  - updated_at (DATETIME)
  - sincronizado_en (DATETIME): NULL si no está sincronizado
```

### Validaciones
```
✓ porcentaje_of + porcentaje_rm = 100
✓ vendedor_id existe en users
✓ cliente_id existe en clients
✓ correria_id existe en correrias
✓ contacto no vacío
✓ zona no vacío
✓ celular no vacío
```

---

## 9️⃣ TABLA: pedidos_pendientes_items (Nueva)

### Estructura
```
Campos:
  - id (INTEGER): ID único
  - pedido_id (TEXT): FK a pedidos_pendientes.id
  - referencia_id (TEXT): FK a product_references.id
  - cantidad_s (INTEGER): Talla S (2/4)
  - cantidad_m (INTEGER): Talla M (6/8)
  - cantidad_l (INTEGER): Talla L (10/12)
  - cantidad_xl (INTEGER): Talla XL (14/16)
  - cantidad_2xl (INTEGER): Talla 2XL
  - cantidad_3xl (INTEGER): Talla 3XL
  - precio_unitario (REAL): Precio (puede ser diferente al de BD)
  - novedad (TEXT): Sí/No
  - created_at (DATETIME)
```

### Validaciones
```
✓ pedido_id existe en pedidos_pendientes
✓ referencia_id existe en product_references
✓ Al menos una cantidad > 0
✓ precio_unitario > 0
```

---

## 🔟 ENDPOINTS NECESARIOS

### Autenticación
```
POST /api/auth/login-vendedor
  Body: { login_code, pin }
  Response: { token, user }

POST /api/auth/logout
  Response: { success }
```

### Correrías
```
GET /api/correrias
  Response: [{ id, name, year }]

GET /api/correrias/:id/resumen
  Response: {
    correria: { id, name, year },
    total_pedidos: 5,
    pendiente: 2,
    enviado: 2,
    procesado: 1
  }
```

### Pedidos
```
POST /api/pedidos-pendientes
  Body: { pedido con items }
  Response: { id, estado }

GET /api/pedidos-pendientes
  Query: ?correria_id=X&vendedor_id=Y
  Response: [{ pedido }]

GET /api/pedidos-pendientes/:id
  Response: { pedido con items }

PUT /api/pedidos-pendientes/:id
  Body: { datos actualizados }
  Response: { pedido }

DELETE /api/pedidos-pendientes/:id
  Response: { success }

POST /api/pedidos-pendientes/batch
  Body: { pedidos: [...] }
  Response: { ids: [...] }

GET /api/pedidos-pendientes/:id/generar-excel
  Response: Archivo Excel descargable
```

### Clientes
```
GET /api/clients
  Response: [{ id, name, nit, address, city }]

GET /api/clients/:id
  Response: { id, name, nit, address, city }
```

### Referencias
```
GET /api/product-references
  Query: ?correria_id=X
  Response: [{ id, description, price }]

GET /api/product-references/:id
  Response: { id, description, price }
```

---

## 1️⃣1️⃣ FLUJO COMPLETO

### 1. Vendedor abre PWA
```
https://pedidos.tudominio.com
    ↓
Pantalla de login
```

### 2. Login
```
Ingresa usuario y PIN
    ↓
Sistema valida contra BD (users)
    ↓
Si es correcto y role = "vendedor":
  - Genera JWT token
  - Guarda en localStorage
  - Redirige a selector de correría
```

### 3. Selecciona correría
```
Ve lista de correrías
    ↓
Selecciona una
    ↓
Sistema obtiene resumen:
  - Total de pedidos
  - Pendientes
  - Enviados
  - Procesados
    ↓
Pantalla de resumen
```

### 4. Toma nuevo pedido
```
Click [+ TOMAR NUEVO PEDIDO]
    ↓
Abre formulario
    ↓
Llena datos
    ↓
Valida porcentajes (OF + RM = 100%)
    ↓
Click [GUARDAR]
    ↓
Se guarda en IndexedDB
    ↓
Se intenta sincronizar
    ↓
Vuelve a resumen
```

### 5. Sincronización
```
Si hay conexión:
  - Envía a servidor
  - Marca como "enviado"
  - Muestra notificación

Si no hay conexión:
  - Guarda localmente
  - Estado = "pendiente"
  - Intenta sincronizar cuando hay conexión
```

### 6. Tú revisas en tu interfaz
```
Ves pedido en estado "enviado"
    ↓
Revisas datos
    ↓
Click [ASENTAR] o [RECHAZAR]
    ↓
Si ASENTAR:
  - Crea registro en tabla orders
  - Crea items en order_items
  - Actualiza estado a "procesado"
  - Vendedor ve estado actualizado

Si RECHAZAR:
  - Actualiza estado a "rechazado"
  - Vendedor ve estado actualizado
```

### 7. Vendedor ve estado actualizado
```
Abre "VER MIS PEDIDOS"
    ↓
Ve estado del pedido:
  - ⏳ Pendiente de envío
  - 📤 Enviado (esperando)
  - ✅ Pedido Procesado
  - ❌ Rechazado
```

---

## 1️⃣2️⃣ VALIDACIONES

### En PWA (antes de guardar)
```
✓ Cliente seleccionado
✓ Porcentaje OF + RM = 100%
✓ Al menos una referencia
✓ Cada referencia tiene cantidad
✓ Cada referencia tiene precio
✓ Contacto no vacío
✓ Zona no vacío
✓ Celular no vacío
```

### En Backend (al recibir)
```
✓ Usuario es vendedor
✓ Token válido
✓ Porcentaje OF + RM = 100%
✓ Cliente existe
✓ Correría existe
✓ Referencias existen
✓ Cantidades > 0
```

---

## 1️⃣3️⃣ SEGURIDAD

### Autenticación
```
✓ JWT token con expiración 24h
✓ PIN hasheado en BD
✓ Solo usuarios con role = "vendedor"
```

### Autorización
```
✓ Vendedor solo ve sus propios pedidos
✓ Vendedor solo ve correrías activas
✓ Vendedor solo ve referencias de su correría
```

### Datos
```
✓ HTTPS automático (Cloudflare)
✓ Validación en backend
✓ Encriptación end-to-end
```

---

## ✅ RESUMEN

### ¿Es viable?
✅ **SÍ, completamente viable**

### Componentes necesarios:
1. ✅ Nuevo rol "vendedor" en tabla users
2. ✅ Dos nuevas tablas (pedidos_pendientes, pedidos_pendientes_items)
3. ✅ Endpoints de autenticación
4. ✅ Endpoints de correrías con resumen
5. ✅ Endpoints de pedidos (CRUD)
6. ✅ PWA con login, selector de correría, resumen, formulario
7. ✅ Sincronización offline-first
8. ✅ Estados de pedidos (pendiente, enviado, procesado, rechazado)
9. ✅ Generación de Excel

### Timeline estimado:
- Backend: 4-5 horas
- PWA: 10-12 horas
- Testing: 2-3 horas
- **Total: 16-20 horas (2-3 días)**

---

## 📝 PRÓXIMOS PASOS

1. ✅ Confirmar especificación
2. ⏳ Crear tablas en BD
3. ⏳ Crear endpoints en backend
4. ⏳ Crear PWA
5. ⏳ Testing y ajustes

