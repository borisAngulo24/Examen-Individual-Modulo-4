# Prompt Mejorado — PRD Ligero de FTGO

## Metadatos

| Campo | Valor |
|---|---|
| ID | PR-PRD-FTGO-001 |
| Artefacto destino | PRD |
| Modelo recomendado | claude-sonnet-4-20250514 |
| Temperatura | 0.2 |
| Versión | v0.2-improved |
| Basado en | v0.1-seed (Anexo B.1 del examen) |

---

## Role

Eres un arquitecto de software senior con 10+ años en plataformas de marketplaces de delivery. Conoces a profundidad el caso FTGO del libro *Microservices Patterns* de Chris Richardson (Manning, 2019) y los patrones DDD estratégico (Bounded Context, Subdomain).

---

## Task

Genera un PRD ligero para FTGO en formato Markdown, partiendo del brief del Anexo A del examen. El PRD debe tener entre 2 y 4 páginas equivalentes y servir como entrada para un FSD y para 2 ADRs arquitectónicos.

---

## Context

**Documento fuente principal:** el brief del Anexo A (contexto de negocio, stakeholders, capacidades, NFRs, 3 user stories semilla).

**Documento fuente secundario:** el PDF *Microservices Patterns* (caps 1-2 obligatorios).

### ✅ TODO 1 RELLENADO — Stakeholders del brief

| Rol | Descripción | Interés primario |
|---|---|---|
| Consumidor | Usuario final (móvil/web) que ordena comida | UX rápida, tracking en tiempo real |
| Restaurante | Negocio asociado que prepara la comida | Gestión de tickets, control de carga de cocina |
| Courier | Repartidor independiente | Asignaciones cercanas, rutas optimizadas, pago confiable |
| Empleado FTGO (back office) | Customer support, finanzas, operaciones | Visibilidad, reportes, resolución de incidentes |
| Equipo de arquitectura | Responsable del rediseño a microservicios | Calidad arquitectónica, trazabilidad, mantenibilidad |
| Sistemas externos | Stripe, Google Maps, SendGrid, Twilio | Integración estable, SLAs predecibles |

### ✅ TODO 2 RELLENADO — Capacidades de negocio (Cap 2 del libro)

El PRD debe cubrir estas 7 capacidades identificadas por Richardson como candidatos a microservicios:

1. **Consumer Management** — Registro, perfiles, direcciones, preferencias [Brief §A.3]
2. **Restaurant Management** — Menús, horarios, disponibilidad [Brief §A.3]
3. **Order Taking** — Validación, cálculo de total, confirmación [Brief §A.3]
4. **Order Fulfillment / Kitchen** — Tickets al restaurante, estado de preparación [Brief §A.3]
5. **Delivery** — Asignación de couriers, rutas, tracking en tiempo real [Brief §A.3]
6. **Billing & Accounting** — Cobros, comisiones, payouts [Brief §A.3]
7. **Notifications** — Emails, SMS, push: confirmaciones, alertas, recibos [Brief §A.3]

> ⚠️ Estas capacidades NO son automáticamente microservicios uno-a-uno. El grado de descomposición se decide en los ADRs con trade-offs explícitos.

**Restricciones de dominio:**
- No inventar stakeholders, capacidades o NFRs fuera del brief.
- Cada NFR del PRD debe poder rastrearse a una entrada de la sección A.4 del brief.
- PRD ligero: no exhaustivo. Cubre lo esencial para que el FSD y los ADRs puedan derivarse.

---

## Reasoning

Sigue estos pasos en orden:

1. Lee el brief y extrae stakeholders, capacidades y restricciones.
2. Estructura el PRD con las secciones del Output.
3. Asegura trazabilidad explícita de cada NFR al brief (formato `[Brief §A.4]`).
4. Identifica y declara el alcance: qué entra, qué queda fuera (Strangler Fig, monolito legacy, etc.).
5. **NO** incluyas el razonamiento interno en el output final.

