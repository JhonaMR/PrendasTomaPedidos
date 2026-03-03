# 📋 ESPECIFICACIÓN: INTERFAZ DE REVISIÓN DE PEDIDOS

## 🎯 OBJETIVO

Crear una interfaz donde tú puedas revisar los pedidos que llegan de los vendedores, aprobarlos (asentarlos en orders) o rechazarlos.

---

## 1️⃣ FLUJO DE DATOS: PWA → REVISIÓN → ORDERS

### Paso 1: Vendedor toma pedido en PWA
```
Datos guardados en pedidos_pendientes:
  - vendedor_id
  - cliente_id
  - correria_id
  - porcentaje_of
  - porcentaje_rm
  - contacto
  - zona
  - celular
  - correo_admin
  - correo_factura
  - inicio_despacho
  - fin_despacho
  - observaciones (JSON)
  - estado = "pendiente"

Datos guardados en pedidos_pendientes_items:
  - referencia_id
  - cantidad_s (talla S)
  - cantidad_m (talla M)
  - cantidad_l (talla L)
  - cantidad_xl (talla XL)
  - cantidad_2xl (talla 2XL)
  - cantidad_3xl (talla 3XL)
  - precio_unitario
  - novedad
```

### Paso 2: Sincronización
```
Vendedor tiene conexión
    ↓
Datos se envían a servidor
    ↓
Estado cambia a "enviado"
    ↓
Tú recibes notificación
```

### Paso 3: Tú revisas en tu interfaz
```
Ves lista de pedidos en estado "enviado"
    ↓
Haces click en uno
    ↓
Se abre modal de revisión
    ↓
Ves todos los datos
    ↓
Llenas número de pedido (M4)
    ↓
Click [ASENTAR] o [RECHAZAR]
```

### Paso 4: Si ASENTAR
```
Sistema crea en tabla orders:
  - id (UUID)
  - client_id (del pedido)
  - seller_id (del pedido)
  - correria_id (del pedido)
  - total_value (suma de items)
  - created_at (fecha actual)
  - settled_by (tu usuario)
  - order_number (que tú llenaste)

Sistema crea en tabla order_items:
  - order_id (FK a orders)
  - reference (referencia_id)
  - quantity (suma de tallas: S+M+L+XL+2XL+3XL)

Sistema actualiza pedidos_pendientes:
  - estado = "procesado"
  - updated_at (fecha actual)

Vendedor ve:
  - Estado actualizado a "✅ Procesado"
```

### Paso 5: Si RECHAZAR
```
Sistema actualiza pedidos_pendientes:
  - estado = "rechazado"
  - updated_at (fecha actual)

Vendedor ve:
  - Estado actualizado a "❌ Rechazado"
  - Puede eliminar el pedido
```

---

## 2️⃣ MODIFICACIONES A TABLA ORDERS (MÍNIMAS)

### Campos a AGREGAR a tabla orders
```
Solo 3 campos nuevos:
  - porcentaje_of (INTEGER): 0-100
  - porcentaje_rm (INTEGER): 0-100
  - pedido_pendiente_id (TEXT): FK a pedidos_pendientes.id (para auditoría)
```

### Estructura completa de orders (después)
```
CAMPOS EXISTENTES (sin cambios):
- id (TEXT) [PK]
- client_id (TEXT) [NOT NULL]
- seller_id (TEXT) [NOT NULL]
- correria_id (TEXT) [NOT NULL]
- total_value (REAL) [NOT NULL]
- created_at (TEXT) [NOT NULL]
- settled_by (TEXT) [NOT NULL]
- order_number (INTEGER)

CAMPOS NUEVOS (solo 3):
- porcentaje_of (INTEGER)
- porcentaje_rm (INTEGER)
- pedido_pendiente_id (TEXT) [FK pedidos_pendientes]
```

### Nota importante
```
Los otros datos (contacto, zona, celular, correos, fechas, observaciones)
quedan en tabla pedidos_pendientes y se obtienen mediante la relación
pedido_pendiente_id cuando sea necesario.
```

---

## 3️⃣ MANEJO DE CANTIDADES POR TALLA

