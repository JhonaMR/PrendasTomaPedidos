# 📋 ESPECIFICACIÓN: GENERACIÓN DE EXCEL PARA PEDIDOS

## 1️⃣ DATOS DEL CLIENTE (Encabezado - Solo en Hoja 1)

### Datos que se llenan automáticamente desde la BD:
- **ID Cliente**: Celda N9 (código de cliente)
- **Nombre Cliente**: Celda C9 (se obtiene de la BD según ID)
- **NIT**: Celda K9 (se obtiene de la BD según ID)
- **Dirección**: Celda C11 (se obtiene de la BD según ID)
- **Ciudad**: Celda K11 (se obtiene de la BD según ID)

### Datos que se llenan desde el pedido:
- **Porcentaje Facturación OF**: Celda J3 (ingresado manualmente por vendedor)
- **Porcentaje Facturación RM**: Celda K3 (ingresado manualmente por vendedor)
  - ⚠️ **VALIDACIÓN**: OF + RM DEBE = 100%
  - El pedido NO se guarda si no cumple esta condición
- **Pedido N°**: Celda M4 (vacío, lo llena manualmente el usuario que recibe)
- **Vendedor**: Celda M7
- **Contacto**: Celda C13
- **Zona**: Celda K13
- **Celular**: Celda N13
- **Correo Administración**: Celda D15
- **Correo Factura**: Celda D16
- **Inicio Despacho**: Celda M15 (formato DD/MM/YYYY)
- **Fin Despacho**: Celda M16 (formato DD/MM/YYYY)

### Datos que se generan automáticamente:
- **Fecha de toma de pedido**: Celda N11 (fecha actual, formato DD/MM/YYYY)

---

## 2️⃣ TABLA DE ITEMS

### Encabezados (Filas 18-19 - Se copian en cada hoja):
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

### Datos de items (Filas 20+):
- Columna B: Referencia (código del producto)
- Columna C: Descripción (nombre del producto)
- Columnas D-I: Cantidades por talla (S, M, L, XL, 2XL, 3XL) - Pueden ser NULL
- Columna J: Novedad (Sí/No)
- Columna L: Unidades (FÓRMULA: suma de D+E+F+G+H+I, O valor directo si se ingresa manualmente)
- Columna M: Precio Unitario (de BD, pero vendedor puede modificarlo para descuentos)
- Columna N: Total (FÓRMULA: L × M)

### Fórmulas:
```
Columna L (UNDS):
  =D+E+F+G+H+I
  (suma de todas las tallas, aunque sean NULL)
  
Columna N (TOTAL):
  =L*M
  (Unidades × Precio Unitario)
```

### Comportamiento del vendedor:
- Puede ingresar cantidades por talla (D-I)
- O puede ingresar directamente en UNDS (L)
- Puede modificar el Precio Unitario (M) para descuentos
- Las fórmulas se recalculan automáticamente

---

## 3️⃣ ESTRUCTURA DE UNA SOLA HOJA (Paginación al imprimir)

### Concepto:
- **Un solo archivo Excel** con una sola hoja
- **Una sola hoja larga** con todos los datos
- Al imprimir, se divide automáticamente en varias páginas físicas
- Los encabezados se repiten en cada página impresa

### Estructura de la hoja:
```
PÁGINA 1 (Impresa):
  - Filas 1-16: Datos del cliente (encabezado)
  - Filas 18-19: Encabezados de tabla
  - Filas 20-54: Hasta 35 referencias
  
PÁGINA 2 (Impresa):
  - Filas 55-56: Encabezados de tabla (repetidos)
  - Filas 57-94: Hasta 38 referencias
  
PÁGINA 3 (Impresa):
  - Filas 95-96: Encabezados de tabla (repetidos)
  - Filas 97-134: Hasta 38 referencias
  
ÚLTIMA PÁGINA (Impresa):
  - Filas X-Y: Encabezados de tabla (repetidos)
  - Filas Y+1-Z: Últimas referencias
  - Filas Z+1+: Observaciones (si las hay)
```

