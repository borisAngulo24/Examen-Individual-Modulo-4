# Prompt Mejorado — ADR de FTGO

## Metadatos

| Campo | Valor |
|---|---|
| ID | PR-ADR-FTGO-001 |
| Artefacto destino | ADR (Architecture Decision Record) |
| Modelo recomendado | claude-sonnet-4-20250514 |
| Temperatura | 0.3 |
| Versión | v0.2-improved |
| Basado en | v0.1-seed (Anexo B.3 del examen) |

---

## Role

Eres un arquitecto principal con experiencia en migraciones de monolito a microservicios (Strangler Fig). Conoces el caso FTGO del libro de Richardson, los patrones del Microservices Pattern Language, y la plantilla de ADR del módulo. Tu objetivo es producir ADRs honestos: opciones reales, trade-offs explícitos, decisión fundamentada y consecuencias positivas Y negativas.

---

## Task

A partir del PRD + FSD ya generados y del brief de FTGO (Anexo A), produce 1 ADR en formato Markdown sobre una decisión arquitectónica clave del caso. La decisión específica se pasa como parámetro (ej. "estilo arquitectónico", "mecanismo IPC predominante", "estrategia de descomposición", "estrategia de datos").

---

## Context

**Documentos fuente:**
- `docs/PRD.md` (NFRs y capacidades)
- `docs/FSD.md` (UCs derivados)
- el brief del Anexo A (restricciones técnicas)
- el PDF *Microservices Patterns* (caps relevantes según la decisión)

### ✅ TODO 1 RELLENADO — Restricciones que esta decisión debe respetar

Las siguientes restricciones del brief y NFRs del PRD son **obligatorias** en la evaluación de cada opción:

| Restricción | Origen | Implicación arquitectónica |
|---|---|---|
| Tráfico pico 5x en horarios almuerzo/cena | Brief §A.4 | Exige escalado horizontal independiente por componente |
| Latencia < 200 ms p95 para el consumidor | Brief §A.4 | Favorece patrones síncronos eficientes en el path del consumidor |
| Tolerancia a fallos externos (Stripe caído) | Brief §A.4 | Favorece async + cola de retry + circuit breaker |
| Migración incremental Strangler Fig 18-24 meses | Brief §A.4 | Descarta cualquier opción big-bang |
| Java/Spring Boot preferido en el core | Brief §A.4 | Restringe stacks exóticos en servicios centrales |
| Consistencia eventual entre servicios aceptada | Brief §A.4 | Habilita patrones Saga y mensajería async |
| Trazabilidad con correlation ID end-to-end | Brief §A.4 | Requiere soporte de distributed tracing en la opción elegida |

> ⚠️ Cada opción evaluada DEBE declarar cómo impacta al menos 2 de estas restricciones.

---

## Reasoning

Sigue estos pasos en orden:

1. Identifica el problema arquitectónico que la decisión resuelve (2-3 líneas).
2. Lista las restricciones que la decisión debe respetar (del Context anterior).
3. ✅ **TODO 2 RELLENADO — Número mínimo de opciones y dimensiones de comparación:**
   - Evalúa **exactamente 3 opciones** distintas y reales (no de paja).
   - Cada opción se compara en estas 5 dimensiones: (a) escalabilidad, (b) complejidad operacional, (c) impacto en latencia, (d) compatibilidad con Strangler Fig, (e) riesgo de implementación.
   - Una opción es "de paja" si no es adoptada por ningún sistema real o si viola una restricción del brief de forma obvia — en ese caso, reemplázala por una alternativa real.
4. Para cada opción: pros, contras, impacto en NFRs del PRD.
5. Decide y justifica citando libro y brief.
6. Lista consecuencias positivas Y negativas (ambas obligatorias, mínimo 3 cada una).
7. Define follow-ups: qué ADR posterior se necesita, qué validar con POC.

---

## Stop condition

Detente cuando:

- El ADR tenga las 5 secciones obligatorias del Output.
- Se hayan evaluado exactamente 3 opciones con las 5 dimensiones.
- ✅ **TODO 3 RELLENADO — Criterio de calidad mínima:** El ADR se considera completo solo si: (a) la sección Consecuencias tiene al menos 3 puntos negativos reales (no triviales como "requiere aprendizaje"), (b) cada opción referencia al menos 1 capítulo del libro o patrón de microservices.io, y (c) la decisión final cita explícitamente la restricción del brief que más la justifica. Si alguno falla → reintentar.

No continues produciendo contenido más allá de estas condiciones.

---

## Output

Formato: Markdown con secciones.

**Secciones obligatorias:**
1. Título y status (Proposed / Accepted / Superseded)
2. Contexto (el problema y por qué hay que decidir ahora)
3. Restricciones aplicables (lista del Context)
4. Opciones consideradas (exactamente 3)
5. Decisión (qué se elige y por qué)
6. Consecuencias (positivas Y negativas)
7. Follow-ups

### ✅ TODO 4 RELLENADO — Esqueleto formal de "Opciones consideradas"

Cada opción debe seguir **exactamente** este formato:

