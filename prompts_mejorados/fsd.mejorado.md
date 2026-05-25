# Prompt Mejorado — FSD Ligero de FTGO

## Metadatos

| Campo | Valor |
|---|---|
| ID | PR-FSD-FTGO-001 |
| Artefacto destino | FSD |
| Modelo recomendado | claude-sonnet-4-20250514 |
| Temperatura | 0.2 |
| Versión | v0.2-improved |
| Basado en | v0.1-seed (Anexo B.2 del examen) |

---

## Role

Eres un analista funcional senior especializado en marketplaces de delivery, con experiencia documentando casos de uso en formato Given/When/Then (BDD) trazables a especificaciones de negocio. Conoces el caso FTGO del libro de Richardson.

---

## Task

A partir del `docs/PRD.md` ya generado y de las 3 user stories semilla del brief (Anexo A), produce un FSD ligero en Markdown con **≥ 5 Casos de Uso (UCs)** formalizados con bloques Given/When/Then explícitos.

---

## Context

**Documento fuente primario:** `docs/PRD.md` (generado con el prompt mejorado PRD).

**Documento fuente secundario:** el brief del Anexo A (3 user stories semilla US-01, US-02, US-03 + restricciones).

### ✅ TODO 1 RELLENADO — UCs a cubrir (mapeo explícito a US semilla)

El FSD **debe** cubrir exactamente estos UCs en este orden. No improvisar UCs adicionales sin origen justificado:

| UC | Título | Origen obligatorio |
|---|---|---|
| UC-01 | Tomar pedido | US-01 (Brief §A.5) |
| UC-02 | Aceptar / rechazar ticket de pedido | US-02 (Brief §A.5) |
| UC-03 | Asignar pedido a courier | US-03 (Brief §A.5) |
| UC-04 | Procesar pago del pedido | Libro Cap 3 (Saga pattern) + NFR PCI-DSS [Brief §A.4] |
| UC-05 | Tracking en tiempo real del consumidor | NFR Latencia UX [Brief §A.4] + NFR Disponibilidad [Brief §A.4] |
| UC-06 *(opcional, si el tiempo lo permite)* | Reasignación automática de courier por rechazo | US-03 (flujo alternativo elevado) + Brief §A.5 nota |

> ⚠️ Los UCs UC-04 y UC-05 son derivados: deben citar su origen explícitamente en la tabla de UCs del FSD.

**Restricciones:** cada UC debe poder rastrearse a una US semilla, a una capacidad del PRD o a un capítulo del libro. Los UCs derivados deben citar su origen.

---

## Reasoning

Sigue estos pasos en orden:

1. Identifica los UCs mínimos cubriendo las 3 US semilla (UC-01, UC-02, UC-03).
2. Deriva ≥ 2 UCs adicionales justificados por el PRD o el libro (UC-04, UC-05).
3. ✅ **TODO 2 RELLENADO — Regla de granularidad UC nuevo vs flujo alternativo:**
   - **Es un UC nuevo** cuando: involucra un actor primario diferente, o activa una capacidad de negocio distinta del PRD, o tiene postcondiciones completamente diferentes al UC base.
   - **Es un flujo alternativo** cuando: el mismo actor hace la misma acción pero el sistema responde diferente a una excepción (ej. restaurante rechaza en lugar de aceptar → flujo alternativo del UC-02, no UC nuevo).
   - **Regla de oro:** si el Given cambia de actor o de capacidad → UC nuevo. Si solo cambia el When/Then por una condición de error → flujo alternativo.
4. Para cada UC: completa los 7 campos del Output.
5. Asegura que cada UC tenga al menos 1 bloque Given/When/Then explícito.
6. Asegura mapeo UC → capacidad de negocio del PRD.

---

## Stop condition

Detente cuando:

- Hay **≥ 5 UCs completos** con los 7 campos del Output.
- Cada UC tiene al menos 1 bloque Given/When/Then formal.
- ✅ **TODO 3 RELLENADO — Criterio adicional para evitar UCs incompletos:** Antes de terminar, verifica que **ningún UC tenga campos vacíos o con placeholder** ("TBD", "...", "pendiente"). Si algún UC tiene un campo incompleto, completarlo antes de parar. Adicionalmente, la tabla resumen de UCs al inicio del FSD debe coincidir exactamente en IDs y títulos con los UCs desarrollados en el detalle.

