# ADR — Estilo arquitectónico para FTGO
**Status:** Proposed

## Contexto
FTGO debe migrar desde un monolito Java empaquetado como WAR hacia una arquitectura de microservicios. El monolito presenta síntomas del infierno monolítico (Cap 1 del libro *Microservices Patterns*), que incluyen dificultad de escalar, falta de aislamiento de fallos y complejidad operativa asociada al tamaño del código.

Esta decisión es necesaria ahora porque el brief impone una estrategia de migración incremental obligatoria (Strangler Fig con horizonte 18–24 meses) y exige NFRs estrictos: latencia UX p95 < 200 ms, disponibilidad del flujo de toma de pedidos 99.9% mensual y tolerancia a fallos externos (por ejemplo, el sistema debe poder tomar pedidos aunque Stripe esté caído usando cola de retry) [Brief §A.4]. El estilo arquitectónico elegido condiciona cómo se descomponen capacidades, cómo se realiza la convivencia monolito/servicios y cómo se mantiene trazabilidad end-to-end con correlation ID.

## Opciones consideradas

### Opción 1: Mantener monolito modularizado (Modular Monolith)
**Descripción:** Mantener un deployable único (WAR) con reorganización modular interna, mejorando límites y desacoplando módulos gradualmente.

**Pros:**
- Disminuye el acoplamiento interno sin introducir el costo completo de microservicios.
- Facilita la migración incremental (compatible con Strangler Fig desde la perspectiva de evolución gradual).

**Contras:**
- Escalado horizontal independiente se ve limitado por el empaquetado/deploy único.
- Aislamiento de fallos y resiliencia por dependencia externa puede quedar acotado.

**Impacto en NFRs:**
- NFR-04 (Escalabilidad horizontal): ✗
- NFR-05 (Tolerancia a fallos externos): △
- NFR-08 (Migración incremental): ✓

### Opción 2: Microservicios por capacidad de negocio (Decompose by Business Capability, Cap 2)
**Descripción:** Descomponer el sistema en microservicios alineados con capacidades (Consumer Management, Restaurant Management, Order Taking, Order Fulfillment/Kitchen, Delivery, Billing & Accounting, Notifications) y operar con fronteras claras de dominio.

**Pros:**
- Escalado horizontal independiente por servicio, alineado con tráfico pico 5x [Brief §A.4].
- Mayor aislamiento de fallos y posibilidad de resiliencia por dependencia externa.

**Contras:**
- Mayor complejidad operacional inicial y riesgo de impacto en latencia UX si se introduce demasiada comunicación síncrona.
- Requiere instrumentación y disciplina fuerte para mantener consistencia (eventual entre servicios) y trazabilidad.

**Impacto en NFRs:**
- NFR-04 (Escalabilidad horizontal): ✓
- NFR-05 (Tolerancia a fallos externos): ✓
- NFR-01 (Latencia UX): △
- NFR-08 (Migración incremental): △ (si no se diseña convivencia con Strangler Fig)

### Opción 3: Arquitectura híbrida con Strangler Fig progresivo
**Descripción:** Adoptar un estilo híbrido donde el monolito legacy permanece como fuente para capacidades no migradas; se extraen progresivamente capacidades a servicios independientes, usando patrones de convivencia (Strangler Fig) para enrutar solicitudes y orquestar el avance sin reemplazo big-bang.

**Pros:**
- Cumple explícitamente la migración incremental Strangler Fig descartando big-bang [Brief §A.4].
- Permite priorizar la extracción de capacidades que más presionan NFRs (por ejemplo, flujos vinculados a dependencias externas como pagos/notificaciones/tracking).
- Facilita escalado e aislamiento focalizado por servicio, mejorando tolerancia a fallos externos.

**Contras:**
- Complejidad temporal de integración (monolito + servicios), con riesgo de inconsistencias si no se gestionan fronteras.
- Trazabilidad y coordinación end-to-end requieren disciplina para mantener correlation ID y distributed tracing.

**Impacto en NFRs:**
- NFR-04 (Escalabilidad horizontal): ✓
- NFR-05 (Tolerancia a fallos externos): ✓
- NFR-08 (Migración incremental): ✓
- NFR-07 (Trazabilidad): △/✓ (depende de instrumentación)

## Decisión
Se elige **la Opción 3: Arquitectura híbrida con Strangler Fig progresivo**.

Razón: el brief establece migración incremental Strangler Fig con horizonte 18–24 meses y prohíbe el reemplazo big-bang [Brief §A.4]. Además, los NFRs de escalabilidad horizontal y tolerancia a fallos externos requieren que el sistema pueda aislar fallos y escalar independientemente, lo cual es más viable extrayendo capacidades gradualmente como servicios (alineado con Cap 1 y Cap 2 del libro: motivación por síntomas del monolito y descomposición por capacidades).

## Consecuencias

### Consecuencias positivas
- Cumple la restricción de migración incremental con Strangler Fig (evita big-bang) [Brief §A.4].
- Permite mejorar escalabilidad y aislamiento por capacidades extraídas, apoyando el tráfico pico 5x mediante escalado horizontal [Brief §A.4].
- Mejora la resiliencia frente a fallos externos (ej. Stripe) al aislar el proceso de pago y aplicar retry sin bloquear el flujo principal [Brief §A.4].
- Facilita mantener trazabilidad end-to-end mediante correlation ID y distributed tracing al definir estándares de instrumentación en la arquitectura [Brief §A.4].

### Consecuencias negativas
- Aumenta temporalmente la complejidad operativa por convivencia monolito/servicios (enrutamiento, consistencia de estados y observabilidad).
- Incrementa el costo de ingeniería para asegurar consistencia (eventual entre servicios) y fronteras de aggregates durante la transición [Brief §A.4].
- Riesgo de que la latencia UX p95 se degrade si se introducen dependencias síncronas adicionales en el path del consumidor durante convivencia.


