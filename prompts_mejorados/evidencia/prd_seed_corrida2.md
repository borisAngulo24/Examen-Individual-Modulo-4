# PRD Ligero — FTGO (Food To Go)

## 1. Contexto y objetivos
FTGO (Food To Go) es una plataforma que conecta consumidores con restaurantes para entregar comida a domicilio. En la situación actual, FTGO opera como una aplicación monolítica Java empaquetada como WAR. La migración a microservicios se impulsa por los síntomas del infierno monolítico (Cap 1 del libro *Microservices Patterns* de Chris Richardson): builds lentos, escalado conflictivo entre módulos, falta de aislamiento de fallos y lock-in tecnológico.

Este PRD define el conjunto mínimo de requisitos para documentar una arquitectura objetivo que habilite migración incremental usando Strangler Fig (18–24 meses). El objetivo de este PRD es servir como entrada para un FSD y para dos ADRs, manteniendo trazabilidad explícita desde el brief del caso FTGO (Anexo A) y el libro para que el diseño pueda ser evaluado sin inventar dominio.

## 2. Stakeholders
- Consumidor: requiere UX rápida, transparencia del estado del pedido y tracking confiable.
- Restaurante: requiere gestión de tickets, capacidad de aceptar/rechazar y control de carga de cocina.
- Courier: requiere asignaciones cercanas, rutas optimizadas y un proceso de aceptación/rechazo con timeout.
- Empleado FTGO (back office): requiere visibilidad y capacidad de resolución de incidentes.
- Equipo de arquitectura: requiere calidad arquitectónica y trazabilidad para una migración incremental.
- Sistemas externos (Stripe, Google Maps, SendGrid/Twilio): requieren integración estable con SLAs predecibles.

## 3. Capacidades de negocio
### CB-01 Consumer Management
Gestiona registro, perfiles, direcciones y preferencias de los consumidores. Esta capacidad habilita una experiencia consistente y soporta acciones del consumidor en el flujo de toma de pedidos. [Brief §A.3] / [Libro Cap 2]

### CB-02 Restaurant Management
Gestiona restaurantes registrados, menús, horarios y disponibilidad. Esto permite que el consumidor reciba opciones válidas y que el restaurante administre su capacidad operacional. [Brief §A.3] / [Libro Cap 2]

### CB-03 Order Taking
Toma de pedidos: valida disponibilidad, calcula el total y confirma el pedido. Es la capacidad base para el flujo de compra confiable del consumidor. [Brief §A.3] / [Libro Cap 2]

### CB-04 Order Fulfillment / Kitchen
Gestiona tickets entregados al restaurante y el estado de preparación. Permite la aceptación/rechazo del restaurante y actualizaciones del estado del pedido. [Brief §A.3] / [Libro Cap 2]

### CB-05 Delivery
Gestiona asignación de couriers, rutas y tracking en tiempo real. Esta capacidad habilita seguimiento confiable del pedido desde el restaurante hacia el consumidor. [Brief §A.3] / [Libro Cap 2]

### CB-06 Billing & Accounting
Cobros, comisiones y payouts a restaurantes y couriers. Incluye el manejo del pago en el ciclo de negocio, con delegación de PCI-DSS a Stripe. [Brief §A.3] / [Libro Cap 2]

### CB-07 Notifications
Emails, SMS y push para confirmaciones, alertas y recibos. Esta capacidad integra notificaciones con el estado y eventos del pedido. [Brief §A.3] / [Libro Cap 2]

## 4. Requisitos no funcionales
### NFR-01: Latencia UX
- Métrica: p95 < 200 ms para acciones del consumidor en la app.
- Origen: [Brief §A.4 Latencia UX].
- Justificación: la experiencia percibida debe responder rápido, especialmente en horarios pico.

### NFR-02: Disponibilidad del flujo de toma de pedidos
- Métrica: 99.9% mensual para el flujo de toma de pedidos.
- Origen: [Brief §A.4 Disponibilidad].
- Justificación: el negocio depende directamente de que el consumidor pueda ordenar.

### NFR-03: Disponibilidad del tracking en tiempo real
- Métrica: 99.5% mensual para tracking en tiempo real.
- Origen: [Brief §A.4 Disponibilidad].
- Justificación: el brief acepta degradación temporal del tracking sin romper el flujo de negocio.

### NFR-04: Escalabilidad horizontal
- Métrica: escalado horizontal en X-axis y Y-axis (Scale Cube) para sostener carga creciente.
- Origen: [Brief §A.4 Escalabilidad horizontal].
- Justificación: se requiere soportar tráfico pico (5x) escalando de forma independiente.

### NFR-05: Tolerancia a fallos externos (pagos)
- Métrica: el sistema puede tomar pedidos aunque Stripe esté caído, usando cola de retry para pagos.
- Origen: [Brief §A.4 Tolerancia a fallos externos].
- Justificación: la indisponibilidad del proveedor no debe bloquear el flujo de toma de pedidos.

### NFR-06: Consistencia de datos
- Métrica: consistencia eventual entre servicios, y fuerte consistencia dentro del aggregate de un pedido.
- Origen: [Brief §A.4 Consistencia de datos].
- Justificación: permite integridad dentro del pedido y flexibilidad entre servicios.

### NFR-07: Trazabilidad
- Métrica: correlation ID y distributed tracing end-to-end para acciones del consumidor.
- Origen: [Brief §A.4 Trazabilidad].
- Justificación: habilita auditoría y debug durante migración incremental.

### NFR-08: Migración incremental
- Métrica: migración incremental con Strangler Fig en un horizonte de 18–24 meses.
- Origen: [Brief §A.4 Migración incremental].
- Justificación: evita big-bang y reduce riesgo operacional del monolito.

## 5. Alcance
### Dentro del alcance
- Definir PRD ligero para FTGO con trazabilidad a restricciones y NFRs del brief.
- Cubrir las 7 capacidades de negocio del Cap 2 del libro.
- Establecer requisitos no funcionales suficientes para derivar FSD y ADRs.
- Considerar el contexto de migración incremental Strangler Fig sin reemplazo big-bang del monolito.

### Fuera del alcance
- Decisiones técnicas específicas (p. ej., mecanismo de comunicación exacto, bases de datos por servicio, tecnologías de infra) — se documentan en ADRs.
- Reemplazo de golpe del monolito: el monolito NO se reemplaza de forma inmediata; se mantiene como contexto de convivencia durante Strangler Fig.

