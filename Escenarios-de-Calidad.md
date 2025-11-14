1. Disponibilidad local:
   - Escenario: La tienda necesita operar aunque no haya internet.
   - Medida: 100% de funciones CRUD y registro de ventas operativas en modo local.

2. Consistencia de inventario:
   - Escenario: Dos usuarios registran ventas casi simultáneas.
   - Medida: Consistencia transaccional con bloqueo o control optimista; no permitir stock negativo.

3. Rendimiento:
   - Escenario: Consultas de dashboard al inicio del día con ~500 ventas históricas.
   - Medida: Respuestas < 1s para listados y < 3s para reportes agregados.

4. Seguridad básica:
   - Escenario: Acceso no autorizado a la aplicación local.
   - Medida: Login con credenciales; hashing de contraseñas; sesión simple.

5. Auditabilidad:
   - Escenario: Auditor pide ver quién modificó una venta.
   - Medida: Registro de auditoría por operación (usuario, fecha/hora, antes/después).

6. Portabilidad:
   - Escenario: Despliegue en un PC o Raspberry Pi.
   - Medida: Empaquetado en docker-compose o instalación directa; documentación de instalación.
