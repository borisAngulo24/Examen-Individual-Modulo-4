# FSD Ligero — FTGO (Food To Go)

## 1. Introducción
Este FSD define casos de uso del sistema FTGO necesarios para materializar las user stories semilla del brief (US-01, US-02 y US-03) en una especificación funcional ligera. El objetivo es que los flujos queden formalizados en formato Given/When/Then para servir de base a decisiones arquitectónicas posteriores, manteniendo coherencia con el PRD ya generado.

Además de cubrir explícitamente las US semilla, el FSD incluye UCs derivados indispensables para completar los recorridos end-to-end del pedido y cumplir NFRs del PRD (por ejemplo, tracking en tiempo real y tolerancia a fallos en pago como condicionantes del dominio). 

## 2. Tabla de UCs
| ID | Título | Actor primario | Capacidad PRD | Origen |
Filas obligatorias:
- UC-01 | Tomar pedido | Consumidor | Order Taking (CB-03) | US-01 (Brief §A.5)
- UC-02 | Aceptar/rechazar ticket | Restaurante | Order Fulfillment (CB-04) | US-02 (Brief §A.5)
- UC-03 | Asignar pedido a courier | Courier | Delivery (CB-05) | US-03 (Brief §A.5)
- UC-04 | Procesar pago del pedido | Sistema (Saga) | Billing & Accounting (CB-06) | Libro Cap 3 + Brief §A.4 PCI-DSS
- UC-05 | Tracking en tiempo real | Consumidor | Delivery (CB-05) | NFR Latencia UX [Brief §A.4]

## 3. Detalle de UCs

### UC-01: Tomar pedido
| Campo | Valor |
|---|---|
| Actor primario | Consumidor |
| Capacidad PRD | Order Taking (CB-03) |
| Origen | US-01 (Brief §A.5) |
| Precondiciones | El consumidor tiene seleccionado un restaurante y puede ver el menú; existe método de pago configurado. |
| Postcondiciones | El sistema confirma el pedido con un número único y deja el pedido listo para el flujo de cumplimiento. |
| Flujos alternativos | FA-01: Restaurante no disponible o stock insuficiente → el pedido no se confirma. |

**Flujo principal:**
1. El consumidor selecciona un restaurante.
2. El consumidor agrega/quita ítems en el carrito.
3. El consumidor confirma el pedido con dirección de entrega y método de pago.
4. El sistema valida disponibilidad del restaurante y stock.
5. El sistema genera un número de pedido único y retorna confirmación.

**Given/When/Then — escenario principal:**
- Given: El consumidor tiene un carrito con al menos 1 ítem y un método de pago disponible; el restaurante seleccionado está disponible.
- When: El consumidor confirma el pedido con dirección de entrega y método de pago.
- Then: El sistema valida disponibilidad y stock, crea el pedido y devuelve un número único de pedido.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor intenta confirmar un pedido para un restaurante seleccionado.
- When: El sistema detecta que el restaurante no está disponible o no hay stock suficiente.
- Then: El sistema rechaza la confirmación y el pedido no queda confirmado.

### UC-02: Aceptar/rechazar ticket
| Campo | Valor |
|---|---|
| Actor primario | Restaurante |
| Capacidad PRD | Order Fulfillment (CB-04) |
| Origen | US-02 (Brief §A.5) |
| Precondiciones | Existe un ticket de pedido entrante disponible para el restaurante en su dashboard. |
| Postcondiciones | El restaurante acepta o rechaza; el consumidor recibe una actualización del estado. |
| Flujos alternativos | FA-01: El restaurante rechaza el ticket con motivo → el pedido se cancela y se notifica al consumidor. |

**Flujo principal:**
1. El sistema notifica al restaurante un nuevo ticket.
2. El restaurante revisa el pedido.
3. El restaurante acepta el ticket con un tiempo estimado de preparación.
4. El sistema actualiza el estado del pedido.
5. El consumidor recibe la actualización del estado.

**Given/When/Then — escenario principal:**
- Given: El restaurante tiene un ticket de pedido entrante disponible.
- When: El restaurante acepta el ticket e indica el tiempo estimado de preparación.
- Then: El sistema marca el pedido como aceptado y notifica al consumidor con la actualización.

**Given/When/Then — escenario alternativo:**
- Given: El restaurante recibe un ticket de pedido entrante.
- When: El restaurante rechaza el ticket e incluye un motivo.
- Then: El sistema cancela el pedido y notifica al consumidor el cambio de estado.

