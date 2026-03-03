# 📊 MAPEO: DATOS DE REVISIÓN → TABLA ORDERS

## 🎯 CÓMO SE MAPEAN LOS DATOS

### Flujo de datos
```
pedidos_pendientes (PWA)
    ↓
Tu interfaz de revisión
    ↓
Tú llenas número de pedido
    ↓
Click [ASENTAR]
    ↓
Se crea en tabla orders
```

---

## 1️⃣ MAPEO DE CAMPOS: pedidos_pendientes → orders

| Campo en pedidos_pendientes | Campo en orders | Valor |
|-----|-----|-----|
| id | pedido_pendiente_id | Se guarda para auditoría |
| vendedor_id | seller_id | Se copia |
| cliente_id | client_id | Se copia |
| correria_id | correria_id | Se copia |
| porcentaje_of | porcentaje_of | Se copia |
| porcentaje_rm | porcentaje_rm | Se copia |
| contacto | contacto | Se copia |
| zona | zona | Se copia |
| celular | celular | Se copia |
| correo_admin | correo_admin | Se copia |
| correo_factura | correo_factura | Se copia |
| inicio_despacho | inicio_despacho | Se copia |
| fin_despacho | fin_despacho | Se copia |
| observaciones | observaciones | Se copia (JSON) |
| (no existe) | id | Se genera UUID |
| (no existe) | total_value | Se calcula (suma de items) |
| (no existe) | created_at | Fecha actual |
| (no existe) | settled_by | Tu usuario |
| (no existe) | order_number | Tú lo llenas |

---

## 2️⃣ MAPEO DE ITEMS: pedidos_pendientes_items → order_items

### En pedidos_pendientes_items (PWA)
```
{
  pedido_id: "abc123",
  referencia_id: "12129",
  cantidad_s: 10,
  cantidad_m: 15,
  cantidad_l: 20,
  cantidad_xl: 5,
  cantidad_2xl: 0,
  cantidad_3xl: 0,
  precio_unitario: 27900,
  novedad: "No"
}
```

### En order_items (Tu BD)
```
{
  order_id: "xyz789",
  reference: "12129",
  quantity: 50  ← SUMA de todas las tallas (10+15+20+5+0+0)
}
```

### Nota importante
```
✓ En pedidos_pendientes_items: Se guarda desglose por talla
✓ En order_items: Se guarda solo el total
✓ El desglose se usa para:
  - Mostrar en Excel
  - Auditoría
  - Historial
```

---

## 3️⃣ EJEMPLO COMPLETO

### Pedido en PWA (pedidos_pendientes)
```
{
  id: "ped-001",
  vendedor_id: "mlia6gb0u2bhftxam",
  cliente_id: "300",
  correria_id: "mljjqn48zbxhtg0yw",
  porcentaje_of: 60,
  porcentaje_rm: 40,
  contacto: "Juan Pérez",
  zona: "Zona 1",
  celular: "3001234567",
  correo_admin: "admin@example.com",
  correo_factura: "invoice@example.com",
  inicio_despacho: "2024-03-15",
  fin_despacho: "2024-03-20",
  observaciones: ["Urgente", "Entregar antes del viernes"],
  estado: "enviado",
  created_at: "2024-03-02T10:30:00Z"
}
```

### Items en PWA (pedidos_pendientes_items)
```
Item 1:
{
  pedido_id: "ped-001",
  referencia_id: "12129",
  cantidad_s: 10,
  cantidad_m: 15,
  cantidad_l: 20,
  cantidad_xl: 5,
  cantidad_2xl: 0,
  cantidad_3xl: 0,
  precio_unitario: 27900,
  novedad: "No"
}

Item 2:
{
  pedido_id: "ped-001",
  referencia_id: "12366",
  cantidad_s: 5,
  cantidad_m: 10,
  cantidad_l: 15,
  cantidad_xl: 0,
  cantidad_2xl: 0,
  cantidad_3xl: 0,
  precio_unitario: 19900,
  novedad: "No"
}
```

### Tú llenas número de pedido
```
Número de pedido: 001
```

### Se crea en tabla orders
```
{
  id: "ord-xyz789",
  client_id: "300",
  seller_id: "mlia6gb0u2bhftxam",
  correria_id: "mljjqn48zbxhtg0yw",
  total_value: 1992000,  ← (50 × 27900) + (30 × 19900)
  created_at: "2024-03-02T10:35:00Z",
  settled_by: "Admin Principal",
  order_number: 1,
  porcentaje_of: 60,
  porcentaje_rm: 40,
  contacto: "Juan Pérez",
  zona: "Zona 1",
  celular: "3001234567",
  correo_admin: "admin@example.com",
  correo_factura: "invoice@example.com",
  inicio_despacho: "2024-03-15",
  fin_despacho: "2024-03-20",
  observaciones: ["Urgente", "Entregar antes del viernes"],
  pedido_pendiente_id: "ped-001"
}
```

### Se crean en tabla order_items
```
Item 1:
{
  order_id: "ord-xyz789",
  reference: "12129",
  quantity: 50  ← 10+15+20+5+0+0
}

Item 2:
{
  order_id: "ord-xyz789",
  reference: "12366",
  quantity: 30  ← 5+10+15+0+0+0
}
```

---

## 4️⃣ CÁLCULO DE TOTAL_VALUE

### Fórmula
```
total_value = SUM(quantity × price_unitario para cada item)
```

### Ejemplo
```
Item 1: 50 unidades × $27,900 = $1,395,000
Item 2: 30 unidades × $19,900 = $597,000
────────────────────────────────────────
Total: $1,992,000
```

