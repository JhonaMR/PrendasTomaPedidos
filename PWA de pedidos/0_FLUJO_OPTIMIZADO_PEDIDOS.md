# 📊 FLUJO OPTIMIZADO: PEDIDOS PENDIENTES → ORDERS

## 🎯 NUEVA ESTRATEGIA

**NO eliminar pedidos_pendientes al asentar**

En su lugar:
- Mantener pedidos_pendientes con todos los datos
- Crear relación FK en orders
- Agregar SOLO porcentaje_of y porcentaje_rm a orders
- Desglose por talla queda en pedidos_pendientes_items

---

## 1️⃣ ESTRUCTURA DE TABLAS (OPTIMIZADA)

### Tabla: pedidos_pendientes (PERMANENTE)
```
Campos:
  - id (UUID) [PK]
  - vendedor_id (TEXT) [FK users]
  - cliente_id (TEXT) [FK clients]
  - correria_id (TEXT) [FK correrias]
  - porcentaje_of (INTEGER)
  - porcentaje_rm (INTEGER)
  - contacto (TEXT)
  - zona (TEXT)
  - celular (TEXT)
  - correo_admin (TEXT)
  - correo_factura (TEXT)
  - inicio_despacho (DATE)
  - fin_despacho (DATE)
  - observaciones (TEXT) [JSON]
  - estado (TEXT): pendiente, enviado, procesado, rechazado
  - created_at (DATETIME)
  - updated_at (DATETIME)
  - sincronizado_en (DATETIME)
  - order_id (TEXT) [FK orders] ← NUEVO: relación con orders
```

### Tabla: pedidos_pendientes_items (PERMANENTE)
```
Campos:
  - id (INTEGER) [PK]
  - pedido_id (TEXT) [FK pedidos_pendientes]
  - referencia_id (TEXT) [FK product_references]
  - cantidad_s (INTEGER)
  - cantidad_m (INTEGER)
  - cantidad_l (INTEGER)
  - cantidad_xl (INTEGER)
  - cantidad_2xl (INTEGER)
  - cantidad_3xl (INTEGER)
  - precio_unitario (REAL)
  - novedad (TEXT)
  - created_at (DATETIME)
```

### Tabla: orders (CAMBIOS MÍNIMOS)
```
Campos EXISTENTES:
  - id (TEXT) [PK]
  - client_id (TEXT) [NOT NULL]
  - seller_id (TEXT) [NOT NULL]
  - correria_id (TEXT) [NOT NULL]
  - total_value (REAL) [NOT NULL]
  - created_at (TEXT) [NOT NULL]
  - settled_by (TEXT) [NOT NULL]
  - order_number (INTEGER)

Campos NUEVOS (solo 2):
  - porcentaje_of (INTEGER) ← NUEVO
  - porcentaje_rm (INTEGER) ← NUEVO
  - pedido_pendiente_id (TEXT) [FK pedidos_pendientes] ← NUEVO (para auditoría)
```

### Tabla: order_items (SIN CAMBIOS)
```
Campos (igual que ahora):
  - id (INTEGER) [PK]
  - order_id (TEXT) [NOT NULL]
  - reference (TEXT) [NOT NULL]
  - quantity (INTEGER) [NOT NULL]
```

---

## 2️⃣ VENTAJAS DE ESTE FLUJO

### ✅ **Cambios mínimos en BD**
```
Solo agregar 3 campos a orders:
  - porcentaje_of
  - porcentaje_rm
  - pedido_pendiente_id

NO agregar:
  - contacto
  - zona
  - celular
  - correo_admin
  - correo_factura
  - inicio_despacho
  - fin_despacho
  - observaciones
```

### ✅ **Datos siempre disponibles**
```
Desglose por talla:
  - Siempre en pedidos_pendientes_items
  - Disponible para Excel
  - Disponible para auditoría
  - Disponible para historial
```

### ✅ **Auditoría completa**
```
Puedes ver:
  - Qué datos ingresó el vendedor (pedidos_pendientes)
  - Qué datos se asentaron (orders)
  - Diferencias entre ambos
  - Historial completo
```

### ✅ **Relación clara**
```
orders.pedido_pendiente_id → pedidos_pendientes.id
    ↓
Puedes obtener todos los datos del pedido original
    ↓
Puedes obtener desglose por talla
    ↓
Puedes generar Excel en cualquier momento
```

---

## 3️⃣ FLUJO COMPLETO (OPTIMIZADO)

### Paso 1: Vendedor toma pedido en PWA
```
Se guarda en pedidos_pendientes:
  - id: "ped-001"
  - vendedor_id: "mlia6gb0u2bhftxam"
  - cliente_id: "300"
  - correria_id: "mljjqn48zbxhtg0yw"
  - porcentaje_of: 60
  - porcentaje_rm: 40
  - contacto: "Juan Pérez"
  - zona: "Zona 1"
  - celular: "3001234567"
  - correo_admin: "admin@example.com"
  - correo_factura: "invoice@example.com"
  - inicio_despacho: "2024-03-15"
  - fin_despacho: "2024-03-20"
  - observaciones: ["Urgente"]
  - estado: "pendiente"
  - order_id: NULL ← Aún no asentado

Se guarda en pedidos_pendientes_items:
  - pedido_id: "ped-001"
  - referencia_id: "12129"
  - cantidad_s: 10
  - cantidad_m: 15
  - cantidad_l: 20
  - cantidad_xl: 5
  - cantidad_2xl: 0
  - cantidad_3xl: 0
  - precio_unitario: 27900
```