### En PWA (Vendedor ingresa)
```
Referencia: 12129
Talla S (2/4): 10
Talla M (6/8): 15
Talla L (10/12): 20
Talla XL (14/16): 5
Talla 2XL: 0
Talla 3XL: 0

Se guarda en pedidos_pendientes_items:
  - cantidad_s: 10
  - cantidad_m: 15
  - cantidad_l: 20
  - cantidad_xl: 5
  - cantidad_2xl: 0
  - cantidad_3xl: 0
```

### En tu interfaz (Revisión)
```
Ves:
  Referencia: 12129 - CROPTO MULTICOLORES
  Cantidad total: 50 unidades
  Precio: $27,900 c/u
  Subtotal: $1,395,000

NO ves el desglose por talla (solo total)
```

### En Excel (Impresión)
```
Ves:
  Referencia: 12129
  Descripción: CROPTO MULTICOLORES
  S: 10 | M: 15 | L: 20 | XL: 5 | 2XL: 0 | 3XL: 0
  Unidades: 50
  Precio: $27,900
  Total: $1,395,000

SÍ ves el desglose por talla
```

### En tabla order_items (BD)
```
Se guarda:
  - reference: 12129
  - quantity: 50 (suma de todas las tallas)

NO se guarda el desglose por talla
(El desglose solo está en pedidos_pendientes_items para el Excel)
```

---

## 4️⃣ PANTALLA: LISTA DE PEDIDOS PENDIENTES

### Vista general
```
┌─────────────────────────────────────────────────────┐
│  📋 Pedidos Pendientes de Revisión                 │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Filtros:                                           │
│  [Todas las correrías ▼] [Todos los vendedores ▼] │
│  [BUSCAR]                                           │
│                                                     │
│  Pedidos: 5                                         │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ 1. Almacén La 14                            │   │
│  │    Vendedor: John Efrain Bolivar           │   │
│  │    Correría: Inicio de año                 │   │
│  │    Total: $1,395,000                        │   │
│  │    Fecha: 02/03/2024 10:30                 │   │
│  │    [REVISAR]                                │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │ 2. Almacén 20                               │   │
│  │    Vendedor: Lina Pulgarin                 │   │
│  │    Correría: Madres                        │   │
│  │    Total: $2,100,000                        │   │
│  │    Fecha: 02/03/2024 09:15                 │   │
│  │    [REVISAR]                                │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ... más pedidos ...                               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Datos mostrados
- Nombre del cliente
- Vendedor
- Correría
- Total del pedido
- Fecha de creación
- Botón [REVISAR]

---

## 5️⃣ MODAL: REVISAR PEDIDO

### Estructura del modal
```
┌──────────────────────────────────────────────────────┐
│  Revisar Pedido - Almacén La 14                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│  DATOS DEL CLIENTE:                                 │
│  ┌──────────────────────────────────────────────┐   │
│  │ Cliente: Almacén La 14                       │   │
│  │ NIT: 901509626                               │   │
│  │ Dirección: CL 13 # 19 - 79 BRR CENTRO       │   │
│  │ Ciudad: ACACIAS                              │   │
│  │ Contacto: Juan Pérez                         │   │
│  │ Zona: Zona 1                                 │   │
│  │ Celular: 3001234567                          │   │
│  │ Correo Admin: admin@example.com              │   │
│  │ Correo Factura: invoice@example.com          │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  DATOS DEL PEDIDO:                                  │
│  ┌──────────────────────────────────────────────┐   │
│  │ Vendedor: John Efrain Bolivar               │   │
│  │ Correría: Inicio de año (2026)              │   │
│  │ Inicio Despacho: 15/03/2024                 │   │
│  │ Fin Despacho: 20/03/2024                    │   │
│  │ Porcentaje OF: 60%                           │   │
│  │ Porcentaje RM: 40%                           │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  REFERENCIAS:                                       │
│  ┌──────────────────────────────────────────────┐   │
│  │ 1. Ref: 12129 - CROPTO MULTICOLORES         │   │
│  │    Cantidad: 50 unidades                     │   │
│  │    Precio: $27,900 c/u                       │   │
│  │    Subtotal: $1,395,000                      │   │
│  │                                              │   │
│  │ 2. Ref: 12366 - CROP TOP SRL                │   │
│  │    Cantidad: 30 unidades                     │   │
│  │    Precio: $19,900 c/u                       │   │
│  │    Subtotal: $597,000                        │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  OBSERVACIONES:                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │ - Urgente                                    │   │
│  │ - Entregar antes del viernes                 │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  TOTAL: $1,992,000                                  │
│                                                      │
│  NÚMERO DE PEDIDO:                                  │
│  [_________________]  (lo llenas tú)               │
│                                                      │
│  [ASENTAR] [RECHAZAR] [DESCARGAR EXCEL] [CERRAR]  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Secciones del modal