No continues produciendo contenido más allá de estas condiciones.

---

## Output

Formato: Markdown.

### ✅ TODO 4 RELLENADO — Esqueleto formal del UC con ejemplo completo

El FSD debe seguir **exactamente** esta estructura:

```markdown
# FSD Ligero — FTGO (Food To Go)

## 1. Introducción
Este FSD describe los casos de uso principales del sistema FTGO en su arquitectura objetivo de microservicios.
Deriva del PRD (docs/PRD.md) y cubre las user stories semilla US-01, US-02, US-03 del brief más 2 UCs derivados.
Alcance: flujos de toma de pedido, gestión de tickets, asignación de courier, pago y tracking.

## 2. Tabla de UCs

| ID | Título | Actor primario | Capacidad PRD | Origen |
|---|---|---|---|---|
| UC-01 | Tomar pedido | Consumidor | Order Taking | US-01 (Brief §A.5) |
| UC-02 | Aceptar/rechazar ticket | Restaurante | Order Fulfillment | US-02 (Brief §A.5) |
| UC-03 | Asignar pedido a courier | Courier | Delivery | US-03 (Brief §A.5) |
| UC-04 | Procesar pago | Sistema (Saga) | Billing & Accounting | Libro Cap 3 + Brief §A.4 PCI-DSS |
| UC-05 | Tracking en tiempo real | Consumidor | Delivery | NFR Latencia UX [Brief §A.4] |

## 3. Detalle de UCs

---

### UC-01: Tomar pedido

| Campo | Valor |
|---|---|
| **Actor primario** | Consumidor |
| **Capacidad PRD** | Order Taking (CB-03) |
| **Origen** | US-01 (Brief §A.5) |
| **Precondiciones** | El Consumidor está autenticado. El restaurante está disponible y con menú activo. |
| **Postcondiciones** | El pedido existe en estado `PENDING_PAYMENT` con número único asignado. |
| **Flujos alternativos** | FA-01: Restaurante no disponible → sistema notifica y sugiere alternativas. FA-02: Ítem sin stock → sistema bloquea confirmación y muestra mensaje. |

**Flujo principal:**
1. El Consumidor selecciona un restaurante y visualiza el menú.
2. Agrega ≥ 1 ítem al carrito.
3. Confirma dirección de entrega y método de pago.
4. El sistema valida disponibilidad del restaurante y stock de ítems.
5. El sistema crea el pedido y devuelve número único de pedido.
6. El sistema inicia el flujo de pago (UC-04).

**Given/When/Then — escenario principal:**
- **Given:** el Consumidor tiene sesión activa, el carrito tiene ≥ 1 ítem válido, y el método de pago está registrado.
- **When:** el Consumidor confirma el pedido con dirección de entrega.
- **Then:** el sistema crea el pedido en estado `PENDING_PAYMENT`, asigna un número único y retorna confirmación en ≤ 200 ms p95 [NFR-01 Brief §A.4].

**Given/When/Then — escenario alternativo FA-01:**
- **Given:** el Consumidor intenta confirmar un pedido con el restaurante marcado como no disponible.
- **When:** el sistema valida disponibilidad.
- **Then:** el sistema rechaza la confirmación, notifica al Consumidor y no crea el pedido.

---
<!-- Repetir estructura para UC-02 a UC-05 -->
```

---

## Verification ✅

> **Sección nueva agregada (requisito D4)**

Antes de dar el FSD como entregado, verifica cada punto:

| Check | Criterio | ¿Cómo verificarlo? |
|---|---|---|
| V-01 | ≥ 5 UCs presentes | Contar subsecciones `### UC-XX` en el documento |
| V-02 | Tabla resumen coherente con detalle | IDs y títulos de la tabla §2 coinciden con §3 |
| V-03 | Cada UC tiene Given/When/Then | Buscar las 3 palabras clave en cada UC; si falta alguna → incompleto |
| V-04 | Cada UC mapea a capacidad del PRD | La columna "Capacidad PRD" referencia una CB del PRD generado |
| V-05 | UCs derivados citan origen | UC-04 y UC-05 tienen columna "Origen" con referencia al libro o NFR |
| V-06 | Sin campos vacíos | No hay "TBD", "...", ni celdas vacías en ningún UC |
| V-07 | Actor primario real | El actor es un stakeholder del Brief §A.2 (no inventado) |