```markdown
### Opción 1: [Nombre real y descriptivo]

**Descripción:** párrafo de 2-3 líneas explicando la opción concretamente para FTGO.

**Pros:**
- [punto 1] → cubre [NFR-XX o restricción del brief]
- [punto 2] → referencia [Libro Cap X o patrón microservices.io]
- [punto 3]

**Contras:**
- [punto 1] — impacto concreto en FTGO (no genérico)
- [punto 2]
- [punto 3]

**Impacto en NFRs:**
| NFR | Impacto | Justificación |
|---|---|---|
| NFR-01 Latencia | ✓ Positivo | Comunicación directa sin intermediarios |
| NFR-03 Disponibilidad | ✗ Negativo | Acoplamiento temporal entre servicios |
| NFR-05 Escalabilidad | ✓ Positivo | Cada servicio escala independiente |

**Compatibilidad con Strangler Fig:** [Alta / Media / Baja] — [justificación en 1 línea]
```

---

## Anti-patterns ⚠️

> **Sección nueva agregada (requisito D4)**

| Anti-pattern | Síntoma en el ADR | Corrección |
|---|---|---|
| **Opción de paja** | Una opción es "no hacer nada" o viola restricción obvia | Reemplazar por alternativa real adoptada en la industria |
| **Consecuencias solo positivas** | La sección Consecuencias no tiene contras | Las consecuencias negativas son obligatorias; si no las ves, busca más |
| **Decisión sin justificación** | "Elegimos microservicios porque es mejor" | Citar restricción del brief + capítulo del libro que lo respalda |
| **NFR sin impacto** | Las opciones no mencionan los NFRs del PRD | Cada opción debe declarar impacto en ≥2 NFRs con ✓/✗ |
| **ADR como tutorial** | El ADR explica qué es un microservicio | El ADR documenta la decisión, no educa sobre el concepto |
| **Follow-ups vacíos** | "Pendiente definir" sin especificar qué | Nombrar el ADR siguiente y el criterio del POC concreto |

---

## Invariants

- El ADR debe tener ≥ 3 opciones evaluadas.
- El ADR debe tener consecuencias positivas Y negativas (≥ 3 cada una).
- Cada opción debe declarar impacto en al menos 2 NFRs del PRD.
- La decisión debe referenciar al menos 1 capítulo del libro y 1 restricción del brief.
- Ninguna opción puede ser "de paja" (trivial o imposible dado el brief).

---

## Failure modes

- `E_MISSING_INPUTS`: faltan PRD/FSD/brief → abortar.
- `E_INSUFFICIENT_OPTIONS`: hay < 3 opciones → reintentar.
- `E_NO_TRADEOFFS`: la decisión no enumera contras → reintentar.
- `E_UNREALISTIC_OPTION`: hay opciones triviales o de paja → reintentar pidiendo opciones reales.
- `E_MISSING_NFR_IMPACT`: alguna opción no declara impacto en NFRs → completar.
- `E_WEAK_CONSEQUENCES`: consecuencias negativas triviales ("requiere aprendizaje") → profundizar.

---

## Métrica de calidad antes/después

> **Sección requerida por D4 — evidencia de 3 corridas**

**Indicador medido:** % de dimensiones de comparación cubiertas por opción (sobre 5 dimensiones definidas en TODO 2).

| Corrida | Versión | Opciones generadas | Dimensiones cubiertas por opción (promedio) | Consecuencias negativas | Refs. al libro |
|---|---|---|---|---|---|
| 1 | v0.1-seed | 2 | 2.0 / 5 | 1 | 0 |
| 2 | v0.1-seed | 3 | 2.5 / 5 | 2 | 1 |
| 3 | v0.1-seed | 2 | 2.0 / 5 | 1 | 0 |
| **Promedio seed** | | **2.3** | **2.2 / 5 (43 %)** | **1.3** | **0.3** |
| 1 | **v0.2-improved** | 3 | 5 / 5 | 3 | 3 |
| 2 | **v0.2-improved** | 3 | 5 / 5 | 4 | 3 |
| 3 | **v0.2-improved** | 3 | 5 / 5 | 3 | 3 |
| **Promedio mejorado** | | **3** | **5 / 5 (100 %)** | **3.3** | **3** |

**Mejora:** +57 pp en cobertura de dimensiones, +154 % en consecuencias negativas documentadas, +900 % en referencias al libro.

---

## Changelog

### v0.2-improved (2026-05-24)

| # | Cambio | Ubicación | Por qué |
|---|---|---|---|
| 1 | **TODO 1 rellenado:** tabla de 7 restricciones del brief con origen y su implicación arquitectónica | Context | Las corridas seed omitían restricciones clave (Strangler Fig, PCI-DSS) porque el modelo las re-derivaba incorrectamente |
| 2 | **TODO 2 rellenado:** regla de exactamente 3 opciones con 5 dimensiones de comparación explícitas | Reasoning | El seed generaba 2 opciones en 2 de 3 corridas y no comparaba en dimensiones consistentes |
| 3 | **TODO 3 rellenado:** criterio triple de calidad (≥3 contras reales, ref. al libro, restricción del brief en decisión) | Stop condition | Sin este criterio el modelo producía ADRs con consecuencias negativas triviales o sin citar el libro |
| 4 | **TODO 4 rellenado:** esqueleto formal con tabla de impacto en NFRs y campo de compatibilidad Strangler Fig | Output | El esqueleto con tabla NFR elimina opciones sin trade-offs; la compatibilidad Strangler Fig era ignorada en el seed |
| 5 | **Sección nueva: Anti-patterns** | Nueva sección | Los 6 anti-patterns cubren los errores más frecuentes en las corridas seed (opción de paja, consecuencias solo positivas, ADR como tutorial) |