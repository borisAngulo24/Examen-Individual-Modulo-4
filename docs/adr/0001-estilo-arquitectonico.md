# ADR 0001 — Estilo Arquitectónico para FTGO
**Status:** Accepted

## Contexto
FTGO hoy opera como un monolito Java empaquetado como WAR. Ese estilo ha acumulado síntomas del “infierno monolítico” descritos en el Cap 1 del libro *Microservices Patterns* de Chris Richardson: builds lentos, escalado conflictivo entre módulos, acoplamiento que dificulta aislar fallos y un bloqueo del equipo por el tamaño del código.

La dirección decidió migrar a microservicios para sostener el crecimiento. Sin embargo, el laboratorio requiere migración incremental (Strangler Fig) porque el monolito no se reemplaza “big-bang”. En este contexto, el estilo arquitectónico debe elegirse temprano para que PRD/FSD y las ADRs posteriores se mantengan coherentes con la estrategia de migración, preservando NFRs como escalabilidad, latencia UX y tolerancia a fallos externos.

## Restricciones que esta decisión debe respetar
- Tráfico pico 5x [Brief §A.4] → exige escalado horizontal independiente
- Latencia < 200 ms p95 [Brief §A.4] → favorece comunicación eficiente
- Tolerancia a fallos externos [Brief §A.4] → favorece aislamiento
- Migración incremental Strangler Fig [Brief §A.4] → descarta big-bang
- Java/Spring Boot preferido [Brief §A.4] → restringe stacks exóticos

## Opciones consideradas

### Opción 1: Mantener monolito modularizado (Modular Monolith)
**Descripción:** Mantener un único deployable (WAR) pero reorganizar internamente en módulos con límites más claros y, gradualmente, extraer componentes hacia servicios cuando estén listos.

**Pros:**
- Reduce el acoplamiento interno y facilita una migración incremental al complementar Strangler Fig (NFR migración incremental).
- Permite mantener coherencia operativa mientras se mejora gradualmente la estabilidad.

**Contras:**
- Escalado horizontal independiente por componente queda limitado frente a servicios autónomos (afecta escalabilidad).
- El aislamiento de fallos entre áreas se logra parcialmente, manteniendo riesgos de degradación global (afecta tolerancia a fallos externos).

**Impacto en NFRs:**
- NFR-01 (Latencia UX): ✓ (posible optimización interna, sin overhead de red),
- NFR-02 (Disponibilidad flujo toma de pedidos): ✓/△ (depende de cómo se aíslen módulos),
- NFR-03 (Disponibilidad tracking): △ (tracking podría seguir en el mismo deploy),
- NFR-04 (Escalabilidad horizontal): ✗ (menos independencia),
- NFR-05 (Tolerancia a fallos externos): △ (aislamiento parcial),
- NFR-08 (Migración incremental): ✓ (compatible),
- NFR-07 (Trazabilidad): ✓ (posible, aunque requiere instrumentación consistente).

### Opción 2: Microservicios por capacidad de negocio (Decompose by Business Capability, Cap 2 Richardson)
**Descripción:** Descomponer el sistema por capacidades de negocio (Cap 2) en microservicios (p. ej., Order Taking, Order Fulfillment/Kitchen, Delivery, Billing & Accounting, Notifications) y habilitar migración incremental mediante Strangler Fig.

**Pros:**
- Escalado horizontal independiente por servicio, alineado con el tráfico pico 5x (NFR escalabilidad).
- Aísla fallos y limita el impacto de indisponibilidades de dependencias externas (NFR tolerancia a fallos externos) usando patrones de comunicación/recuperación.

**Contras:**
- Mayor complejidad operativa (múltiples despliegues, coordinación, consistencia).
- Puede afectar latencia UX si se introducen demasiadas llamadas síncronas entre servicios; requiere diseño cuidadoso (NFR latencia).

**Impacto en NFRs:**
- NFR-01 (Latencia UX): △ (controlable con diseño, pero requiere disciplina),
- NFR-02 (Disponibilidad flujo toma de pedidos): ✓ (aislamiento y resiliencia por componente),
- NFR-03 (Disponibilidad tracking): ✓ (escala y se aísla el componente),
- NFR-04 (Escalabilidad horizontal): ✓ (independiente por servicio),
- NFR-05 (Tolerancia a fallos externos): ✓ (aislamiento y colas/retries por dependencias),
- NFR-08 (Migración incremental): ✓ (Strangler Fig permite extraer gradualmente),
- NFR-07 (Trazabilidad): ✓ (distributed tracing end-to-end).

