# ADR — Estilo arquitectónico para FTGO
**Status:** Proposed

## Contexto
FTGO parte de un monolito Java empaquetado como WAR que evidencia síntomas del “infierno monolítico” descritos en el Cap 1 del libro *Microservices Patterns* de Chris Richardson: builds lentos, escalado conflictivo entre módulos, falta de aislamiento de fallos y bloqueo del equipo por el tamaño del código. 

El brief establece que la migración debe seguir una estrategia incremental obligatoria usando Strangler Fig (18–24 meses), evitando el reemplazo big-bang del monolito [Brief §A.4]. Además, los NFRs del PRD restringen fuertemente la arquitectura objetivo: tráfico pico 5x requiere escalabilidad horizontal, la latencia UX del consumidor debe mantenerse bajo 200 ms p95, y el sistema debe tolerar fallos externos (por ejemplo, seguir aceptando pedidos aunque Stripe esté caído mediante cola de retry) [Brief §A.4]. El estilo arquitectónico debe habilitar trazabilidad end-to-end con correlation ID y distributed tracing.

## Opciones consideradas

### Opción 1: Mantener monolito modularizado (Modular Monolith)
**Descripción:** mantener un único deployable WAR con una estructura interna modular, mejorando límites dentro del mismo proceso.

**Pros:**
- Reduce acoplamiento interno, facilitando evolución gradual.
- Menor complejidad operacional respecto a múltiples servicios.

**Contras:**
- Escalado horizontal “independiente por capacidad” queda limitado por el deploy único.
- El aislamiento de fallos y resiliencia por dependencia externa puede ser insuficiente.

**Impacto en NFRs:**
- Latencia UX (<200 ms p95): ✓/△
- Disponibilidad (flujo pedidos): △
- Escalabilidad horizontal (Scale Cube, 5x): ✗
- Tolerancia a fallos externos: △
- Trazabilidad end-to-end: △
- Migración incremental (Strangler Fig): ✓

### Opción 2: Microservicios por capacidad de negocio (Decompose by Business Capability)
**Descripción:** descomponer el sistema por capacidades del Cap 2 del libro (Consumer Management, Restaurant Management, Order Taking, Order Fulfillment/Kitchen, Delivery, Billing & Accounting, Notifications) en múltiples microservicios.

**Pros:**
- Escalado horizontal independiente por servicio/capacidad, alineado con el tráfico pico 5x.
- Mejora el aislamiento de fallos y la resiliencia frente a fallos externos.

**Contras:**
- Mayor complejidad operativa desde el inicio (coordinación, observabilidad, consistencia).
- Riesgo de degradar latencia UX si el path del consumidor depende de demasiadas interacciones entre servicios.

**Impacto en NFRs:**
- Latencia UX (<200 ms p95): △
- Disponibilidad (flujo pedidos): ✓
- Escalabilidad horizontal (Scale Cube, 5x): ✓
- Tolerancia a fallos externos: ✓
- Trazabilidad end-to-end: ✓
- Migración incremental (Strangler Fig): △ (depende de la estrategia de convivencia)

### Opción 3: Arquitectura híbrida con Strangler Fig progresivo
**Descripción:** arquitectura híbrida donde el monolito legacy convive con servicios extraídos progresivamente. Se enrutan solicitudes y/o responsabilidades gradualmente hasta reemplazar capacidades sin big-bang.

**Pros:**
- Respeta explícitamente migración incremental Strangler Fig (18–24 meses) evitando reemplazo big-bang.
- Permite mejorar escalabilidad y tolerancia a fallos enfocando la extracción en capacidades críticas, manteniendo control del path de latencia UX.

**Contras:**
- Complejidad de integración temporal monolito+servicios (fronteras, consistencia, observabilidad).
- Puede requerir mayor disciplina para mantener trazabilidad end-to-end y consistencia dentro de aggregates.

**Impacto en NFRs:**
- Latencia UX (<200 ms p95): ✓/△
- Disponibilidad (flujo pedidos): ✓
- Escalabilidad horizontal (Scale Cube, 5x): ✓
- Tolerancia a fallos externos: ✓
- Trazabilidad end-to-end: ✓/△
- Migración incremental (Strangler Fig): ✓

## Decisión
Se elige **la Opción 3: Arquitectura híbrida con Strangler Fig progresivo**.

Motivo: el brief impone migración incremental (Strangler Fig) y descarta big-bang del monolito [Brief §A.4]. Además, los NFRs exigen que el sistema pueda crecer (tráfico pico 5x) y mantener resiliencia ante fallos externos, manteniendo latencia UX estricta para acciones del consumidor [Brief §A.4]. La estrategia híbrida permite extraer y aislar progresivamente capacidades de negocio (Cap 2 del libro como guía) sin obligar a “microserviciar” todo simultáneamente.

Referencia conceptual del libro:
- Cap 1: síntomas del monolito que justifican la migración.
- Cap 2: descomposición por capacidades como base para decidir qué extraer primero.

## Consecuencias

### Consecuencias positivas
- Alinea la migración con el requisito de Strangler Fig (18–24 meses) sin reemplazo big-bang [Brief §A.4].
- Habilita escalado horizontal por capacidades migradas para soportar tráfico pico 5x [Brief §A.4].
- Permite aislar fallos externos (p. ej., tolerar Stripe caído) manteniendo el flujo de toma de pedidos con retry [Brief §A.4].
- Refuerza la trazabilidad end-to-end mediante estándares de correlation ID y distributed tracing [Brief §A.4].

### Consecuencias negativas
- Aumenta la complejidad transitoria de convivencia monolito+servicios (routing, fronteras, observabilidad).
- Incrementa el riesgo de inconsistencia temporal si no se define rigurosamente la estrategia de datos y consistencia por aggregate [Brief §A.4].
- Puede afectar latencia UX si el path del consumidor incorpora demasiadas dependencias síncronas durante la fase híbrida [Brief §A.4].