### UC-03: Asignar pedido a courier
| Campo | Valor |
|---|---|
| Actor primario | Courier |
| Capacidad PRD | Delivery (CB-05) |
| Origen | US-03 (Brief §A.5) |
| Precondiciones | El courier está marcado como disponible; hay pedidos listos para retiro cerca de su ubicación. |
| Postcondiciones | El courier acepta o rechaza dentro del timeout; si acepta, recibe ruta optimizada y el pedido queda asignado. |
| Flujos alternativos | FA-01: El courier no responde en timeout → el pedido se ofrece a otro courier. |

**Flujo principal:**
1. El courier marca disponibilidad en la app.
2. El sistema ofrece pedidos listos para retirar cercanos.
3. El courier acepta o rechaza dentro del timeout.
4. Si acepta, el sistema asigna el pedido.
5. El courier recibe ruta optimizada al restaurante y luego al consumidor.

**Given/When/Then — escenario principal:**
- Given: El courier está disponible y existe un pedido listo para retiro ofrecido en su zona.
- When: El courier acepta la asignación dentro del timeout.
- Then: El sistema asigna el pedido al courier y entrega la ruta optimizada.

**Given/When/Then — escenario alternativo:**
- Given: El sistema ofrece un pedido listo para retirar al courier.
- When: El courier no responde o excede el timeout.
- Then: El sistema invalida la oferta y reasigna a otro courier elegible.

### UC-04: Procesar pago del pedido
| Campo | Valor |
|---|---|
| Actor primario | Sistema (Saga) |
| Capacidad PRD | Billing & Accounting (CB-06) |
| Origen | Libro Cap 3 + Brief §A.4 PCI-DSS |
| Precondiciones | Existe un pedido confirmado apto para cobro; Stripe está disponible o puede fallar temporalmente. |
| Postcondiciones | El sistema registra el resultado del cobro; si Stripe falla temporalmente, el sistema aplica retry sin bloquear el flujo principal de toma de pedidos. |
| Flujos alternativos | FA-01: Stripe no está disponible → el sistema encola retry para el pago. |

**Flujo principal:**
1. El sistema inicia el procesamiento del pago para el pedido.
2. El sistema delega el cobro a Stripe (datos sensibles bajo PCI-DSS delegado).
3. El sistema registra éxito o falla del pago.
4. Si el pago es exitoso, el pedido continúa hacia fulfillment.
5. Si hay fallas temporales, el sistema agenda recuperación con retry.

**Given/When/Then — escenario principal:**
- Given: Existe un pedido confirmado y apto para pago, y el sistema puede delegar el cobro a Stripe.
- When: El sistema ejecuta el paso de pago en la saga.
- Then: El sistema registra el resultado del cobro y habilita la continuidad del pedido según el flujo.

**Given/When/Then — escenario alternativo:**
- Given: Existe un pedido confirmado para pago, pero Stripe está temporalmente caído.
- When: El sistema intenta procesar el pago y detecta indisponibilidad temporal.
- Then: El sistema encola un retry para el pago y evita bloquear indefinidamente el flujo.

### UC-05: Tracking en tiempo real
| Campo | Valor |
|---|---|
| Actor primario | Consumidor |
| Capacidad PRD | Delivery (CB-05) |
| Origen | NFR Latencia UX [Brief §A.4] |
| Precondiciones | El consumidor tiene un pedido en proceso de entrega con información de estado disponible para consulta. |
| Postcondiciones | El consumidor visualiza el estado actualizado; el tiempo de respuesta se mantiene dentro del objetivo de latencia UX. |
| Flujos alternativos | FA-01: Degradación temporal del tracking → se presenta el último estado conocido. |

**Flujo principal:**
1. El consumidor consulta el estado del pedido en la app.
2. El sistema recupera las actualizaciones disponibles de delivery/tracking.
3. El sistema devuelve el estado actualizado.
4. El consumidor visualiza progreso en tiempo real.

**Given/When/Then — escenario principal:**
- Given: El consumidor consulta un pedido en curso y el sistema cuenta con información de tracking.
- When: El consumidor solicita la actualización del estado del pedido.
- Then: El sistema responde con el estado actualizado manteniendo la latencia UX p95 dentro del objetivo definido.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor consulta un pedido en curso.
- When: Ocurre una degradación temporal en la actualización de tracking.
- Then: El sistema responde con el último estado conocido y continúa el seguimiento cuando la actualización esté disponible.