### Regla de paginación:
- **Primera página**: Encabezado completo + Filas 18-19 + máximo 35 referencias
- **Páginas siguientes**: Filas 18-19 (encabezados repetidos) + máximo 38 referencias
- **Última página**: Observaciones (si las hay)

### Ejemplo:
```
- 50 referencias:
  Página 1: Encabezado + 35 refs
  Página 2: Encabezados + 15 refs + Observaciones

- 120 referencias:
  Página 1: Encabezado + 35 refs
  Página 2: Encabezados + 38 refs
  Página 3: Encabezados + 38 refs
  Página 4: Encabezados + 9 refs + Observaciones

- TODO EN UN SOLO ARCHIVO EXCEL
```

---

## 4️⃣ OBSERVACIONES

### Ubicación:
- Se agregan **después de todas las referencias**
- En la **columna C (DESCRIPCION)**
- Cada observación en una **fila nueva**
- Máximo **3 observaciones**
- Se agregan al final de la hoja (última página impresa)

### Ingreso de observaciones:
- Los vendedores las agregan en la **PWA** (durante la toma de pedido)
- Llegan al servidor junto con el pedido
- Se incluyen en el Excel cuando se descarga

### Ejemplo:
```
Después de todas las referencias:

Fila X: [vacío] [Observación 1] [vacío] [vacío] ...
Fila X+1: [vacío] [Observación 2] [vacío] [vacío] ...
Fila X+2: [vacío] [Observación 3] [vacío] [vacío] ...
```

---

## 5️⃣ BOTÓN DE DESCARGA

### Ubicación:
- En la vista de revisión del pedido (modal)
- Junto a botones [ASENTAR] [RECHAZAR] [EDITAR]

### Acción:
```
Click "📥 Descargar Excel para imprimir"
    ↓
Sistema genera Excel con:
  - Múltiples hojas (si es necesario)
  - Datos del cliente
  - Todas las referencias
  - Observaciones
    ↓
Descarga automática del archivo
```

### Nombre del archivo:
```
Pedido_[NUMERO_PEDIDO]_[CLIENTE]_[FECHA].xlsx
Ejemplo: Pedido_001_Almacen_La_14_2024-03-02.xlsx
```

---

## 6️⃣ CÁLCULOS AUTOMÁTICOS

### Unidades (Columna L):
```
FÓRMULA: =D+E+F+G+H+I
(suma de todas las tallas, aunque sean NULL)

Comportamiento:
- Si el vendedor ingresa cantidades por talla → se suma automáticamente
- Si el vendedor ingresa directamente en UNDS → se usa ese valor
- Las tallas pueden ser NULL (vacías)
```

### Total (Columna N):
```
FÓRMULA: =L*M
(Unidades × Precio Unitario)

Comportamiento:
- Se recalcula automáticamente si cambia UNDS o P.V
- El vendedor puede modificar P.V para descuentos
```

### Totales finales (Fila 39 en cada hoja):
```
Fila 39:
  C: TOTALES
  L: Suma de todas las unidades de esa hoja
  N: Suma de todos los totales de esa hoja
```

---

## 7️⃣ FLUJO COMPLETO

```
Vendedor toma pedido en PWA
    ↓
Datos se guardan en IndexedDB
    ↓
Se sincronizan al servidor
    ↓
Tú recibes notificación
    ↓
Revisas pedido en tu interfaz
    ↓
Click "📥 Descargar Excel para imprimir"
    ↓
Sistema genera Excel con:
  - Encabezado (datos del cliente)
  - Múltiples hojas (si es necesario)
  - Todas las referencias
  - Observaciones
  - Totales
    ↓
Descarga automática
    ↓
Imprimes directamente
```

---

