# PRD Ligero — FTGO (Food To Go)

## 1. Contexto y objetivos
FTGO (Food To Go) es una plataforma de delivery que conecta consumidores con restaurantes ofreciendo entrega de comida a domicilio. La aplicación ya opera como un monolito Java empaquetado como WAR, acumulando síntomas típicos del “infierno monolítico” (Cap 1 del libro *Microservices Patterns* de Chris Richardson) que dificultan el escalado y el aislamiento de fallos.

Este PRD define la arquitectura objetivo para habilitar una migración incremental hacia microservicios usando Strangler Fig (18-24 meses), de modo que los equipos puedan descomponer el monolito progresivamente mientras se preservan NFRs críticos del negocio. El PRD sirve como entrada para el FSD y para ADRs arquitectónicos.

## 2. Stakeholders
| Rol | Necesidad principal |
|---|---|
| Consumidor | UX rápida y transparencia del estado del pedido |
| Restaurante | Gestión de tickets y control de carga de cocina |
| Courier | Asignaciones cercanas, rutas optimizadas y pago confiable |
| Empleado FTGO (back office) | Visibilidad, reportes y resolución de incidentes |
| Equipo de arquitectura | Calidad arquitectónica y trazabilidad para migración incremental |
| Sistemas externos (Stripe, Google Maps, SendGrid, Twilio) | Integración estable con SLAs predecibles |

## 3. Capacidades de negocio
### CB-01 Consumer Management
Registro, perfiles, direcciones y preferencias de los consumidores para habilitar una experiencia consistente y correcta al momento de ordenar y recibir seguimiento del pedido. [Brief §A.3] o [Libro Cap 2].

### CB-02 Restaurant Management
Registro de restaurantes, menús, horarios y disponibilidad para que la plataforma ofrezca opciones válidas y respete la capacidad operacional del restaurante. [Brief §A.3] o [Libro Cap 2].

### CB-03 Order Taking
Validación de solicitudes, cálculo de totales y confirmación del pedido asegurando confiabilidad del flujo de compra y un estado inicial correcto del pedido. [Brief §A.3] o [Libro Cap 2].

### CB-04 Order Fulfillment / Kitchen
Gestión de tickets entregados al restaurante y seguimiento del estado de preparación para permitir aceptación/rechazo y actualización del estado del pedido hacia el consumidor. [Brief §A.3] o [Libro Cap 2].

### CB-05 Delivery
Asignación de couriers, optimización de rutas y tracking en tiempo real para mejorar tiempos y transparencia del estado de entrega. [Brief §A.3] o [Libro Cap 2].

### CB-06 Billing & Accounting
Cobros, comisiones y payouts a restaurantes y couriers, incluyendo la delegación PCI-DSS al proveedor de pago (Stripe) y la consistencia del ciclo de facturación. [Brief §A.3] o [Libro Cap 2].

### CB-07 Notifications
Emails, SMS y push para confirmaciones, alertas y recibos, sincronizados con eventos del pedido y estados relevantes para los usuarios y operadores. [Brief §A.3] o [Libro Cap 2].

## 4. Requisitos no funcionales
### NFR-01: Latencia UX
- Métrica: p95 < 200 ms para acciones del consumidor en la app.
- Origen: [Brief §A.4 Latencia UX]
- Justificación: garantiza una experiencia percibida rápida en horarios de alta demanda.

### NFR-02: Disponibilidad del flujo de toma de pedidos
- Métrica: ≥ 99.9% mensual del flujo de toma de pedidos.
- Origen: [Brief §A.4 Disponibilidad]
- Justificación: el negocio depende directamente de que el consumidor pueda ordenar.

### NFR-03: Disponibilidad de tracking en tiempo real
- Métrica: ≥ 99.5% mensual para tracking en tiempo real.
- Origen: [Brief §A.4 Disponibilidad]
- Justificación: permite degradación temporal controlada sin detener el flujo completo.

### NFR-04: Escalabilidad horizontal
- Métrica: capacidad de escalar en X-axis y Y-axis conforme al Scale Cube (soportar tráfico pico 5x).
- Origen: [Brief §A.4 Escalabilidad horizontal]
- Justificación: se requiere crecer de forma independiente por componentes.

### NFR-05: Tolerancia a fallos externos
- Métrica: el sistema toma pedidos aun cuando Stripe esté caído, usando cola de retry para pagos.
- Origen: [Brief §A.4 Tolerancia a fallos externos]
- Justificación: el pedido debe poder registrarse incluso si el pago se resuelve luego.

### NFR-06: Consistencia de datos
- Métrica: consistencia eventual entre servicios; fuerte consistencia dentro del aggregate de un pedido.
- Origen: [Brief §A.4 Consistencia de datos]
- Justificación: evita inconsistencias críticas del pedido manteniendo flexibilidad entre servicios.

### NFR-07: Trazabilidad
- Métrica: cobertura de correlation ID y distributed tracing end-to-end por acción del consumidor.
- Origen: [Brief §A.4 Trazabilidad]
- Justificación: imprescindible para operar y depurar durante migración incremental.

### NFR-08: Migración incremental
- Métrica: migración incremental con Strangler Fig con horizonte de 18-24 meses.
- Origen: [Brief §A.4 Migración incremental]
- Justificación: descarta big-bang y reduce riesgo sobre el monolito.

## 5. Alcance
### Dentro del alcance
- Definir el contexto, stakeholders, capacidades de negocio y NFRs trazables para permitir FSD y ADRs posteriores.
- Asegurar que la arquitectura objetivo soporte migración incremental Strangler Fig sin reemplazo de golpe del monolito legacy.
- Establecer NFRs de escalabilidad, latencia UX, disponibilidad y tolerancia a fallos con trazabilidad a restricciones del brief.

### Fuera del alcance
- Decisiones técnicas de implementación (estilo de comunicación exacto, bases de datos específicas por servicio, etc.); estas se detallan en ADRs.
- Reemplazo “big-bang” del monolito: el monolito NO se reemplaza de golpe; se mantiene convivencia temporal durante la migración.


