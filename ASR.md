ASR - Requisitos de Aceptación y Servicio

1. Aceptación funcional mínima:
   - La plataforma debe permitir crear/editar clientes, productos y ventas.
   - Una venta creada debe reducir el stock automáticamente.
   - No se deben permitir ventas con stock insuficiente.
   - Cada venta debe registrar: ID, fecha, cliente, ítems (producto, cantidad, precio unitario), total y usuario que la registró.
   - Existencia de un historial por cliente con al menos 12 meses de operaciones.

2. Aceptación de integridad y trazabilidad:
   - Cada operación (venta, ajuste de inventario, creación/edición) debe guardar: usuario, timestamp y tipo de operación.
   - Las ediciones de ventas deben revertir explícitamente el movimiento anterior antes de aplicar cambios.

3. Requisitos de servicio (SLA internos):
   - La aplicación debe responder a peticiones internas (API) en < 1s para consultas simples (lista producto, cliente).
   - Backup automático diario de la BD local (archivo .bak o dump).
   - Modo offline: la solución debe ser operable sin conexión a internet si se instala localmente.

4. Criterios de entrega:
   - Código en repo accesible (README con pasos de despliegue).
   - Manual de operación para administrativos (documento PDF).
   - Demo funcional validada con 3 flujos clave: registrar producto, registrar venta, generar reporte de ventas.