### Paso 2: Sincronización
```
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
Se abre modal
    ↓
Ves todos los datos (obtenidos de pedidos_pendientes)
    ↓
Llenas número de pedido
    ↓
Click [ASENTAR]
```

### Paso 4: Al asentar
```
1. Se crea en tabla orders:
   {
     id: "ord-xyz789",
     client_id: "300",
     seller_id: "mlia6gb0u2bhftxam",
     correria_id: "mljjqn48zbxhtg0yw",
     total_value: 1395000,
     created_at: "2024-03-02T10:35:00Z",
     settled_by: "Admin Principal",
     order_number: 1,
     porcentaje_of: 60,  ← NUEVO
     porcentaje_rm: 40,  ← NUEVO
     pedido_pendiente_id: "ped-001"  ← NUEVO (relación)
   }

2. Se crean en tabla order_items:
   {
     order_id: "ord-xyz789",
     reference: "12129",
     quantity: 50  ← Suma de tallas
   }

3. Se actualiza pedidos_pendientes:
   {
     id: "ped-001",
     estado: "procesado",
     order_id: "ord-xyz789",  ← Se guarda la relación
     updated_at: "2024-03-02T10:35:00Z"
   }

4. Vendedor ve estado actualizado a "✅ Procesado"
```

### Paso 5: Para generar Excel
```
1. Obtener pedido de pedidos_pendientes (por order_id)
2. Obtener items de pedidos_pendientes_items
3. Generar Excel con desglose por talla
4. Descargar
```

---

## 4️⃣ CONSULTAS ÚTILES

### Obtener pedido con todos sus datos
```sql
SELECT 
  o.*,
  pp.contacto,
  pp.zona,
  pp.celular,
  pp.correo_admin,
  pp.correo_factura,
  pp.inicio_despacho,
  pp.fin_despacho,
  pp.observaciones
FROM orders o
LEFT JOIN pedidos_pendientes pp ON o.pedido_pendiente_id = pp.id
WHERE o.id = 'ord-xyz789';
```

### Obtener desglose por talla de un pedido asentado
```sql
SELECT 
  ppi.*,
  pr.description,
  pr.price
FROM pedidos_pendientes_items ppi
JOIN product_references pr ON ppi.referencia_id = pr.id
WHERE ppi.pedido_id = (
  SELECT pedido_pendiente_id 
  FROM orders 
  WHERE id = 'ord-xyz789'
);
```

### Obtener todos los datos para Excel
```sql
SELECT 
  o.*,
  pp.contacto,
  pp.zona,
  pp.celular,
  pp.correo_admin,
  pp.correo_factura,
  pp.inicio_despacho,
  pp.fin_despacho,
  pp.observaciones,
  ppi.cantidad_s,
  ppi.cantidad_m,
  ppi.cantidad_l,
  ppi.cantidad_xl,
  ppi.cantidad_2xl,
  ppi.cantidad_3xl,
  pr.description
FROM orders o
LEFT JOIN pedidos_pendientes pp ON o.pedido_pendiente_id = pp.id
LEFT JOIN pedidos_pendientes_items ppi ON pp.id = ppi.pedido_id
LEFT JOIN product_references pr ON ppi.referencia_id = pr.id
WHERE o.id = 'ord-xyz789'
ORDER BY ppi.id;
```

---

## 5️⃣ MAPEO SIMPLIFICADO

### De PWA a Tu Interfaz
```
pedidos_pendientes (estado = "enviado")
    ↓
Tu interfaz de revisión
    ↓
Ves todos los datos (obtenidos de pedidos_pendientes)
```

### De Tu Interfaz a Orders
```
Tú llenas número de pedido
    ↓
Click [ASENTAR]
    ↓
Se crea en orders con:
  - Datos básicos (client_id, seller_id, correria_id, total_value)
  - Porcentajes (porcentaje_of, porcentaje_rm)
  - Relación (pedido_pendiente_id)
    ↓
Se crean items en order_items con:
  - Cantidad TOTAL (suma de tallas)
    ↓
Se actualiza pedidos_pendientes:
  - estado: "procesado"
  - order_id: "ord-xyz789"
```

### Para Excel
```
Obtener de pedidos_pendientes_items
    ↓
Mostrar desglose por talla
    ↓
Descargar
```

---

## 6️⃣ CAMBIOS EN TABLA ORDERS

### ANTES (estructura actual)
```
- id
- client_id
- seller_id
- correria_id
- total_value
- created_at
- settled_by
- order_number
```

### DESPUÉS (cambios mínimos)
```
- id
- client_id
- seller_id
- correria_id
- total_value
- created_at
- settled_by
- order_number
- porcentaje_of (NUEVO)
- porcentaje_rm (NUEVO)
- pedido_pendiente_id (NUEVO)
```

