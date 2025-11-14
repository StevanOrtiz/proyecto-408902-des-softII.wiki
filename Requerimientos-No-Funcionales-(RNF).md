RNF-01 Rendimiento
 - Las consultas de listas sencillas deben responder <1s en hardware básico.
 - Los reportes agregados deben generarse <3s para bases pequeñas (<10k registros).

RNF-02 Disponibilidad
 - Operación en modo local sin internet.
 - Backup diario automático.

RNF-03 Seguridad
 - Contraseñas hasheadas (bcrypt o equivalente).
 - Acceso por credenciales; sesiones expiran en 8 horas por defecto.

RNF-04 Escalabilidad
 - Arquitectura modular preparada para migrar a Postgres y backend escalable.

RNF-05 Portabilidad
 - Soporte instalación en Linux x86 y Raspberry Pi (ARM) o docker.

RNF-06 Mantenibilidad
 - Código documentado README + manual de operación.
 - Test básicos para flujos críticos (crear venta, ajustar stock).

RNF-07 Usabilidad
 - UI minimalista, accesible y enfocada en tareas: registrar venta en < 2 minutos por usuario entrenado.