### Opción 3: Arquitectura híbrida con Strangler Fig progresivo
**Descripción:** Adoptar un estilo “híbrido” donde el monolito se mantiene como fuente para capacidades no migradas, mientras se extraen capacidades críticas como servicios independientes (microservicios), conectados mediante un enfoque Strangler Fig (routing/proxy y convivencia controlada).

**Pros:**
- Cumple explícitamente la migración incremental Strangler Fig al permitir convivencia monolito + servicios sin reemplazo big-bang (NFR migración incremental).
- Permite empezar a lograr escalabilidad y aislamiento sólo en capacidades con mayor impacto (NFR escalabilidad y tolerancia a fallos externos) sin forzar una descomposición total desde el día 1.

**Contras:**
- Introduce complejidad de integración y trazabilidad entre “dos mundos” (monolito y servicios), aumentando esfuerzo de instrumentación.
- Riesgo de inconsistencias si no se diseña con cuidado la frontera de datos y la coordinación de estados (impacta consistencia/trazabilidad).

**Impacto en NFRs:**
- NFR-01 (Latencia UX): ✓/△ (puede mantenerse eficiente si se minimizan hops y se decide bien qué queda dentro del monolito),
- NFR-02 (Disponibilidad flujo toma de pedidos): ✓ (se puede proteger el flujo extrayendo partes críticas),
- NFR-03 (Disponibilidad tracking): ✓ (migrar tracking como capacidad independiente),
- NFR-04 (Escalabilidad horizontal): ✓ (servicios escalables mientras monolito no se toca),
- NFR-05 (Tolerancia a fallos externos): ✓ (reintentos/aislamiento en servicios que consumen externos),
- NFR-06 (Consistencia de datos): △ (requiere estrategia de fronteras para eventual vs fuerte dentro de aggregate),
- NFR-07 (Trazabilidad): △/✓ (requiere instrumentación end-to-end),
- NFR-08 (Migración incremental): ✓ (objetivo principal).

## Decisión
Se elige **la Opción 3: Arquitectura híbrida con Strangler Fig progresivo**.

Razón principal: el brief exige migración incremental (Strangler Fig) durante 18-24 meses y descarta big-bang [Brief §A.4]. Esto demanda una estrategia de coexistencia controlada del monolito legacy mientras se extraen capacidades. Al mismo tiempo, el brief impone NFRs de escalabilidad horizontal (tráfico pico 5x), tolerancia a fallos externos y latencia UX [Brief §A.4]. La arquitectura híbrida permite lograr escalado e aislamiento donde más impacta (p. ej., capacidades que consumen externos como pago/notificaciones/ubicación) sin obligar a que todo el sistema soporte la complejidad de microservicios desde el inicio.

Esta elección es coherente con el libro de Richardson en dos niveles: (1) el Cap 1 describe los síntomas del monolito que motivan la migración, y (2) la descomposición por capacidades (Cap 2) guía qué se extrae primero, aunque la ejecución sea híbrida y progresiva vía Strangler Fig [Brief §A.4].

## Consecuencias
### Positivas
- Permite cumplir el requisito de migración incremental (Strangler Fig 18-24 meses) evitando big-bang [Brief §A.4].
- Habilita escalado horizontal independiente de capacidades migradas (como exige el tráfico pico 5x) [Brief §A.4].
- Mejora tolerancia a fallos externos aislando dependencias y aplicando resiliencia por capacidad migrada [Brief §A.4].

### Negativas
- Introduce complejidad adicional por convivencia monolito + servicios: integración, routing y sincronización de estados a través de fronteras.
- Aumenta el esfuerzo de trazabilidad end-to-end (distributed tracing y correlation IDs) para no romper el flujo en la etapa híbrida [Brief §A.4].
- Riesgo de inconsistencia o acoplamiento temporal si las decisiones de límites y coordinación de datos no se documentan con disciplina en ADRs posteriores.

## Follow-ups
- ADR-0002: mecanismo/decisión sobre **IPC y/o estrategia de datos** para asegurar consistencia y trazabilidad (y para que la convivencia monolito/servicios no rompa NFR de consistencia y trazabilidad) [Brief §A.4].
- Validar con POC: instrumentación end-to-end con correlation ID + distributed tracing y una capacidad migrada (p. ej., Order Taking o Delivery) para medir latencia UX y efecto en disponibilidad bajo fallos de dependencias externas [Brief §A.4].