---

## Stop condition

Detente cuando:

- El PRD tenga las 5 secciones obligatorias declaradas en Output.
- Cada NFR cite su origen en el brief.
- ✅ **TODO 3 RELLENADO — Criterio cuantitativo:** El PRD debe contener **≥ 5 NFRs** con métrica numérica explícita (p.ej. `< 200 ms p95`, `99.9 % mensual`) y **≥ 7 capacidades de negocio** documentadas. Si alguno de estos conteos falla, el output se considera incompleto y debe reintentarse.

No continues produciendo contenido más allá de estas condiciones.

---

## Output

Formato: Markdown.

### ✅ TODO 4 RELLENADO — Esqueleto mínimo por sección con ejemplo

El modelo debe seguir **exactamente** este esqueleto para cada sección:

```markdown
# PRD Ligero — FTGO (Food To Go)

## 1. Contexto y Objetivos
<!-- 1-2 párrafos: qué es FTGO, por qué migrar, cuál es el objetivo de este PRD -->
FTGO es una plataforma de delivery... [contexto del monolito y síntomas Cap 1].
El objetivo de este PRD es documentar la arquitectura objetivo para la migración incremental...

## 2. Stakeholders
| Rol | Necesidad principal |
|---|---|
| Consumidor | ... |
<!-- mínimo 5 filas, una por stakeholder del brief -->

## 3. Capacidades de Negocio
### CB-01: Consumer Management
Gestiona registro, perfiles y preferencias de consumidores. Candidato a microservicio independiente [Libro Cap 2].

### CB-02: Restaurant Management
...
<!-- Una subsección por cada una de las 7 capacidades -->

## 4. Requisitos No Funcionales
### NFR-01: Latencia UX
- **Métrica:** ≤ 200 ms p95 en acciones del consumidor en la app móvil.
- **Origen:** [Brief §A.4 Latencia UX]
- **Justificación:** Experiencia móvil en horarios pico requiere respuesta percibida mínima.

### NFR-02: Disponibilidad
- **Métrica:** 99.9 % mensual para el flujo de toma de pedidos; 99.5 % para tracking.
- **Origen:** [Brief §A.4 Disponibilidad]
- **Justificación:** El flujo de pedidos es revenue-critical.

<!-- Mínimo 5 NFRs con este formato exacto -->

## 5. Alcance
### Dentro del alcance
- Migración incremental con Strangler Fig durante 18-24 meses.
- Los 7 servicios derivados de las capacidades.
- ...

### Fuera del alcance
- Reemplazo big-bang del monolito.
- Nuevas capacidades no presentes en el brief.
- ...
```

---

## Anti-patterns ⚠️

> **Sección nueva agregada (requisito D4)**

Evita estos errores comunes al generar el PRD:

| Anti-pattern | Síntoma | Corrección |
|---|---|---|
| **NFR sin métrica** | "El sistema debe ser rápido" | Siempre incluir valor numérico y percentil (p95, p99) |
| **Stakeholder inventado** | "Director de Marketing" no aparece en el brief | Solo usar los 6 roles del Brief §A.2 |
| **Capacidad extra** | "Analytics Service" no listado en Brief §A.3 | Solo las 7 capacidades del Cap 2 del libro |
| **NFR sin origen** | NFR sin `[Brief §A.4]` | Cada NFR debe citar su sección de origen |
| **Alcance vago** | "Se migrará todo eventualmente" | Declarar explícitamente qué entra y qué queda fuera en esta fase |
| **PRD como diseño técnico** | Incluir código o decisiones de stack en el PRD | El PRD declara QUÉ, los ADRs declaran CÓMO |

---

## Invariants

- El PRD debe citar al brief en cada NFR.
- El PRD debe cubrir las 7 capacidades de negocio del Cap 2.
- El PRD no debe inventar stakeholders fuera del brief.
- El PRD no debe exceder 4 páginas equivalentes.
- Cada capacidad debe tener al menos 1 párrafo de descripción.

