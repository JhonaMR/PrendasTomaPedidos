# 📊 MAPEO DE DATOS: PWA → EXCEL

## 🎯 RESUMEN EJECUTIVO

El sistema toma datos de:
1. **PWA** (ingresados por vendedor)
2. **Base de datos** (información de clientes y referencias)
3. **Cálculos** (fórmulas en Excel)

Y los organiza en un Excel con estructura específica.

---

## 📋 MAPEO CELDA POR CELDA

### ENCABEZADO (Filas 1-16)

| Celda | Dato | Origen | Ejemplo |
|-------|------|--------|---------|
| J3 | Porcentaje Facturación OF | PWA (vendedor) | 60 |
| K3 | Porcentaje Facturación RM | PWA (vendedor) | 40 |
| M4 | Pedido N° | Vacío (lo llena usuario) | (vacío) |
| M7 | Vendedor | PWA (usuario logueado) | John Efrain Bolivar |
| N9 | ID Cliente | PWA (vendedor selecciona) | 300 |
| C9 | Nombre Cliente | BD (clients.name) | INVERSIONES AM ACACIAS S.A.S. |
| K9 | NIT | BD (clients.nit) | 901509626 |
| C11 | Dirección | BD (clients.address) | CL 13 # 19 - 79 BRR CENTRO |
| K11 | Ciudad | BD (clients.city) | ACACIAS |
| N11 | Fecha Toma Pedido | Sistema (fecha actual) | 02/03/2024 |
| C13 | Contacto | PWA (vendedor) | Juan Pérez |
| K13 | Zona | PWA (vendedor) | Zona 1 |
| N13 | Celular | PWA (vendedor) | 3001234567 |
| D15 | Correo Administración | PWA (vendedor) | admin@example.com |
| M15 | Inicio Despacho | PWA (vendedor) | 15/03/2024 |
| D16 | Correo Factura | PWA (vendedor) | invoice@example.com |
| M16 | Fin Despacho | PWA (vendedor) | 20/03/2024 |

---

## 📊 TABLA DE ITEMS (Filas 18+)

### Encabezados (Filas 18-19)
```
Fila 18:
  B: REFERENCIA
  C: DESCRIPCION
  D: 2/4 (Talla S)
  E: 6/8 (Talla M)
  F: 10/12 (Talla L)
  G: 14/16 (Talla XL)
  H: (vacío - Talla 2XL)
  I: (vacío - Talla 3XL)
  J: NOVEDAD
  L: UNDS
  M: P.V
  N: TOTAL

Fila 19:
  D: S
  E: M
  F: L
  G: XL
  H: 2XL
  I: 3XL
```

### Datos de Items (Filas 20+)

| Columna | Dato | Origen | Ejemplo |
|---------|------|--------|---------|
| B | Referencia | PWA (vendedor selecciona) | 12129 |
| C | Descripción | BD (product_references.description) | CROPTO MULTICOLORES |
| D | Cantidad Talla S (2/4) | PWA (vendedor ingresa) | 10 |
| E | Cantidad Talla M (6/8) | PWA (vendedor ingresa) | 15 |
| F | Cantidad Talla L (10/12) | PWA (vendedor ingresa) | 20 |
| G | Cantidad Talla XL (14/16) | PWA (vendedor ingresa) | 5 |
| H | Cantidad Talla 2XL | PWA (vendedor ingresa) | 0 |
| I | Cantidad Talla 3XL | PWA (vendedor ingresa) | 0 |
| J | Novedad | PWA (vendedor selecciona) | No |
| L | Unidades | **FÓRMULA**: =D+E+F+G+H+I | 50 |
| M | Precio Unitario | BD (product_references.price) o PWA (modificado) | 27900 |
| N | Total | **FÓRMULA**: =L*M | 1395000 |

---

## 🧮 FÓRMULAS EN EXCEL

### Columna L (UNDS - Unidades)
```
Fórmula: =D+E+F+G+H+I
Descripción: Suma de todas las tallas
Ejemplo: 10+15+20+5+0+0 = 50
```

### Columna N (TOTAL)
```
Fórmula: =L*M
Descripción: Unidades × Precio Unitario
Ejemplo: 50 × 27900 = 1395000
```

### Fila 39 (TOTALES)
```
Columna C: TOTALES
Columna L: =SUM(L20:L38) o hasta donde lleguen los datos
Columna N: =SUM(N20:N38) o hasta donde lleguen los datos
```

---

## 📝 OBSERVACIONES

### Ubicación
- Después de todas las referencias
- Columna C (DESCRIPCION)
- Cada una en una fila nueva
- Máximo 3

### Ejemplo
```
Fila 55: [vacío] [Observación 1] [vacío] [vacío] ...
Fila 56: [vacío] [Observación 2] [vacío] [vacío] ...
Fila 57: [vacío] [Observación 3] [vacío] [vacío] ...
```