### En el código
```javascript
// Obtener items del pedido
const items = await getItemsFromPendingOrder(pedidoId);

// Calcular total
let totalValue = 0;
for (const item of items) {
  const quantity = item.cantidad_s + item.cantidad_m + 
                   item.cantidad_l + item.cantidad_xl + 
                   item.cantidad_2xl + item.cantidad_3xl;
  totalValue += quantity * item.precio_unitario;
}

// Crear order con total calculado
const order = {
  ...datosDelPedido,
  total_value: totalValue,
  order_number: numeroDelPedido
};
```

---

## 5️⃣ DATOS QUE VES EN TU INTERFAZ

### En la lista de pedidos pendientes
```
Ves:
  - Nombre del cliente
  - Vendedor
  - Correría
  - Total (calculado)
  - Fecha
```

### En el modal de revisión
```
Ves:
  - Datos del cliente (nombre, NIT, dirección, ciudad)
  - Datos del pedido (vendedor, correría, fechas, porcentajes)
  - Referencias (número, descripción, cantidad TOTAL, precio, subtotal)
  - Observaciones
  - Total del pedido
  - Campo para llenar número de pedido
```

### NO ves
```
✗ Desglose por talla (solo en Excel)
✗ Datos de IndexedDB (solo en servidor)
✗ Historial de sincronización
```

---

## 6️⃣ DATOS QUE SE GUARDAN EN BD

### En pedidos_pendientes (Temporal)
```
✓ Todos los datos del pedido
✓ Estado (pendiente, enviado, procesado, rechazado)
✓ Fecha de sincronización
✓ Auditoría
```

### En pedidos_pendientes_items (Temporal)
```
✓ Desglose por talla
✓ Precio unitario (puede ser modificado)
✓ Novedad
✓ Auditoría
```

### En orders (Permanente)
```
✓ Datos del pedido asentado
✓ Número de pedido (que tú llenaste)
✓ Usuario que asentó
✓ Referencia a pedido_pendiente_id (para auditoría)
```

### En order_items (Permanente)
```
✓ Cantidad total por referencia
✓ NO el desglose por talla
```

---

## 7️⃣ PARA GENERAR EXCEL

### Datos necesarios
```
1. De orders: Encabezado (cliente, vendedor, fechas, porcentajes)
2. De pedidos_pendientes_items: Desglose por talla
3. De product_references: Descripción y precio
```

### Proceso
```
1. Obtener pedido de pedidos_pendientes
2. Obtener items de pedidos_pendientes_items (con desglose)
3. Obtener referencias de product_references
4. Generar Excel con estructura completa
5. Incluir desglose por talla
6. Descargar
```

### Nota
```
El Excel se genera desde pedidos_pendientes_items
(que tiene el desglose por talla)

NO desde order_items
(que solo tiene el total)
```

---

## 8️⃣ RESUMEN DE FLUJO

```
VENDEDOR (PWA)
  ├─ Ingresa cantidades por talla
  └─ Se guardan en pedidos_pendientes_items

TÚ (Revisión)
  ├─ Ves cantidad TOTAL (suma de tallas)
  ├─ NO ves desglose por talla
  └─ Llenas número de pedido

AL ASENTAR
  ├─ Se crea en orders (con datos del pedido)
  ├─ Se crea en order_items (con cantidad TOTAL)
  └─ Se actualiza estado a "procesado"

AL DESCARGAR EXCEL
  ├─ Se obtiene de pedidos_pendientes_items
  ├─ Se muestra desglose por talla
  └─ Se descarga archivo

EN BD
  ├─ pedidos_pendientes: Datos completos (temporal)
  ├─ pedidos_pendientes_items: Desglose por talla (temporal)
  ├─ orders: Datos asentados (permanente)
  └─ order_items: Cantidad total (permanente)
```

---

## 9️⃣ CAMPOS NUEVOS EN ORDERS

### Antes (estructura actual)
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

### Después (con nuevos campos)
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
- contacto (NUEVO)
- zona (NUEVO)
- celular (NUEVO)
- correo_admin (NUEVO)
- correo_factura (NUEVO)
- inicio_despacho (NUEVO)
- fin_despacho (NUEVO)
- observaciones (NUEVO)
- pedido_pendiente_id (NUEVO)
```

---

## 🔟 COMPATIBILIDAD

### Pedidos existentes
```
✓ No se ven afectados
✓ Los nuevos campos serán NULL
✓ Totalmente compatible
```

### Nuevos pedidos (desde PWA)
```
✓ Se crean en pedidos_pendientes
✓ Se sincronizan al servidor
✓ Se revisan en tu interfaz
✓ Se asientan en orders (con todos los campos)
```

### Pedidos manuales (sin PWA)
```
✓ Se pueden crear directamente en orders
✓ Los nuevos campos serán opcionales
✓ Totalmente compatible
```

---

## ✅ CONCLUSIÓN

### Datos por talla
```
✓ Se guardan en pedidos_pendientes_items
✓ Se usan para generar Excel
✓ NO se guardan en order_items
✓ Tú solo ves el total en tu interfaz
```

### Datos en orders
```
✓ Se agregan campos nuevos
✓ Se copian de pedidos_pendientes
✓ Se mantiene compatibilidad
✓ Totalmente auditable
```

### Flujo completo
```
✓ PWA → pedidos_pendientes → Tu revisión → orders
✓ Desglose por talla → Excel
✓ Total → order_items
✓ Todo integrado y auditable
```