## 8️⃣ DATOS NECESARIOS DEL PEDIDO

### Del vendedor (PWA):
- ID Cliente
- Contacto
- Zona
- Celular
- Correo Administración
- Correo Factura
- Inicio Despacho
- Fin Despacho
- Porcentaje Facturación OF (validar que OF + RM = 100%)
- Porcentaje Facturación RM (validar que OF + RM = 100%)
- Referencias (con cantidades por talla O cantidad directa en UNDS)
- Precio Unitario (de BD, pero puede ser modificado)
- Observaciones (0-3)

### Del sistema:
- Pedido N° (vacío, lo llena el usuario que recibe)
- Vendedor (del usuario logueado)
- Fecha de toma de pedido (fecha actual, DD/MM/YYYY)

### De la BD (según ID Cliente):
- Nombre Cliente
- NIT
- Dirección
- Ciudad

### De la BD (según Referencia):
- Descripción del producto
- Precio Unitario (por defecto, pero puede ser modificado)

---

## 9️⃣ VALIDACIONES EN PWA

### Antes de guardar el pedido:
- ✅ ID Cliente es requerido
- ✅ Al menos una referencia es requerida
- ✅ **Porcentaje OF + Porcentaje RM = 100% (OBLIGATORIO)**
  - Si están vacíos o no suman 100% → NO permite guardar
  - Mensaje de error: "❌ Recuerde ingresar porcentajes de facturación"
- ✅ Cada referencia debe tener cantidad (por talla O en UNDS)
- ✅ Cada referencia debe tener precio unitario

---

## 🔟 DESCARGA DE EXCEL

### Ubicación del botón:
- En la vista de revisión del pedido (modal)
- Junto a botones [ASENTAR] [RECHAZAR] [EDITAR]

### Acción:
```
Click "📥 Descargar Excel para imprimir"
    ↓
Sistema genera Excel con:
  - Una sola hoja
  - Encabezado (datos del cliente)
  - Filas 18-19 (encabezados de tabla)
  - Todas las referencias (con saltos de encabezado cada 35/38 refs)
  - Observaciones (si las hay)
    ↓
Descarga automática del archivo
    ↓
Al imprimir: se divide automáticamente en varias páginas
```

### Nombre del archivo:
```
Pedido_[NUMERO_PEDIDO]_[CLIENTE]_[FECHA].xlsx
Ejemplo: Pedido_001_Almacen_La_14_2024-03-02.xlsx
```

### Almacenamiento:
- ❌ NO se guarda en el servidor
- ✅ Solo descarga local en el navegador del usuario

---

## 1️⃣1️⃣ ESTRUCTURA DE DATOS EN LA BASE DE DATOS

### Tabla: product_references (REFERENCIAS)
```
Campos:
  - id (TEXT): Número de referencia (ej: 12129)
  - description (TEXT): Descripción del producto (ej: CROPTO MULTICOLORES)
  - price (REAL): Precio de venta (ej: 27900.0)
  - designer (TEXT): Diseñador
  - cloth1, cloth2: Telas
  - active (INTEGER): 1 = activo, 0 = inactivo
```

### Tabla: clients (CLIENTES)
```
Campos:
  - id (TEXT): ID del cliente (ej: 300)
  - name (TEXT): Nombre del cliente
  - nit (TEXT): NIT del cliente
  - address (TEXT): Dirección
  - city (TEXT): Ciudad
  - seller (TEXT): Nombre del vendedor
  - sellerId (TEXT): ID del vendedor
  - active (INTEGER): 1 = activo, 0 = inactivo
```

### Tabla: sellers (VENDEDORES)
```
Campos:
  - id (TEXT): ID del vendedor (ej: mlia6gb0u2bhftxam)
  - name (TEXT): Nombre del vendedor (ej: John Efrain Bolivar)
  - active (INTEGER): 1 = activo, 0 = inactivo
```