#### 1. Datos del Cliente
```
- Cliente (nombre)
- NIT
- Dirección
- Ciudad
- Contacto
- Zona
- Celular
- Correo Administración
- Correo Factura
```

#### 2. Datos del Pedido
```
- Vendedor
- Correría
- Inicio Despacho
- Fin Despacho
- Porcentaje OF
- Porcentaje RM
```

#### 3. Referencias
```
Para cada referencia:
  - Número de referencia
  - Descripción
  - Cantidad total (suma de tallas)
  - Precio unitario
  - Subtotal (cantidad × precio)
```

#### 4. Observaciones
```
Lista de observaciones (0-3)
```

#### 5. Total
```
Suma de todos los subtotales
```

#### 6. Número de Pedido
```
Campo de texto donde tú llenas el número
(Este es el que va en celda M4 del Excel)
```

---

## 6️⃣ ACCIONES EN EL MODAL

### Botón [ASENTAR]
```
1. Valida que número de pedido esté lleno
2. Crea registro en tabla orders:
   - id: UUID
   - client_id: del pedido
   - seller_id: del pedido
   - correria_id: del pedido
   - total_value: suma de items
   - created_at: fecha actual
   - settled_by: tu usuario
   - order_number: el que tú llenaste
   - porcentaje_of: del pedido
   - porcentaje_rm: del pedido
   - contacto: del pedido
   - zona: del pedido
   - celular: del pedido
   - correo_admin: del pedido
   - correo_factura: del pedido
   - inicio_despacho: del pedido
   - fin_despacho: del pedido
   - observaciones: del pedido (JSON)
   - pedido_pendiente_id: del pedido (para auditoría)

3. Crea registros en tabla order_items:
   Para cada referencia:
   - order_id: el que se creó
   - reference: número de referencia
   - quantity: suma de tallas (S+M+L+XL+2XL+3XL)

4. Actualiza pedidos_pendientes:
   - estado: "procesado"
   - updated_at: fecha actual

5. Muestra confirmación
6. Cierra modal
7. Actualiza lista de pedidos
8. Vendedor ve estado actualizado
```

### Botón [RECHAZAR]
```
1. Actualiza pedidos_pendientes:
   - estado: "rechazado"
   - updated_at: fecha actual

2. Muestra confirmación
3. Cierra modal
4. Actualiza lista de pedidos
5. Vendedor ve estado actualizado
```

### Botón [DESCARGAR EXCEL]
```
1. Obtiene datos del pedido
2. Genera Excel con estructura completa
3. Incluye desglose por talla
4. Descarga archivo
```

### Botón [CERRAR]
```
1. Cierra modal sin hacer cambios
```

---

## 7️⃣ ENDPOINT PARA ASENTAR PEDIDO

### Endpoint
```
POST /api/pedidos-pendientes/:id/asentar
```

### Body
```json
{
  "order_number": 001,
  "settled_by": "Admin Principal"
}
```

### Proceso en backend
```
1. Obtener pedido de pedidos_pendientes
2. Obtener items de pedidos_pendientes_items
3. Validar que número de pedido esté lleno
4. Crear registro en orders
5. Crear registros en order_items
6. Actualizar estado en pedidos_pendientes
7. Retornar confirmación
```

### Response
```json
{
  "success": true,
  "order_id": "mlpjb52vm14ymzwrr",
  "order_number": 001,
  "message": "Pedido asentado correctamente"
}
```

---

## 8️⃣ ENDPOINT PARA RECHAZAR PEDIDO