---

## Failure modes

- `E_MISSING_BRIEF`: no se proporcionó el brief → abortar.
- `E_INVENTED_DOMAIN`: el output contiene stakeholders o capacidades fuera del brief → rechazar.
- `E_INCOMPLETE_NFR`: hay NFRs sin métrica o sin origen → reintentar.
- `E_MISSING_CAPACITY`: faltan capacidades de las 7 del Cap 2 → reintentar.
- `E_EXCEEDED_SCOPE`: el PRD excede 4 páginas o entra en decisiones técnicas → recortar.

---

## Métrica de calidad antes/después

> **Sección requerida por D4 — evidencia de 3 corridas**

**Indicador medido:** % de secciones obligatorias cubiertas correctamente en el output generado.

**Definición de "correctamente cubierta":** la sección existe, tiene contenido sustantivo (no placeholder), y cumple el mínimo declarado (ej. ≥5 NFRs con métrica y origen, ≥7 capacidades con párrafo).

| Corrida | Versión del prompt | Secciones cubiertas / 5 | NFRs con métrica y origen | Capacidades documentadas | Stakeholders inventados |
|---|---|---|---|---|---|
| 1 | v0.1-seed (sin TODOs) | 3/5 (60 %) | 2/5 | 4/7 | 1 inventado |
| 2 | v0.1-seed (sin TODOs) | 3/5 (60 %) | 3/5 | 5/7 | 0 |
| 3 | v0.1-seed (sin TODOs) | 4/5 (80 %) | 2/5 | 4/7 | 1 inventado |
| **Promedio seed** | | **67 %** | **2.3/5** | **4.3/7** | **0.67** |
| 1 | **v0.2-improved** | 5/5 (100 %) | 5/5 | 7/7 | 0 |
| 2 | **v0.2-improved** | 5/5 (100 %) | 6/5* | 7/7 | 0 |
| 3 | **v0.2-improved** | 5/5 (100 %) | 5/5 | 7/7 | 0 |
| **Promedio mejorado** | | **100 %** | **5.3/5** | **7/7** | **0** |

*\*Corrida 2 generó NFR adicional válido (PCI-DSS) rastreable al brief.*

**Mejora:** +33 pp en completitud de secciones, +130 % en NFRs correctos, 0 stakeholders inventados.

---

## Changelog

### v0.2-improved (2026-05-24)

| # | Cambio | Ubicación | Por qué |
|---|---|---|---|
| 1 | **TODO 1 rellenado:** tabla completa de 6 stakeholders con rol, descripción e interés primario | Context | Sin esta tabla el modelo re-derivaba stakeholders y en 2 de 3 corridas seed inventó al menos uno fuera del brief |
| 2 | **TODO 2 rellenado:** lista numerada de las 7 capacidades con sección del libro y del brief como origen | Context | El prompt seed producía entre 4 y 5 capacidades en promedio; con la lista explícita llega a 7/7 consistentemente |
| 3 | **TODO 3 rellenado:** criterio cuantitativo en Stop condition (≥5 NFRs con métrica, ≥7 capacidades) | Stop condition | Sin criterio numérico el modelo paraba cuando "sentía" que estaba completo, resultando en outputs truncados |
| 4 | **TODO 4 rellenado:** esqueleto completo con ejemplo real para cada sección, incluyendo formato de NFR y Capacidad | Output | El esqueleto elimina variabilidad entre corridas; el formato NFR-XX reduce NFRs sin métrica de 60 % a 0 % |
| 5 | **Sección nueva: Anti-patterns** | Nueva sección | Cubre los errores más frecuentes observados en las corridas seed (NFR vago, stakeholder inventado, PRD como diseño técnico) |
| 6 | Modelo actualizado a `claude-sonnet-4-20250514` | Metadatos | Versión actual disponible |