# ADR — Estilo arquitectónico para FTGO
**Status:** Proposed

## Contexto
FTGO parte de un monolito Java empaquetado como WAR que presenta síntomas del “infierno monolítico” descritos en el Cap 1 del libro *Microservices Patterns* de Chris Richardson: builds lentos, escalado conflictivo, aislamiento de fallos limitado y lock-in tecnológico.

La migración debe realizarse en modo incremental mediante Strangler Fig (18–24 meses) [Brief §A.4], evitando reemplazo big-bang del monolito legacy. Además, el PRD exige NFRs que restringen la arquitectura objetivo: tráfico pico 5x con escalado horizontal, latencia UX p95 < 200 ms, disponibilidad 99.9% para toma de pedidos y 99.5% para tracking en tiempo real, tolerancia a fallos externos (p. ej., continuar aceptando pedidos cuando Stripe esté caído mediante cola de retry) y trazabilidad end-to-end con correlation ID y distributed tracing [Brief §A.4].

Este ADR decide el estilo arquitectónico predominante para habilitar esas restricciones.

## Opciones consideradas

### Opción 1: Mantener monolito modularizado (Modular Monolith)
**Descripción:** reorganizar internamente el monolito en módulos con mejor separación, manteniendo un único deploy.

**Pros:**
- Minimiza complejidad operacional inicial.
- Permite una evolución gradual hacia patrones de arquitectura más limpios.

**Contras:**
- No cumple plenamente escalado horizontal independiente para soportar tráfico pico 5x [Brief §A.4].
- Aislamiento ante fallos externos queda limitado frente a una descomposición por capacidades.

**Impacto en NFRs:**
- Escalabilidad horizontal: ✗
- Tolerancia a fallos externos: △
- Latencia UX p95: ✓/△
- Migración incremental Strangler Fig: ✓

### Opción 2: Microservicios por capacidad de negocio (Decompose by Business Capability)
**Descripción:** descomponer la plataforma en microservicios alineados con las 7 capacidades de negocio del Cap 2 del libro: Consumer Management, Restaurant Management, Order Taking, Order Fulfillment/Kitchen, Delivery, Billing & Accounting, Notifications.

**Pros:**
- Escalado horizontal independiente por servicio, alineado con tráfico pico 5x.
- Mejor aislamiento de fallos y aplicación de resiliencia en flujos dependientes de externos.

**Contras:**
- Riesgo de degradar latencia UX si se introduce demasiada comunicación síncrona.
- Incrementa complejidad operativa y de consistencia durante la transición incremental.

**Impacto en NFRs:**
- Escalabilidad horizontal: ✓
- Tolerancia a fallos externos: ✓
- Latencia UX p95: △
- Migración incremental Strangler Fig: △

### Opción 3: Arquitectura híbrida con Strangler Fig progresivo
**Descripción:** convivencia del monolito legacy con servicios extraídos progresivamente. Se enrutan flujos y responsabilidades hacia nuevos servicios según prioridad, manteniendo Strangler Fig para evitar big-bang.

**Pros:**
- Cumple el requisito de migración incremental y evita reemplazo big-bang del monolito [Brief §A.4].
- Habilita escalado e aislamiento por capacidades migradas.
- Permite proteger el path del consumidor para latencia UX mientras se migra de forma gradual.

**Contras:**
- Complejidad transitoria por integración monolito+servicios.
- Mayor disciplina necesaria para trazabilidad end-to-end (correlation ID + distributed tracing) y consistencia entre servicios [Brief §A.4].

**Impacto en NFRs:**
- Escalabilidad horizontal: ✓
- Tolerancia a fallos externos: ✓
- Latencia UX p95: ✓/△
- Migración incremental Strangler Fig: ✓
- Trazabilidad: ✓/△

## Decisión
Se elige **la Opción 3: Arquitectura híbrida con Strangler Fig progresivo**.

Razones:
- El brief obliga explícitamente migración incremental (Strangler Fig 18–24 meses) y descarta big-bang [Brief §A.4].
- El libro (Cap 1 y Cap 2) justifica migración por síntomas del monolito y la descomposición por capacidades como base para decidir qué extraer primero.
- La opción híbrida permite equilibrar escalado, resiliencia ante fallos externos, latencia UX y trazabilidad durante la transición.

## Consecuencias

### Consecuencias positivas
- Cumple el requisito de migración incremental Strangler Fig [Brief §A.4].
- Permite evolucionar capacidades de negocio gradualmente siguiendo el enfoque de Cap 2.
- Mejora resiliencia ante dependencias externas mediante extracción focalizada de flujos.
- Facilita cumplir escalado horizontal para tráfico pico 5x, al permitir despliegue independiente de capacidades migradas.

### Consecuencias negativas
- Aumenta la complejidad transitoria (convivencia, fronteras, observabilidad).
- Riesgo de inconsistencia temporal si se gestionan mal los límites y la consistencia entre servicios [Brief §A.4].
- Requiere gobernanza para mantener trazabilidad end-to-end y evitar rupturas de correlation ID en etapas híbridas [Brief §A.4].