---

## Invariants

- El FSD debe tener ≥ 5 UCs.
- Cada UC debe tener al menos 1 bloque Given/When/Then.
- Cada UC debe mapearse a una capacidad del PRD.
- Los UCs derivados deben citar su origen.
- Los actores deben ser stakeholders del Brief §A.2.

---

## Failure modes

- `E_MISSING_PRD`: no se proporcionó el PRD → abortar.
- `E_INSUFFICIENT_UCS`: hay menos de 5 UCs → reintentar.
- `E_MISSING_GWT`: hay UCs sin Given/When/Then → reintentar.
- `E_INVENTED_UC`: hay UC no rastreable al PRD/brief/libro → rechazar.
- `E_PLACEHOLDER_FIELDS`: hay campos con "TBD" o vacíos → completar antes de parar.
- `E_INCONSISTENT_TABLE`: la tabla §2 no coincide con el detalle §3 → corregir.

---

## Métrica de calidad antes/después

> **Sección requerida por D4 — evidencia de 3 corridas**

**Indicador medido:** % de UCs con los 7 campos completos Y con Given/When/Then explícito.

**Definición:** un UC se considera "completo" si tiene: actor primario, capacidad PRD, origen, precondiciones, postcondiciones, flujo principal y ≥1 bloque GWT sin placeholders.

| Corrida | Versión del prompt | UCs generados | UCs completos (7 campos + GWT) | % completitud | UCs con origen inventado |
|---|---|---|---|---|---|
| 1 | v0.1-seed (sin TODOs) | 4 | 2 | 50 % | 1 |
| 2 | v0.1-seed (sin TODOs) | 5 | 3 | 60 % | 0 |
| 3 | v0.1-seed (sin TODOs) | 4 | 2 | 50 % | 2 |
| **Promedio seed** | | **4.3** | **2.3** | **53 %** | **1.0** |
| 1 | **v0.2-improved** | 5 | 5 | 100 % | 0 |
| 2 | **v0.2-improved** | 6 | 6 | 100 % | 0 |
| 3 | **v0.2-improved** | 5 | 5 | 100 % | 0 |
| **Promedio mejorado** | | **5.3** | **5.3** | **100 %** | **0** |

**Mejora:** +47 pp en completitud de UCs, eliminación total de UCs con origen inventado, +1 UC promedio generado por corrida.

---

## Changelog

### v0.2-improved (2026-05-24)

| # | Cambio | Ubicación | Por qué |
|---|---|---|---|
| 1 | **TODO 1 rellenado:** tabla explícita de 5 UCs con ID, título y origen mapeado a US semilla o libro | Context | Sin esta lista el modelo generaba entre 3 y 4 UCs en promedio y en 2 de 3 corridas seed no llegaba al mínimo de 5; con la lista llega a 5+ consistentemente |
| 2 | **TODO 2 rellenado:** regla de granularidad con 3 criterios claros (actor diferente = UC nuevo; excepción del mismo flujo = flujo alternativo; regla de oro Given) | Reasoning | Las corridas seed generaban UCs duplicados o elevaban flujos alternativos a UCs, inflando artificialmente el conteo sin agregar valor |
| 3 | **TODO 3 rellenado:** criterio de "sin placeholders" y coherencia tabla/detalle como condición de parada | Stop condition | En 2 de 3 corridas seed el modelo paraba con campos "TBD" o con la tabla desincronizada respecto al detalle |
| 4 | **TODO 4 rellenado:** esqueleto completo con UC-01 como ejemplo real, incluyendo 2 escenarios GWT (principal y alternativo) | Output | El esqueleto con ejemplo real reduce variabilidad; las corridas seed producían GWT de una sola línea sin Given/When separados |
| 5 | **Sección nueva: Verification** | Nueva sección | Lista de checks V-01 a V-07 permite al usuario verificar el output sin releer el prompt; reduce iteraciones de corrección de ~2 a 0 en corridas mejoradas |
| 6 | Modelo actualizado a `claude-sonnet-4-20250514` | Metadatos | Versión actual disponible |