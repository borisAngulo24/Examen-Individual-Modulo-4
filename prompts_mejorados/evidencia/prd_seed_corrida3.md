# PRD Ligero — FTGO (Food To Go)

## 1. Contexto y objetivos
FTGO (Food To Go) es una plataforma de marketplace de delivery de comida que conecta consumidores con restaurantes para ofrecer entrega a domicilio. Actualmente el negocio opera como un monolito Java empaquetado como WAR, acumulando síntomas del “infierno monolítico” (Cap 1 del libro *Microservices Patterns*): builds lentos, escalado conflictivo, aislamiento de fallos insuficiente y lock-in tecnológico.

Este PRD define las bases para documentar una arquitectura objetivo orientada a microservicios mediante migración incremental (Strangler Fig) durante 18–24 meses. El propósito es servir como entrada para derivar un FSD y ADRs arquitectónicos manteniendo trazabilidad explícita a los NFRs y restricciones del brief (Anexo A).

## 2. Stakeholders
- Consumidor: UX rápida y transparencia del estado del pedido.
- Restaurante: gestión de tickets y control de carga de cocina.
- Courier: asignaciones cercanas, rutas optimizadas y pago confiable.
- Empleado FTGO (back office): visibilidad, reportes y resolución de incidentes.
- Equipo de arquitectura: calidad arquitectónica, mantenibilidad y trazabilidad para migración incremental.
- Sistemas externos (Stripe, Google Maps, SendGrid, Twilio): integración estable y SLAs predecibles.

## 3. Capacidades de negocio
### CB-01 Consumer Management
Gestiona registro, perfiles, direcciones y preferencias de los consumidores. [Brief §A.3] / [Libro Cap 2]

### CB-02 Restaurant Management
Gestiona restaurantes registrados, menús, horarios y disponibilidad. [Brief §A.3] / [Libro Cap 2]

### CB-03 Order Taking
Toma de pedidos: validación, cálculo del total y confirmación del pedido. [Brief §A.3] / [Libro Cap 2]

### CB-04 Order Fulfillment / Kitchen
Tickets entregados al restaurante y estado de preparación para habilitar aceptación/rechazo y sincronizar el flujo hacia el consumidor. [Brief §A.3] / [Libro Cap 2]

### CB-05 Delivery
Asignación de couriers, rutas y tracking en tiempo real. [Brief §A.3] / [Libro Cap 2]

### CB-06 Billing & Accounting
Cobros, comisiones y payouts a restaurantes y couriers, incorporando PCI-DSS delegada a Stripe. [Brief §A.3] / [Libro Cap 2]

### CB-07 Notifications
Emails, SMS y push: confirmaciones, alertas y recibos. [Brief §A.3] / [Libro Cap 2]

## 4. Requisitos no funcionales
### NFR-01: Latencia UX
- Métrica: p95 < 200 ms para acciones del consumidor.
- Origen: [Brief §A.4 Latencia UX]
- Justificación: la app debe sentirse inmediata durante horarios pico.

### NFR-02: Disponibilidad del flujo de toma de pedidos
- Métrica: 99.9% mensual mínimo del flujo de toma de pedidos.
- Origen: [Brief §A.4 Disponibilidad]
- Justificación: el negocio depende del checkout y confirmación del pedido.

### NFR-03: Disponibilidad del tracking en tiempo real
- Métrica: 99.5% mensual mínimo del tracking en tiempo real.
- Origen: [Brief §A.4 Disponibilidad]
- Justificación: el brief permite degradación temporal sin detener el sistema.

### NFR-04: Escalabilidad horizontal
- Métrica: escalado independiente en X-axis e Y-axis (Scale Cube), soportando tráfico pico 5x.
- Origen: [Brief §A.4 Escalabilidad horizontal]
- Justificación: crecimiento debe ser sostenible por capacidad.

### NFR-05: Tolerancia a fallos externos
- Métrica: tomar pedidos aunque la pasarela de pago esté caída (cola de retry); degradación temporal posible para mapas.
- Origen: [Brief §A.4 Tolerancia a fallos externos]
- Justificación: resiliencia ante fallas de proveedores.

### NFR-06: Consistencia de datos
- Métrica: consistencia eventual entre servicios, fuerte dentro del aggregate de un pedido.
- Origen: [Brief §A.4 Consistencia de datos]
- Justificación: garantiza integridad del estado del pedido y flexibilidad operativa.

### NFR-07: Trazabilidad
- Métrica: end-to-end con correlation ID y distributed tracing para acciones del consumidor.
- Origen: [Brief §A.4 Trazabilidad]
- Justificación: necesaria para depurar y auditar durante migración incremental.

### NFR-08: Migración incremental
- Métrica: migración con Strangler Fig durante 18–24 meses.
- Origen: [Brief §A.4 Migración incremental]
- Justificación: el monolito debe convivir mientras se migra por etapas.

## 5. Alcance
### Dentro del alcance
- PRD ligero para FTGO con objetivos, stakeholders, capacidades de negocio y NFRs.
- Trazabilidad explícita de NFRs a restricciones del brief.
- Preparar insumos para FSD y ADRs sin incluir decisiones técnicas específicas.

### Fuera del alcance
- Reemplazo del monolito de golpe: el monolito NO se reemplaza de forma inmediata; se mantiene la convivencia durante la migración.
- Decisiones técnicas de implementación (p. ej., mecanismo IPC, patrones de datos o tecnologías específicas), reservadas para ADRs.

