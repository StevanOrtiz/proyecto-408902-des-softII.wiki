HU-001 (Admin) - Crear cliente
Como: administrador
Quiero: crear y editar registros de clientes
Para: tener la información actualizada y ver historial de compras.
Criterio de aceptación:
 - El cliente tiene: nombre, NIT/ID, teléfono, email, dirección.
 - Al crear cliente, aparece en listado y puede seleccionarse en ventas.

HU-002 (Vendedor) - Registrar venta
Como: vendedor
Quiero: registrar una venta vinculando cliente y productos
Para: que el stock se actualice automáticamente y quede trazabilidad.
Criterio de aceptación:
 - No permite ventas si stock insuficiente.
 - La venta genera detalle de movimiento de inventario.

HU-003 (Bodega) - Gestionar inventario
Como: encargado de bodega
Quiero: registrar entradas y ajustes de inventario
Para: mantener stock real.
Criterio de aceptación:
 - Cada ajuste queda registrado con usuario y motivo.
 - Las entradas aumentan stock; salidas lo reducen.

HU-004 (Gerencia) - Ver reportes básicos
Como: gerente
Quiero: ver ventas por rango de fechas, top productos y rotación
Para: tomar decisiones comerciales.
Criterio de aceptación:
 - Reportes exportables a CSV.
 - Visualización de totales y top 10 productos.

HU-005 (Admin) - Revertir/Editar venta
Como: administrador
Quiero: editar una venta y que el sistema ajuste el stock correctamente
Para: corregir errores en registros.
Criterio de aceptación:
 - Al editar, el sistema revierte movimiento anterior y aplica el nuevo.
 - La auditoría registra el cambio.
