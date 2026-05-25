# PRD Ligero — FTGO (Food To Go)

## 1. Contexto y Objetivos
FTGO (Food To Go) es una plataforma de delivery que conecta consumidores con restaurantes para entregar comida a domicilio. Hoy opera desde hace varios años como una aplicación monolítica Java empaquetada como WAR, acumulando síntomas del “infierno monolítico” que afectan builds lentos, escalado conflictivo entre módulos, aislamiento de fallos y bloqueo del equipo por el tamaño del código (síntomas descritos en el Cap 1 del libro).

La dirección de FTGO decidió migrar hacia microservicios para sostener el crecimiento. Este PRD define los objetivos, capacidades y restricciones no funcionales necesarias para documentar una arquitectura objetivo que habilite migración incremental con Strangler Fig (18-24 meses), sin reemplazar el monolito de golpe, de manera que los equipos puedan iniciar la descomposición progresiva y reducir riesgo operativo.

## 2. Stakeholders
| Rol | Necesidad principal |
|---|---|
| Consumidor | UX rápida y transparencia del estado del pedido |
| Restaurante | Gestión de tickets y control de carga de cocina |
| Courier | Asignaciones cercanas y pago confiable con rutas optimizadas |
| Empleado FTGO (back office) | Visibilidad, reportes y resolución de incidentes |
| Equipo de arquitectura | Calidad arquitectónica y trazabilidad para migración incremental |
| Sistemas externos (Stripe, Google Maps, SendGrid, Twilio) | Integración estable con SLAs predecibles |

## 3. Capacidades de Negocio
### CB-01 Consumer Management
Gestiona registro, perfiles, direcciones y preferencias de consumidores para habilitar una experiencia consistente al momento de ordenar y dar seguimiento al pedido. [Brief §A.3]

### CB-02 Restaurant Management
Administra restaurantes registrados, menús, horarios y disponibilidad para que el consumidor pueda seleccionar opciones válidas y que el restaurante reciba pedidos según su capacidad operativa. [Brief §A.3]

### CB-03 Order Taking
Permite tomar pedidos: validación, cálculo de total y confirmación del pedido para asegurar confiabilidad del flujo de compra y consistencia del estado inicial del pedido. [Brief §A.3]

### CB-04 Order Fulfillment / Kitchen
Gestiona tickets entregados al restaurante y el estado de preparación para sincronizar la aceptación/rechazo y los cambios de estado del pedido hacia el consumidor. [Brief §A.3]

### CB-05 Delivery
Abarca asignación de couriers, rutas y tracking en tiempo real para optimizar tiempos de entrega y proporcionar seguimiento confiable del pedido. [Brief §A.3]

### CB-06 Billing & Accounting
Controla cobros, comisiones y payouts a restaurantes y couriers para sostener el modelo de negocio y asegurar coherencia del ciclo de pago. [Brief §A.3]

### CB-07 Notifications
Envía emails, SMS y push para confirmaciones, alertas y recibos, alineando comunicaciones con el estado del pedido y eventos relevantes del dominio. [Brief §A.3]

## 4. Requisitos No Funcionales
### NFR-01: Latencia UX
- Métrica: < 200 ms p95 en acciones del consumidor.
- Origen: [Brief §A.4 Latencia UX]
- Justificación: proteger la experiencia percibida en horarios pico.

### NFR-02: Disponibilidad del flujo de toma de pedidos
- Métrica: 99.9% mensual de disponibilidad para el flujo de toma de pedidos.
- Origen: [Brief §A.4 Disponibilidad]
- Justificación: asegurar que el consumidor pueda ordenar con alta confiabilidad.

### NFR-03: Disponibilidad de tracking en tiempo real
- Métrica: 99.5% mensual de disponibilidad para tracking en tiempo real.
- Origen: [Brief §A.4 Disponibilidad]
- Justificación: permitir degradación temporal en tracking sin frenar el negocio.

### NFR-04: Escalabilidad horizontal
- Métrica: escalado horizontal con capacidad de crecer en X-axis y Y-axis (Scale Cube) según demanda.
- Origen: [Brief §A.4 Escalabilidad horizontal]
- Justificación: soportar tráfico pico de 5x en almuerzo y cena.

### NFR-05: Tolerancia a fallos externos
- Métrica: toma de pedidos tolerante a caída de pasarela de pago mediante cola de retry para pagos.
- Origen: [Brief §A.4 Tolerancia a fallos externos]
- Justificación: el sistema debe continuar el flujo principal aun si pagos están indisponibles.

### NFR-06: Consistencia de datos
- Métrica: consistencia eventual entre servicios y fuerte dentro del aggregate de un pedido.
- Origen: [Brief §A.4 Consistencia de datos]
- Justificación: equilibrio entre escalabilidad y consistencia necesaria para el estado del pedido.

### NFR-07: Trazabilidad end-to-end
- Métrica: cobertura de correlation ID y distributed tracing para acciones del consumidor end-to-end.
- Origen: [Brief §A.4 Trazabilidad]
- Justificación: habilitar debugging, auditoría y análisis de fallas durante migración incremental.

### NFR-08: Migración incremental
- Métrica: migración incremental mediante Strangler Fig con horizonte de 18-24 meses.
- Origen: [Brief §A.4 Migración incremental]
- Justificación: evitar big-bang y reducir riesgo sobre el monolito legacy.

## 5. Alcance
### Dentro del alcance
- Documentar una arquitectura objetivo para FTGO que permita migración incremental de monolito a microservicios vía Strangler Fig (18-24 meses).
- Definir stakeholders, capacidades de negocio y requisitos no funcionales trazables para derivar FSD y ADRs.
- Alinear el diseño con restricciones de trazabilidad, consistencia, disponibilidad, escalabilidad y tolerancia a fallos externos descritas en el brief.

### Fuera del alcance
- Reemplazo del monolito de golpe: se asume convivencia temporal y migración progresiva.
- Decisiones técnicas de implementación (p. ej., tecnologías específicas por componente): esas se documentarán en ADRs.
- Exhaustividad funcional: este PRD es “ligero” para habilitar los documentos siguientes (FSD y ADRs), no para cubrir cada caso operacional del sistema.