---

## 🔄 FLUJO COMPLETO DE DATOS

### 1. PWA (Vendedor ingresa)
```
✓ ID Cliente
✓ Contacto
✓ Zona
✓ Celular
✓ Correo Administración
✓ Correo Factura
✓ Inicio Despacho
✓ Fin Despacho
✓ Porcentaje OF (validar suma = 100%)
✓ Porcentaje RM (validar suma = 100%)
✓ Referencias (con cantidades por talla)
✓ Observaciones (0-3)
```

### 2. Sistema obtiene de BD
```
✓ Nombre Cliente (clients.name)
✓ NIT (clients.nit)
✓ Dirección (clients.address)
✓ Ciudad (clients.city)
✓ Descripción Referencia (product_references.description)
✓ Precio Referencia (product_references.price)
```

### 3. Sistema calcula
```
✓ Unidades por referencia (suma de tallas)
✓ Total por referencia (unidades × precio)
✓ Total general (suma de todos los totales)
```

### 4. Usuario (Tú) revisa
```
Ves pedido en estado "enviado"
    ↓
Revisas datos
    ↓
Llenas el número del pedido (M4)
    ↓
Click [ASENTAR] o [RECHAZAR]
    ↓
Si ASENTAR:
  - Crea registro en tabla orders
  - Crea items en order_items
  - Actualiza estado a "procesado"
  - Vendedor ve estado actualizado
```

### 5. Excel generado
```
✓ Encabezado con datos del cliente
✓ Tabla con todas las referencias
✓ Fórmulas para cálculos automáticos
✓ Observaciones al final
✓ Totales en fila 39 (o donde corresponda)
```

---

## ✅ VALIDACIONES

### En PWA (antes de guardar)
```
✓ ID Cliente existe en BD
✓ Porcentaje OF + RM = 100%
✓ Al menos una referencia
✓ Cada referencia tiene cantidad (por talla O en UNDS)
✓ Cada referencia tiene precio
```

### En Backend (al recibir)
```
✓ Validar nuevamente porcentajes
✓ Validar que cliente existe
✓ Validar que referencias existen
✓ Validar cantidades > 0
```

---

## 📥 DESCARGA DE EXCEL

### Endpoint
```
GET /api/pedidos-pendientes/:id/generar-excel
```

### Proceso
```
1. Obtener datos del pedido (pedidos_pendientes)
2. Obtener datos del cliente (clients)
3. Obtener datos de referencias (product_references)
4. Crear workbook desde template
5. Llenar encabezado
6. Llenar items con fórmulas
7. Agregar observaciones
8. Calcular totales
9. Descargar archivo
```

### Nombre del archivo
```
Pedido_[NUMERO_PEDIDO]_[CLIENTE]_[FECHA].xlsx
Ejemplo: Pedido_001_Almacen_La_14_2024-03-02.xlsx
```

---

## 🎯 RESUMEN DE TABLAS NECESARIAS

### Tabla: pedidos_pendientes (Nueva - para PWA)
```
Campos necesarios:
  - id (UUID)
  - vendedor_id
  - cliente_id
  - correria_id
  - porcentaje_of (validar suma = 100%)
  - porcentaje_rm (validar suma = 100%)
  - contacto
  - zona
  - celular
  - correo_admin
  - correo_factura
  - inicio_despacho
  - fin_despacho
  - observaciones (JSON array, máx 3)
  - estado (pendiente, aprobado, rechazado)
  - created_at
  - updated_at
```

### Tabla: pedidos_pendientes_items (Nueva - para items del PWA)
```
Campos necesarios:
  - id (INTEGER)
  - pedido_id (FK a pedidos_pendientes)
  - referencia_id
  - cantidad_s
  - cantidad_m
  - cantidad_l
  - cantidad_xl
  - cantidad_2xl
  - cantidad_3xl
  - precio_unitario (puede ser diferente al de BD)
  - novedad (Sí/No)
```

---

## 🔗 RELACIONES

```
pedidos_pendientes
  ├─ cliente_id → clients.id
  ├─ vendedor_id → sellers.id
  ├─ correria_id → correrias.id
  └─ pedidos_pendientes_items
      └─ referencia_id → product_references.id
```

---

## 📌 NOTAS IMPORTANTES

1. **Porcentajes**: Deben sumar 100% (validación obligatoria)
2. **Precio**: Puede ser modificado por vendedor (para descuentos)
3. **Tallas**: Pueden ser NULL (el vendedor puede ingresar directamente en UNDS)
4. **Observaciones**: Texto libre, máximo 3
5. **Excel**: Una sola hoja, se divide al imprimir
6. **Descarga**: Solo local, no se guarda en servidor

