# Parcial_1 - Karen Yineth Ibarra Guzmán 

**1. Requerimientos funcionales (5)**

 * **Registro de usuarios:** El sistema permitirá a los ciudadanos crear una cuenta con verificación por correo electrónico y/o número de teléfono.

 * **Radicación de solicitudes:** Los usuarios podrán crear y enviar solicitudes (formularios) con campos obligatorios y adjuntar documentos escaneados (PDF/JPEG).

 * **Consulta de estado:** Los usuarios podrán consultar el estado de sus trámites mediante un identificador único y recibir historial de acciones.

 * **Notificaciones:** El sistema enviará notificaciones (correo electrónico y/o SMS) cuando cambie el estado de una solicitud o se requiera acción adicional.

 * **Gestión administrativa:** Los empleados de la alcaldía podrán ver, asignar y comentar solicitudes, además de cambiar estados y generar reportes básicos.


**2. Requerimientos no funcionales (5)**

 * **Disponibilidad:** El sistema deberá garantizar una disponibilidad mínima del 99.5% en horario normal y 99.0% durante ventanas de mantenimiento.

 * **Tiempo de respuesta:** Las búsquedas y consultas de estado deberán responder en menos de 2 segundos en condiciones típicas.

 * **Escalabilidad:** La plataforma debe poder escalar horizontalmente para manejar picos de hasta 10× tráfico normal (por ejemplo primeros días de pago) sin degradación significativa.

 * **Seguridad:** Autenticación segura (contraseñas con hashing, MFA opcional), cifrado en tránsito (TLS 1.2+) y cifrado en reposo para documentos sensibles.

 * **Usabilidad:** Interfaz accesible (WCAG AA), flujo de radicación de solicitudes en máximo 5 pasos y tiempo de aprendizaje menor a 5 minutos para usuarios promedio.



**3. Atributos de calidad asociados**

 * Disponibilidad (NFR #1)

 * Rendimiento / Tiempo de respuesta (NFR #2)

 * Escalabilidad (NFR #3)

 * Seguridad / Confidencialidad e integridad (NFR #4)

 * Usabilidad / Accesibilidad (NFR #5)

 * Mantenibilidad / Extensibilidad (relacionada con la necesidad de añadir pagos e integraciones futuras)



**4. ASR (Architecturally Significant Requirements)**

 * **Capacidad de escalar horizontalmente durante picos:** La arquitectura debe permitir despliegue en contenedores y orquestación (por ejemplo Kubernetes) y uso de balanceador de carga.

 * **Integración con sistemas existentes:** Soporte para APIs REST/SOAP y mecanismos de transformación de formatos, con adaptadores para sistemas legados.

 * **Gestión de documentos:** Almacenamiento seguro y eficiente de documentos escaneados (objeto storage con CDN para descargas) y políticas de retención.

 * **Alta disponibilidad:** Diseño con redundancia en capas críticas (DB replicada, múltiples instancias de servicios, colas de mensajes resilientes).

 * **Seguridad por diseño:** Autenticación centralizada (OAuth2 / OpenID Connect), control de acceso por roles, registro de auditoría y protección contra ataques comunes (OWASP Top10).



 **5. Escenarios de calidad (3)**

* **Escenario 1 — Escalado en picos de demanda**

  * **Fuente:** Ola de solicitudes durante primer día de pago de impuestos

  * **Estímulo:** Tráfico de usuarios concurrentes aumenta 8× el promedio durante 6 horas

  * **Artefacto:** Servicio de radicación y el frontend

  * **Ambiente:** Infraestructura en nube con autoscaling habilitado

  * **Respuesta:** El sistema mantiene tiempo de respuesta < 3s para operaciones críticas y no pierde solicitudes; el autoescalado inicia nuevas instancias en menos de 2 minutos.

  * **Medida:** 95% de las solicitudes por debajo de 3s; 0% pérdida de transacciones.


* **Escenario 2 — Integración con sistema legado**

  * **Fuente:** Servicio de integración del departamento de impuestos

  * **Estímulo:** Solicitud para consultar datos de identificación vía API externa con latencia variable

  * **Artefacto:** Módulo de integración

  * **Ambiente:** Producción, horario laboral

  * **Respuesta:** Las consultas se realizan con reintentos y timeout configurado; en caso de fallo se notifica y se encola la transacción para reintento.

  * **Medida:** 99% de consultas completadas correctamente dentro de 5s; menos de 1% en cola por errores externos.


* **Escenario 3 — Seguridad y protección de documentos**

  * **Fuente:** Usuario ciudadano

  * **Estímulo:** Carga de documento que contiene datos personales sensibles

  * **Artefacto:** Servicio de gestión de documentos y almacenamiento

  * **Ambiente:** Producción, tráfico normal

  * **Respuesta:** Documento se cifra en tránsito y en reposo, y el acceso está restringido por roles; las descargas requieren token con vencimiento.

  * **Medida:** 100% de documentos cifrados; auditoría log registra acceso y modificaciones.

* **6. Árbol de priorización de atributos de calidad**

Prioridad Alta
├─ Disponibilidad
├─ Seguridad
├─ Rendimiento (tiempo de respuesta)


Prioridad Media
├─ Escalabilidad
├─ Usabilidad/Accesibilidad


Prioridad Baja (pero requerida)
├─ Mantenibilidad/Extensibilidad
├─ Portabilidad

**Criterio de priorización:** Disponibilidad y seguridad se priorizan por impacto directo en confianza ciudadana y cumplimiento legal; rendimiento por experiencia de usuario; escalabilidad para soportar picos; usabilidad para adopción.

