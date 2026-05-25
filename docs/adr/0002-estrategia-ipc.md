# ADR 0002 — Estrategia IPC para FTGO
**Status:** Accepted

## Contexto
En FTGO, la migración de un monolito hacia microservicios (vía Strangler Fig) implica múltiples puntos de integración entre componentes. La arquitectura resultante debe permitir que el flujo del consumidor (toma de pedido) mantenga latencia UX < 200 ms p95 [Brief §A.4 Latencia UX], y a la vez asegurar que el sistema sea resiliente cuando dependencias externas fallen.

En particular, el brief exige tolerancia a fallos externos: el sistema debe poder tomar pedidos aunque la pasarela de pago Stripe esté caída (con cola de retry) [Brief §A.4 Tolerancia a fallos externos]. Además, el brief acepta consistencia eventual entre servicios y requiere consistencia fuerte dentro del aggregate de un pedido [Brief §A.4 Consistencia de datos]. Para permitir depuración y auditoría durante la migración, la trazabilidad end-to-end debe estar habilitada con correlation ID y distributed tracing [Brief §A.4 Trazabilidad].

La decisión aquí es definir el **mecanismo de comunicación predominante entre servicios** (IPC) para equilibrar latencia en el path del consumidor con confiabilidad y consistencia de eventos.

## Restricciones que esta decisión debe respetar
- Tolerancia a fallos externos (Stripe puede estar caído; toma de pedidos con cola de retry) [Brief §A.4]
- Latencia < 200 ms p95 para acciones del consumidor (no degradar el path síncrono) [Brief §A.4]
- Consistencia eventual entre servicios aceptada (con fuerte dentro del aggregate) [Brief §A.4]
- Trazabilidad end-to-end con correlation ID [Brief §A.4]

Referencia obligatoria de patrones:
- Patrón Saga para el flujo de pago (Libro Cap 4)
- Patrón Transactional Outbox para garantía de entrega de mensajes (Libro Cap 3)

## Opciones consideradas

### Opción 1: REST/HTTP síncrono entre todos los servicios
**Descripción:** Los servicios se comunican mediante llamadas síncronas REST/HTTP, incluso para notificaciones y propagación de estados.

**Pros:**
- Simplifica el razonamiento de flujos: un request del consumidor puede “atravesar” servicios.
- Reduce la necesidad de infraestructura de mensajería para eventos.

**Contras:**
- Propaga fallos: si Stripe falla o hay latencia de red entre servicios, el path del consumidor puede exceder el SLA de latencia UX [Brief §A.4].
- Empuja a acoplar la temporización entre servicios, dificultando garantizar consistencia eventual y resiliencia.

**Impacto en NFRs:**
- NFR-01 (Latencia UX): ✗ (riesgo de superar p95 por red/cascadas)
- NFR-05 (Tolerancia a fallos externos): ✗ (si Stripe cae, llamadas síncronas se degradan)
- NFR-06 (Consistencia): △ (posible eventual, pero con mayor fragilidad)
- NFR-07 (Trazabilidad): ✓ (más fácil mantener correlation en un request), pero a costa de acoplamiento

### Opción 2: Mensajería asíncrona con broker (Apache Kafka) para todos los flujos
**Descripción:** Se usa Kafka para orquestar tanto el path de eventos como la comunicación entre servicios; el consumidor interactúa contra endpoints que publican/consumen eventos.

**Pros:**
- Aísla fallos externos: el sistema puede continuar tomando pedidos y luego resolver pagos vía reintentos/compensaciones (Saga) [Brief §A.4].
- Favorece consistencia eventual entre servicios [Brief §A.4 Consistencia de datos].

**Contras:**
- Latencia UX: si el path del consumidor depende de consumo asíncrono, el p95 puede degradarse [Brief §A.4].
- Complejidad: más difícil de garantizar respuestas inmediatas sin introducir “read models”/proyecciones.

**Impacto en NFRs:**
- NFR-01 (Latencia UX): △ (puede cumplirse con diseño, pero no es trivial)
- NFR-05 (Tolerancia a fallos externos): ✓ (cola/retries y resiliencia natural)
- NFR-06 (Consistencia): ✓ (eventos + eventual por diseño)
- NFR-07 (Trazabilidad): ✓ (con correlation ID en eventos + tracing)