### Solo 3 campos nuevos
```
✓ porcentaje_of (INTEGER)
✓ porcentaje_rm (INTEGER)
✓ pedido_pendiente_id (TEXT) [FK]
```

---

## 7️⃣ VENTAJAS DE MANTENER pedidos_pendientes

### ✅ **Auditoría completa**
```
Puedes ver:
  - Qué ingresó el vendedor
  - Qué se asentó
  - Diferencias
  - Historial
```

### ✅ **Datos siempre disponibles**
```
Desglose por talla:
  - Para Excel
  - Para reportes
  - Para análisis
  - Para auditoría
```

### ✅ **Relación clara**
```
orders.pedido_pendiente_id → pedidos_pendientes.id
    ↓
Puedes obtener todos los datos originales
    ↓
Puedes regenerar Excel en cualquier momento
```

### ✅ **Cambios mínimos en BD**
```
Solo 3 campos nuevos en orders
    ↓
Máxima compatibilidad
    ↓
Mínimo impacto en sistema actual
```

### ✅ **Flexibilidad**
```
Si necesitas cambiar algo:
  - Tienes los datos originales
  - Puedes auditar
  - Puedes regenerar reportes
  - Puedes hacer análisis
```

---

## 8️⃣ ESTADOS DE PEDIDOS

### En pedidos_pendientes
```
- "pendiente": Guardado localmente en PWA
- "enviado": Sincronizado, esperando revisión
- "procesado": Asentado en orders
- "rechazado": Rechazado por usuario
```

### Relación con orders
```
Si estado = "procesado":
  - order_id está lleno
  - Existe registro en orders
  - Existe registro en order_items

Si estado = "rechazado":
  - order_id es NULL
  - NO existe registro en orders
  - Puede ser eliminado
```

---

## 9️⃣ ENDPOINT PARA ASENTAR (SIMPLIFICADO)

### Endpoint
```
POST /api/pedidos-pendientes/:id/asentar
```

### Body
```json
{
  "order_number": 1,
  "settled_by": "Admin Principal"
}
```

### Proceso en backend
```
1. Obtener pedido de pedidos_pendientes
2. Obtener items de pedidos_pendientes_items
3. Validar que número de pedido esté lleno
4. Calcular total_value (suma de items)
5. Crear registro en orders:
   {
     client_id: pedido.cliente_id,
     seller_id: pedido.vendedor_id,
     correria_id: pedido.correria_id,
     total_value: calculado,
     created_at: fecha actual,
     settled_by: usuario,
     order_number: número,
     porcentaje_of: pedido.porcentaje_of,
     porcentaje_rm: pedido.porcentaje_rm,
     pedido_pendiente_id: pedido.id
   }
6. Crear registros en order_items:
   Para cada item:
   {
     order_id: order creado,
     reference: item.referencia_id,
     quantity: suma de tallas
   }
7. Actualizar pedidos_pendientes:
   {
     estado: "procesado",
     order_id: order creado,
     updated_at: fecha actual
   }
8. Retornar confirmación
```

### Response
```json
{
  "success": true,
  "order_id": "ord-xyz789",
  "order_number": 1,
  "message": "Pedido asentado correctamente"
}
```

---

## 🔟 RESUMEN FINAL

### Tabla pedidos_pendientes
```
✓ Se MANTIENE (no se elimina)
✓ Contiene todos los datos originales
✓ Contiene desglose por talla
✓ Se usa para auditoría
✓ Se usa para Excel
✓ Se usa para historial
```

### Tabla orders
```
✓ Solo 3 campos nuevos
✓ Relación con pedidos_pendientes
✓ Datos básicos del pedido asentado
✓ Porcentajes
✓ Número de pedido
```

### Tabla order_items
```
✓ Sin cambios
✓ Cantidad total (suma de tallas)
✓ Igual que ahora
```

### Tabla pedidos_pendientes_items
```
✓ Se MANTIENE
✓ Desglose por talla
✓ Se usa para Excel
✓ Se usa para auditoría
```

---

## ✅ CONCLUSIÓN

### Cambios en BD
```
✓ Agregar 3 campos a orders
✓ Crear tabla pedidos_pendientes
✓ Crear tabla pedidos_pendientes_items
✓ Crear tabla pedidos_pendientes_items (ya existe)
```

### Ventajas
```
✓ Cambios mínimos
✓ Auditoría completa
✓ Datos siempre disponibles
✓ Máxima flexibilidad
✓ Máxima compatibilidad
```

### Timeline
```
- Modificar BD: 30 min
- Crear endpoints: 1 hora
- Crear interfaz: 2-3 horas
- Testing: 1 hora
- TOTAL: 4-5 horas
```

---

## 📝 PRÓXIMOS PASOS

1. ✅ Confirmar este flujo optimizado
2. ⏳ Crear tablas en BD
3. ⏳ Agregar campos a orders
4. ⏳ Crear endpoints
5. ⏳ Crear interfaz de revisión
6. ⏳ Testing

