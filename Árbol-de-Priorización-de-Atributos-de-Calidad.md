Árbol de Priorización de Atributos de Calidad (MVP)

Objetivo principal: Operar sin pérdidas de información y con trazabilidad básica.

1. Consistencia de datos (Alta)
   1.1 Evitar stock negativo (Muy Alto)
   1.2 Reversión segura en edición de ventas (Muy Alto)
   1.3 Integridad referencial entre ventas y productos (Alto)

2. Disponibilidad operativa (Alta)
   2.1 Funcionamiento en modo local/offline (Muy Alto)
   2.2 Backup automático diario (Alto)

3. Rendimiento (Medio-Alto)
   3.1 Respuesta <1s listas simples (Alto)
   3.2 Generación de reportes <3s (Medio)

4. Seguridad (Medio)
   4.1 Autenticación básica (Alto)
   4.2 Hash de contraseñas (Alto)
   4.3 Control de sesiones (Medio)

5. Usabilidad (Medio)
   5.1 Flujo rápido para registrar venta (<2 min por usuario entrenado) (Medio)
   5.2 Interfaz minimalista (Medio)

6. Portabilidad y Mantenibilidad (Medio)
   6.1 Soporte Docker / Linux / Raspberry Pi (Medio)
   6.2 Documentación y tests básicos (Medio)

Priorizar en la fase MVP: 1. Consistencia de datos, 2. Disponibilidad operativa, 3. Rendimiento. Los demás atributos quedan en la cola para iteraciones posteriores.