### Opción 3: Híbrido — REST síncrono para queries del consumidor, Kafka async para eventos de dominio
**Descripción:** Para operaciones síncronas en el path del consumidor (queries/lecturas orientadas a UX) se usa REST/HTTP. Para cambios de estado/eventos de dominio (OrderCreated, TicketCreated, DeliveryAssigned, etc.) se usa mensajería asíncrona con broker (Kafka). Se integra el flujo de pago con Saga (Libro Cap 4) y se garantiza entrega con Transactional Outbox (Libro Cap 3).

**Pros:**
- Cumple latencia UX: el endpoint del consumidor puede responder rápidamente usando un modelo de lectura consistente con el aggregate local, minimizando hops en el path [Brief §A.4 Latencia UX].
- Cumple tolerancia a fallos externos: el sistema puede registrar el pedido y luego orquestar pago con Saga; si Stripe cae, se reintenta mediante cola/reintentos sin bloquear al consumidor [Brief §A.4 Tolerancia a fallos externos].
- Permite consistencia eventual entre servicios al propagar eventos async, manteniendo fuerte consistencia dentro del aggregate del pedido [Brief §A.4 Consistencia de datos].
- Asegura trazabilidad end-to-end con correlation ID propagado (y capturado en eventos) [Brief §A.4].

**Contras:**
- Requiere disciplina de diseño para fronteras de consistencia y para evitar “doble escritura” o duplicados de eventos.
- Exige implementación cuidadosa de Transactional Outbox (Libro Cap 3) para garantizar entrega y coherencia entre base de datos y publicación de eventos.

**Impacto en NFRs:**
- NFR-01 (Latencia UX): ✓ (path consumidor optimizado con REST/lecturas)
- NFR-05 (Tolerancia a fallos externos): ✓ (Saga + reintentos async)
- NFR-06 (Consistencia): ✓ (eventos para eventual; fuerte dentro del aggregate)
- NFR-07 (Trazabilidad): ✓ (correlation ID + tracing en eventos)

## Decisión
Se elige **la Opción 3: Híbrido — REST síncrono para queries del consumidor, Kafka async para eventos de dominio**.

Justificación:
- El brief prioriza latencia UX estricta para el consumidor (< 200 ms p95) [Brief §A.4 Latencia UX]. Con un híbrido, las respuestas inmediatas para lectura/consultas no quedan atadas a la latencia de múltiples colas.
- El brief exige tolerancia a fallos externos: el sistema debe tomar pedidos incluso si Stripe está caído, usando cola de retry [Brief §A.4]. Esto encaja naturalmente con mensajería async para propagar estado y con el patrón **Saga** para orquestar/compensar el flujo de pago (Libro Cap 4).
- Para garantizar consistencia de publicación de eventos (evitar pérdida o incoherencia entre transacción y evento), se emplea el patrón **Transactional Outbox** (Libro Cap 3).
- Finalmente, el brief exige trazabilidad end-to-end con correlation ID [Brief §A.4]; en el enfoque híbrido se puede propagar correlation ID en eventos async y mantener distributed tracing.

## Consecuencias
### Positivas
- El path del consumidor puede mantenerse dentro de p95 al minimizar dependencia de asincronía en la respuesta inmediata [Brief §A.4 Latencia UX].
- Se logra tolerancia a fallos externos con Saga para pago y reintentos asincrónicos, permitiendo tomar pedidos aunque Stripe falle [Brief §A.4 Tolerancia a fallos externos].
- La comunicación asíncrona habilita consistencia eventual entre servicios aceptada por el brief, reduciendo acoplamiento temporal [Brief §A.4 Consistencia de datos].
- Mejora la trazabilidad end-to-end con correlation ID propagado y capturado en eventos [Brief §A.4 Trazabilidad].

### Negativas
- Aumenta la complejidad de ingeniería (mensajería, idempotencia, duplicados, y reconciliación de read models).
- Depende de implementación correcta de Transactional Outbox para evitar inconsistencias entre base de datos y eventos (Libro Cap 3).
- Incrementa el esfuerzo operativo de observabilidad (tracing y correlación) y requiere gobernanza de eventos para evitar drift semántico.

## Follow-ups
- ADR-0003: Estrategia de datos y consistencia (fronteras de aggregate, eventual vs fuerte, y read models) coherente con la IPC híbrida [Brief §A.4 Consistencia de datos].
- Validar con POC: flujo de pago con Saga (Libro Cap 4) y garantía de publicación de eventos con Transactional Outbox (Libro Cap 3), midiendo latencia UX p95 en el endpoint del consumidor y verificando recuperación cuando Stripe está caído [Brief §A.4].