### Endpoint
```
POST /api/pedidos-pendientes/:id/rechazar
```

### Body
```json
{
  "reason": "Datos incompletos" (opcional)
}
```

### Proceso en backend
```
1. Obtener pedido de pedidos_pendientes
2. Actualizar estado a "rechazado"
3. Guardar razón (si la hay)
4. Retornar confirmación
```

### Response
```json
{
  "success": true,
  "message": "Pedido rechazado correctamente"
}
```

---

## 9️⃣ INTEGRACIÓN CON SISTEMA ACTUAL

### Cambios necesarios en BD
```
1. Agregar campos a tabla orders (ver sección 2)
2. Crear tabla pedidos_pendientes (nueva)
3. Crear tabla pedidos_pendientes_items (nueva)
4. Agregar rol "vendedor" a tabla users
```

### Cambios en tu interfaz actual
```
1. Agregar sección "Pedidos Pendientes de Revisión"
2. Agregar modal de revisión
3. Agregar endpoints para asentar/rechazar
4. Integrar con tu sistema de notificaciones
```

### Compatibilidad
```
✓ Los pedidos asentados van a tabla orders (igual que antes)
✓ Los items van a order_items (igual que antes)
✓ Solo se agregan campos adicionales a orders
✓ No afecta pedidos existentes
✓ Totalmente compatible con tu sistema actual
```

---

## 🔟 FLUJO VISUAL COMPLETO

```
VENDEDOR (PWA)
  ├─ Toma pedido
  ├─ Llena datos
  ├─ Valida porcentajes
  └─ Guarda y sincroniza
    ↓
SERVIDOR
  ├─ Recibe pedido
  ├─ Guarda en pedidos_pendientes
  ├─ Guarda items en pedidos_pendientes_items
  ├─ Actualiza estado a "enviado"
  └─ Notifica al usuario
    ↓
TÚ (Interfaz de revisión)
  ├─ Ves lista de pedidos pendientes
  ├─ Haces click en uno
  ├─ Se abre modal con todos los datos
  ├─ Revisas información
  ├─ Llenas número de pedido
  ├─ Click [ASENTAR] o [RECHAZAR]
    ↓
SI ASENTAR:
  ├─ Crea en tabla orders
  ├─ Crea items en order_items
  ├─ Actualiza estado a "procesado"
  └─ Vendedor ve actualizado
    ↓
SI RECHAZAR:
  ├─ Actualiza estado a "rechazado"
  └─ Vendedor ve actualizado
    ↓
VENDEDOR (PWA)
  └─ Ve estado actualizado
```

---

## 1️⃣1️⃣ RESUMEN DE CAMBIOS

### En tabla orders (AGREGAR SOLO 3 CAMPOS)
```
- porcentaje_of
- porcentaje_rm
- pedido_pendiente_id
```

### Nuevas tablas
```
- pedidos_pendientes (PERMANENTE - no se elimina)
- pedidos_pendientes_items (PERMANENTE - no se elimina)
```

### Nuevos endpoints
```
- POST /api/pedidos-pendientes/:id/asentar
- POST /api/pedidos-pendientes/:id/rechazar
```

### Nueva interfaz
```
- Lista de pedidos pendientes
- Modal de revisión
- Botones [ASENTAR] [RECHAZAR] [DESCARGAR EXCEL]
```

---

## ✅ CONCLUSIÓN

### ¿Es viable?
✅ **SÍ, completamente viable**

### Cambios mínimos
✅ Solo agregar campos a orders
✅ Crear dos nuevas tablas
✅ Agregar nueva interfaz

### Compatibilidad
✅ Totalmente compatible con tu sistema actual
✅ No afecta pedidos existentes
✅ Integración limpia

### Timeline
- Modificar BD: 30 min
- Crear endpoints: 1 hora
- Crear interfaz: 2-3 horas
- Testing: 1 hora
- **Total: 4-5 horas**

---

## 📝 PRÓXIMOS PASOS

1. ✅ Confirmar especificación
2. ⏳ Modificar tabla orders
3. ⏳ Crear nuevas tablas
4. ⏳ Crear endpoints
5. ⏳ Crear interfaz de revisión
6. ⏳ Testing