### Tabla: correrias (CORRERÍAS)
```
Campos:
  - id (TEXT): ID de la correría
  - name (TEXT): Nombre de la correría (ej: Inicio de año)
  - year (TEXT): Año (ej: 2026)
  - active (INTEGER): 1 = activo, 0 = inactivo
```

### Tabla: orders (PEDIDOS - Tabla destino)
```
Campos:
  - id (TEXT): ID único del pedido
  - client_id (TEXT): ID del cliente
  - seller_id (TEXT): ID del vendedor
  - correria_id (TEXT): ID de la correría
  - total_value (REAL): Valor total del pedido
  - created_at (TEXT): Fecha de creación
  - settled_by (TEXT): Usuario que asentó el pedido
  - order_number (INTEGER): Número de pedido (lo llena el usuario)
```

### Tabla: order_items (ITEMS DEL PEDIDO)
```
Campos:
  - id (INTEGER): ID único del item
  - order_id (TEXT): ID del pedido
  - reference (TEXT): Número de referencia
  - quantity (INTEGER): Cantidad total
```

---

## 1️⃣2️⃣ FLUJO DE DATOS: PWA → SERVIDOR → EXCEL

### 1. Vendedor toma pedido en PWA:
```
Ingresa:
  - ID Cliente (N9)
  - Contacto (C13)
  - Zona (K13)
  - Celular (N13)
  - Correo Administración (D15)
  - Correo Factura (D16)
  - Inicio Despacho (M15)
  - Fin Despacho (M16)
  - Porcentaje OF (J3)
  - Porcentaje RM (K3)
  - Referencias con cantidades
  - Observaciones (0-3)

Sistema obtiene de BD:
  - Nombre Cliente (de clients.name)
  - NIT (de clients.nit)
  - Dirección (de clients.address)
  - Ciudad (de clients.city)
  - Descripción de referencia (de product_references.description)
  - Precio de referencia (de product_references.price)
```

### 2. Validaciones en PWA:
```
✅ ID Cliente existe en BD
✅ Porcentaje OF + RM = 100%
✅ Al menos una referencia
✅ Cada referencia tiene cantidad
✅ Cada referencia tiene precio
```

### 3. Datos se guardan en IndexedDB (local):
```
{
  clientId: "300",
  vendorId: "mlia6gb0u2bhftxam",
  correryId: "mljjqn48zbxhtg0yw",
  contact: "Juan Pérez",
  zone: "Zona 1",
  phone: "3001234567",
  emailAdmin: "admin@example.com",
  emailInvoice: "invoice@example.com",
  startDispatch: "2024-03-15",
  endDispatch: "2024-03-20",
  percentageOF: 60,
  percentageRM: 40,
  items: [
    {
      reference: "12129",
      description: "CROPTO MULTICOLORES",
      price: 27900,
      quantities: {
        s: 10,
        m: 15,
        l: 20,
        xl: 5,
        xxl: 0,
        xxxl: 0
      },
      novelty: "No"
    }
  ],
  observations: ["Obs 1", "Obs 2"]
}
```

### 4. Se sincroniza al servidor:
```
POST /api/pedidos-pendientes
Cuerpo: datos del pedido
Respuesta: ID del pedido guardado
```

### 5. Tú revisas en tu interfaz:
```
Ves:
  - Cliente
  - Vendedor
  - Referencias
  - Total
  - Botón "Descargar Excel"
```

### 6. Al descargar Excel:
```
GET /api/pedidos-pendientes/:id/generar-excel
Sistema:
  - Obtiene datos del pedido
  - Obtiene datos del cliente de BD
  - Obtiene datos de referencias de BD
  - Genera Excel con estructura correcta
  - Descarga archivo
```

### 7. Excel generado:
```
Hoja única con:
  - Encabezado (datos del cliente)
  - Filas 18-19 (encabezados de tabla)
  - Todas las referencias
  - Observaciones
  - Totales
```
