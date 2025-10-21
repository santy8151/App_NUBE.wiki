# Requisitos No Funcionales — Plataforma Web de Juegos en la Nube

---

## 1. Rendimiento y latencia

- **Descripción:** Tiempo de respuesta de la UI y latencia de operaciones críticas (login, cola, carga de iframe).
- **Meta:** Tiempo de respuesta ≤ 200 ms para páginas estáticas; ≤ 500 ms para operaciones de login/consulta de cola. Latencia de carga inicial del iframe ≤ 2 s desde el click hasta render mínimo.
- **Validación:** Pruebas de carga con 1.000 usuarios concurrentes; 95 % de peticiones cumplen el umbral.

## 2. Escalabilidad

- **Descripción:** Capacidad para aumentar usuarios y sesiones de juego sin degradación notable.
- **Meta:** Escalar horizontalmente para soportar 10× la carga inicial mínima (ej.: de 1k → 10k sesiones concurrentes) mediante auto‑scaling.
- **Validación:** Simulación de picos y verificación de auto‑scale; tiempo de escalado < 2 minutos para añadir instancias.

## 3. Disponibilidad y SLA

- **Descripción:** Tiempo en que el servicio está accesible.
- **Meta:** Disponibilidad anual ≥ 99.9% (máx ≈ 8.8 horas de inactividad planificada/no planificada por año).
- **Validación:** Monitorización y reportes mensuales; comprobación de uptime mediante herramientas de monitorización externas.

## 4. Confiabilidad y recuperación (RTO/RPO)

- **Descripción:** Capacidad de recuperación ante fallos.
- **Meta:** RTO ≤ 5 minutos para servicios críticos; RPO ≤ 5 minutos para estados de cola y tokens.
- **Validación:** Simulacros de fallo y recuperación documentados; restauración dentro de RTO/RPO.

## 5. Consistencia y durabilidad de datos

- **Descripción:** Integridad de la tabla hash (usuarios), colas y árbol de anuncios.
- **Meta:** Transacciones atómicas para operaciones críticas; persistencia en almacenamiento redundante (replicación).
- **Validación:** Pruebas ACID/consistencia en operaciones concurrentes; chequeos de integridad periódicos.

## 6. Seguridad

- **Descripción:** Protección contra acceso no autorizado, manipulación de tokens y ataques web.
- **Requisitos clave:**
  - Autenticación segura (OAuth2 / JWT con expiración corta).
  - Comunicación TLS 1.2+ obligatoria.
  - Almacenamiento de credenciales con hashing (bcrypt/argon2).
  - Protección contra CSRF, XSS, SQL Injection y rate limiting.
- **Validación:** Escaneo de vulnerabilidades, pruebas de penetración anuales, mitigación de OWASP Top 10.

## 7. Privacidad y cumplimiento

- **Descripción:** Manejo de datos personales conforme a leyes aplicables (p. ej. GDPR / normativa local).
- **Meta:** Políticas de retención claras; eliminación segura de datos a petición del usuario dentro de 30 días.
- **Validación:** Documentación de flujos de datos, auditoría de retención y proceso de eliminación.

## 8. Observabilidad y telemetría

- **Descripción:** Logs, métricas y trazas para diagnosticar rendimiento y errores.
- **Requisitos:**
  - Logs estructurados (request id), retención mínima 90 días.
  - Métricas de negocio y sistema (CPU, memoria, latencia de cola, tokens consumidos) expuestas en dashboard.
  - Trazas distribuidas para requests que atraviesan servicios.
- **Validación:** Dashboards activos y alertas configuradas; tiempo medio de detección de anomalía < 2 min.

## 9. Manejo de errores y degradación controlada

- **Descripción:** Comportamiento ante fallos parciales (p. ej. caída del proveedor de iframes o del servicio de anuncios).
- **Requisitos:**
  - Fallback UI (mensaje claro, retry exponencial).
  - Degradación progresiva: priorizar sesiones premium y liberar recursos para mantener estabilidad.
- **Validación:** Pruebas de chaos engineering forzando la indisponibilidad de servicios externos.

## 10. Disponibilidad de recursos y priorización

- **Descripción:** Reglas y límites de uso (tokens, colas) implementadas en la capa de negocio.
- **Meta:** Enforcement de cuotas: 10 tokens diarios para usuarios free; premium sin publicidad ni límites. Rate limits por IP/usuario documentados.
- **Validación:** Tests funcionales que simulan consumo y verifican límites y replenishment diario automático.

## 11. Mantenibilidad y calidad del código

- **Descripción:** Facilidad para añadir features y corregir bugs.
- **Requisitos:**
  - Cobertura de tests unitarios ≥ 70% para lógica crítica (colas, árbol ABB, auth).
  - CI/CD con linters, análisis estático y despliegue automatizado.
- **Validación:** Pipeline que bloquea merge si fallan tests o linters.

## 12. Portabilidad y compatibilidad

- **Descripción:** Soporte de navegadores y entornos.
- **Meta:** Compatible con Chrome / Firefox / Edge (últimas 3 versiones) y navegadores móviles Android (WebView); diseño responsive.
- **Validación:** Pruebas E2E en los navegadores objetivo.

## 13. Usabilidad y accesibilidad

- **Descripción:** Interfaz usable en equipos de bajos recursos y accesible.
- **Requisitos:**
  - First Contentful Paint ≤ 1.5 s en conexiones ADSL.
  - Cumplimiento mínimo WCAG 2.1 AA (contraste, navegación por teclado, tamaños de texto).
- **Validación:** Auditoría de accesibilidad y pruebas con usuarios en dispositivos de baja gama.

## 14. Legal y anuncios

- **Descripción:** Gestión de anuncios conforme a normativas (contenido, privacidad) y control de priorización en ABB.
- **Requisitos:**
  - Consentimiento de cookies para anuncios personalizados.
  - Registro de impresiones y clics para facturación de anunciantes (logs inmutables).
- **Validación:** Revisión legal y pruebas de cálculo de impresiones correctas.

## 15. Backup y retención

- **Descripción:** Políticas de respaldo para BD y estado de colas.
- **Meta:** Backups diarios con retención 30 días; snapshots críticos cada 6 horas para datos en memoria si aplica.
- **Validación:** Restauración de un backup de muestra en staging con éxito.

## 16. Operación y soporte

- **Descripción:** Protocolos operativos para incidencias y despliegues.
- **Requisitos:**
  - Runbook para incidentes críticos.
  - Horario de soporte definido (ej.: 09:00–21:00) y escalado 24/7 para incidentes severos.
- **Validación:** Simulacro de incidentes y revisión del runbook.

## 17. Registro / Auditoría

- **Descripción:** Trazabilidad de acciones sensibles (cambios de cuenta, pagos, logs de anuncios).
- **Meta:** Eventos auditables con usuario, timestamp e IP; retención mínima 180 días.
- **Validación:** Revisión de logs y prueba de reconstrucción de sucesos.

## 18. Eficiencia de recursos / coste operativo

- **Descripción:** Uso eficiente de CPU/memoria para reducir costes en infraestructura.
- **Requisitos:**
  - Uso de caching para metadatos de juegos y anuncios.
  - Autoscaling con límites de coste mensuales configurables.
- **Validación:** Reporte mensual de coste por usuario y plan de optimización si se supera el umbral.

---