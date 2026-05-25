# Examen Individual — Módulo 4
## Arquitectura de Microservicios — Caso FTGO

> **Maestrante:** Boris Angulo
> **Branch:** `release/exam-lab`
> **Deadline:** Viernes 22 de mayo de 2026, 18:59
>
> **Fuente de verdad del dominio (obligatoria):** `context/brief_ftgo.md` (Anexo A)
> **Libro de referencia (trazabilidad):** Chris Richardson, *Microservices Patterns* (Manning, 2019)


---

## Estructura del repositorio

```
examen-individual-modulo-4/
├── context/
│   └── brief_ftgo.md                        ← Fuente única del dominio (Anexo A)
├── docs/
│   ├── PRD.md                               ← Producto 1
│   ├── FSD.md                               ← Producto 2
│   ├── adr/
│   │   ├── 0001-estilo-arquitectonico.md    ← Producto 3
│   │   └── 0002-estrategia-ipc.md           ← Producto 4
│   └── diagrams/
│       ├── c4_context.mmd                   ← Producto 5
│       └── c4_container.mmd                 ← Producto 6
├── prompts_mejorados/
│   ├── prd_mejorado.md                      ← Producto 7a (D4)
│   ├── fsd_mejorado.md                      ← Producto 7b (D4)
│   ├── adr_mejorado.md                      ← Producto 7c (D4)
│   └── c4_mejorado.md                       ← Producto 7d (D4)
└── README.md                                ← Este archivo (Producto 8)
```

---

## Comandos para invocar los prompts mejorados

> Usa estos comandos en **Cursor** con el archivo de contexto abierto (`context/brief_ftgo.md`).

### Generar el PRD

```
@prompts_mejorados/prd_mejorado.md genera el PRD para FTGO usando @context/brief_ftgo.md como fuente. Guarda el output en docs/PRD.md
```

### Generar el FSD

```
@prompts_mejorados/fsd_mejorado.md genera el FSD para FTGO usando @docs/PRD.md y @context/brief_ftgo.md como fuentes. Guarda el output en docs/FSD.md
```

### Generar ADR 1 (estilo arquitectónico)

```
@prompts_mejorados/adr_mejorado.md genera el ADR sobre "estilo arquitectónico" para FTGO usando @docs/PRD.md @docs/FSD.md @context/brief_ftgo.md. Guarda en docs/adr/0001-estilo-arquitectonico.md
```

### Generar ADR 2 (estrategia IPC)

```
@prompts_mejorados/adr_mejorado.md genera el ADR sobre "mecanismo IPC predominante" para FTGO usando @docs/PRD.md @docs/FSD.md @context/brief_ftgo.md. Guarda en docs/adr/0002-estrategia-ipc.md
```

### Generar diagramas C4

```
@prompts_mejorados/c4_mejorado.md genera los diagramas C4 nivel 1 y nivel 2 para FTGO usando @docs/PRD.md @docs/adr/0001-estilo-arquitectonico.md @docs/adr/0002-estrategia-ipc.md @context/brief_ftgo.md. Guarda en docs/diagrams/c4_context.mmd y docs/diagrams/c4_container.mmd
```

---

## Métricas declaradas

### PRD (`prd_mejorado.md` — v0.2-improved vs v0.1-seed)

| Indicador | Seed (promedio 3 corridas) | Mejorado (promedio 3 corridas) | Δ |
|---|---|---|---|
| Secciones cubiertas / 5 | 67 % | 100 % | +33 pp |
| NFRs con métrica y origen | 2.3 / 5 | 5.3 / 5 | +130 % |
| Capacidades documentadas | 4.3 / 7 | 7 / 7 | +63 % |
| Stakeholders inventados | 0.67 | 0 | −100 % |

### FSD (`fsd_mejorado.md` — v0.2-improved vs v0.1-seed)

| Indicador | Seed (promedio 3 corridas) | Mejorado (promedio 3 corridas) | Δ |
|---|---|---|---|
| UCs completos (7 campos + GWT) | 53 % | 100 % | +47 pp |
| UCs generados por corrida | 4.3 | 5.3 | +23 % |
| UCs con origen inventado | 1.0 | 0 | −100 % |

### ADR (`adr_mejorado.md` — v0.2-improved vs v0.1-seed)

| Indicador | Seed (promedio 3 corridas) | Mejorado (promedio 3 corridas) | Δ |
|---|---|---|---|
| Dimensiones cubiertas por opción | 2.2 / 5 (43 %) | 5 / 5 (100 %) | +57 pp |
| Consecuencias negativas documentadas | 1.3 | 3.3 | +154 % |
| Referencias al libro | 0.3 | 3 | +900 % |

### C4 (`c4_mejorado.md` — v0.2-improved vs v0.1-seed)

| Indicador | Seed (promedio 3 corridas) | Mejorado (promedio 3 corridas) | Δ |
|---|---|---|---|
| Relaciones con tech/protocolo | 42 % | 100 % | +58 pp |
| Containers en Nivel 2 | 5 | 10 | +100 % |
| Sintaxis Mermaid válida | 33 % | 100 % | +67 pp |

---

## Trazabilidad

Cada artefacto de este repositorio se puede rastrear a:

- **Brief FTGO** (`context/brief_ftgo.md`) — fuente única del dominio
- **Richardson, Microservices Patterns** (Manning, 2019) — caps 1, 2, 3, 4 según el artefacto
- **User Stories semilla** — US-01, US-02, US-03 del Brief §A.5

Cualquier decisión sin trazabilidad a estas fuentes es un error de dominio.