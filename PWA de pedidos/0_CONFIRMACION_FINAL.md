# ✅ CONFIRMACIÓN FINAL - ANTES DE EMPEZAR

## 📋 CHECKLIST DE CONFIRMACIÓN

### 1. Autenticación y Roles
- [ ] ¿Crear nuevo rol "vendedor" en tabla users?
- [ ] ¿Login con usuario + PIN?
- [ ] ¿Vendedor solo accede a PWA de toma de pedidos?
- [ ] ¿Token JWT con expiración 24h?

### 2. Pantalla Principal
- [ ] ¿Selector de correría después del login?
- [ ] ¿Mostrar nombre y año de correría?
- [ ] ¿Mostrar cantidad de pedidos de esa correría?

### 3. Resumen de Correría
- [ ] ¿Mostrar total de pedidos?
- [ ] ¿Mostrar desglose por estado?
  - [ ] ⏳ Pendiente de envío
  - [ ] 📤 Enviado (esperando revisión)
  - [ ] ✅ Pedido Procesado
  - [ ] ❌ Rechazado
- [ ] ¿Botón "Tomar nuevo pedido"?
- [ ] ¿Botón "Ver mis pedidos"?

### 4. Formulario de Pedido
- [ ] ¿Validar porcentaje OF + RM = 100%?
- [ ] ¿Mensaje de error si no suma 100%?
- [ ] ¿Permitir agregar 0-3 observaciones?
- [ ] ¿Guardar en IndexedDB?
- [ ] ¿Intentar sincronizar automáticamente?

### 5. Ver Mis Pedidos
- [ ] ¿Listar todos los pedidos del vendedor?
- [ ] ¿Mostrar estado con icono?
- [ ] ¿Mostrar fecha de creación?
- [ ] ¿Botón para ver detalles?

### 6. Detalles del Pedido
- [ ] ¿Mostrar todos los datos?
- [ ] ¿Mostrar referencias con cantidades?
- [ ] ¿Mostrar total?
- [ ] ¿Botones según estado?
  - [ ] Si pendiente: [EDITAR] [ELIMINAR] [SINCRONIZAR]
  - [ ] Si enviado: [VER] [DESCARGAR EXCEL]
  - [ ] Si procesado: [VER] [DESCARGAR EXCEL]
  - [ ] Si rechazado: [VER] [ELIMINAR]

### 7. Sincronización
- [ ] ¿Automática cuando hay conexión?
- [ ] ¿Manual con botón "Sincronizar ahora"?
- [ ] ¿Indicador de estado (conectado/sin conexión)?
- [ ] ¿Notificaciones de sincronización?

### 8. Generación de Excel
- [ ] ¿Botón "Descargar Excel para imprimir"?
- [ ] ¿Una sola hoja (se divide al imprimir)?
- [ ] ¿Encabezado con datos del cliente?
- [ ] ¿Filas 18-19 repetidas cada 35/38 referencias?
- [ ] ¿Fórmulas en UNDS y TOTAL?
- [ ] ¿Observaciones al final?
- [ ] ¿Totales en fila 39?

### 9. Tu Interfaz (Revisión)
- [ ] ¿Ver pedidos en estado "enviado"?
- [ ] ¿Llenar número de pedido (M4)?
- [ ] ¿Botón "Asentar" (crear en orders)?
- [ ] ¿Botón "Rechazar"?
- [ ] ¿Botón "Descargar Excel"?
- [ ] ¿Actualizar estado a "procesado" al asentar?

### 10. Base de Datos
- [ ] ¿Crear tabla pedidos_pendientes?
- [ ] ¿Crear tabla pedidos_pendientes_items?
- [ ] ¿Agregar rol "vendedor" a tabla users?
- [ ] ¿Validar porcentajes = 100%?

### 11. Endpoints
- [ ] ¿POST /api/auth/login-vendedor?
- [ ] ¿GET /api/correrias?
- [ ] ¿GET /api/correrias/:id/resumen?
- [ ] ¿POST /api/pedidos-pendientes?
- [ ] ¿GET /api/pedidos-pendientes?
- [ ] ¿PUT /api/pedidos-pendientes/:id?
- [ ] ¿DELETE /api/pedidos-pendientes/:id?
- [ ] ¿POST /api/pedidos-pendientes/batch?
- [ ] ¿GET /api/pedidos-pendientes/:id/generar-excel?

### 12. Seguridad
- [ ] ¿HTTPS automático (Cloudflare)?
- [ ] ¿JWT token con expiración?
- [ ] ¿PIN hasheado en BD?
- [ ] ¿Validación en backend?
- [ ] ¿Vendedor solo ve sus pedidos?

---

## 🎯 PREGUNTAS FINALES

### 1. ¿Hay algo que quieras cambiar o ajustar?
```
Respuesta: ___________________________________
```

### 2. ¿Hay algo que no esté claro?
```
Respuesta: ___________________________________
```

### 3. ¿Hay algo adicional que necesites?
```
Respuesta: ___________________________________
```

### 4. ¿Cuándo quieres empezar?
```
Respuesta: ___________________________________
```

---

## 📊 RESUMEN FINAL

### Componentes a implementar:
1. ✅ Nuevo rol "vendedor"
2. ✅ Dos nuevas tablas en BD
3. ✅ 9 nuevos endpoints
4. ✅ PWA completa con 6 pantallas
5. ✅ Sincronización offline-first
6. ✅ Generación de Excel
7. ✅ Estados de pedidos

### Timeline:
- Backend: 4-5 horas
- PWA: 10-12 horas
- Testing: 2-3 horas
- **Total: 16-20 horas (2-3 días)**

### Viabilidad:
✅ **100% VIABLE**

---

## ✅ CONFIRMACIÓN

Una vez que confirmes todo, podemos empezar con:

1. **Crear tablas en BD**
2. **Crear endpoints en backend**
3. **Crear PWA**
4. **Testing y ajustes**
5. **Deploy**

**¿Confirmamos y empezamos?** 🚀

