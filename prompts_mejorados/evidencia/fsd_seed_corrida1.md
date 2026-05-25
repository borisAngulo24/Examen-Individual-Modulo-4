# FSD Ligero — FTGO (Food To Go)

## 1. Introducción
Este FSD define Casos de Uso (UCs) del sistema FTGO basados en el PRD ya generado a partir del brief del Anexo A. El objetivo es cubrir el flujo principal desde la toma de pedidos (UC-01), la interacción del restaurante con tickets (UC-02), la asignación y aceptación de couriers (UC-03), y flujos derivados necesarios para cumplir requisitos de negocio y no funcionales del PRD, incluyendo pago y tracking.

Los UCs están formalizados con Given/When/Then para que puedan traducirse posteriormente a decisiones arquitectónicas (ADRs) y diagramas C4, manteniendo coherencia con el enfoque de migración incremental de Strangler Fig.

## 2. Tabla de UCs
| ID | Título | Actor primario | Capacidad PRD | Origen |
|---|---|---|---|---|
| UC-01 | Tomar pedido | Consumidor | Order Taking (CB-03) | US-01 (Brief §A.5) |
| UC-02 | Aceptar/rechazar ticket | Restaurante | Order Fulfillment (CB-04) | US-02 (Brief §A.5) |
| UC-03 | Asignar pedido a courier | Courier | Delivery (CB-05) | US-03 (Brief §A.5) |
| UC-04 | Procesar pago del pedido | Sistema (Saga) | Billing & Accounting (CB-06) | Libro Cap 3 + Brief §A.4 PCI-DSS |
| UC-05 | Tracking en tiempo real | Consumidor | Delivery (CB-05) | NFR Latencia UX [Brief §A.4] |

## 3. Detalle de UCs

### UC-01: Tomar pedido
| Campo | Valor |
| Actor primario | Consumidor |
| Capacidad PRD | Order Taking (CB-03) |
| Origen | US-01 (Brief §A.5) |
| Precondiciones | El consumidor seleccionó un restaurante y tiene al menos un ítem en el carrito; existe método de pago disponible. |
| Postcondiciones | Se crea un pedido único y se devuelve confirmación al consumidor; el pedido queda listo para avanzar en el flujo. |
| Flujos alternativos | FA-01: Restaurante no disponible o stock insuficiente → el sistema no confirma el pedido. |

**Flujo principal:**
1. El consumidor ve el menú del restaurante seleccionado.
2. El consumidor agrega/quita ítems del carrito.
3. El consumidor confirma el pedido indicando dirección de entrega y método de pago.
4. El sistema valida disponibilidad del restaurante y stock.
5. El sistema crea el pedido y devuelve un número de pedido único.

**Given/When/Then — escenario principal:**
- Given: El consumidor tiene un carrito con al menos 1 ítem y el restaurante seleccionado está disponible.
- When: El consumidor confirma el pedido con dirección de entrega y método de pago.
- Then: El sistema valida disponibilidad/stock, crea el pedido con número único y muestra la confirmación al consumidor.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor confirma el pedido para un restaurante seleccionado.
- When: El sistema detecta que el restaurante no está disponible o no hay stock suficiente.
- Then: El sistema rechaza la confirmación y no crea el pedido en estado confirmado.

### UC-02: Aceptar/rechazar ticket
| Campo | Valor |
| Actor primario | Restaurante |
| Capacidad PRD | Order Fulfillment (CB-04) |
| Origen | US-02 (Brief §A.5) |
| Precondiciones | Existe un ticket de pedido entrante asignado al restaurante y el restaurante tiene capacidad de operación para revisarlo. |
| Postcondiciones | El ticket queda aceptado o rechazado; el estado del pedido se actualiza y se notifica al consumidor. |
| Flujos alternativos | FA-01: Rechazo con motivo → el pedido se cancela y el consumidor recibe notificación. |

**Flujo principal:**
1. El restaurante recibe notificación de nuevos tickets.
2. El restaurante revisa el pedido.
3. El restaurante acepta indicando tiempo estimado de preparación o rechaza con motivo.
4. El sistema actualiza el estado del pedido.
5. El consumidor recibe la actualización del estado.

**Given/When/Then — escenario principal:**
- Given: El restaurante tiene un ticket de pedido entrante disponible en su dashboard.
- When: El restaurante acepta el ticket y define tiempo estimado de preparación.
- Then: El sistema marca el pedido como aceptado y notifica al consumidor la actualización.

**Given/When/Then — escenario alternativo:**
- Given: El restaurante recibe un ticket de pedido entrante.
- When: El restaurante rechaza el ticket con un motivo.
- Then: El sistema cancela el pedido y notifica al consumidor el cambio de estado.

### UC-03: Asignar pedido a courier
| Campo | Valor |
| Actor primario | Courier |
| Capacidad PRD | Delivery (CB-05) |
| Origen | US-03 (Brief §A.5) |
| Precondiciones | El courier marca su disponibilidad; existe un pedido listo para retiro con couriers elegibles cercanos. |
| Postcondiciones | El courier acepta o rechaza dentro de timeout; si acepta, el sistema registra la asignación y la ruta optimizada. |
| Flujos alternativos | FA-01: Timeout sin respuesta → el pedido se ofrece a otro courier. |

**Flujo principal:**
1. El courier marca disponibilidad en la app.
2. El sistema ofrece pedidos listos para retiro cercanos.
3. El courier acepta o rechaza dentro de un timeout.
4. El sistema registra aceptación y comunica ruta optimizada.
5. El courier inicia el proceso de entrega.

**Given/When/Then — escenario principal:**
- Given: Un pedido está listo para retiro y el courier está disponible.
- When: El courier acepta la asignación dentro del timeout.
- Then: El sistema asigna el pedido al courier y le entrega la ruta optimizada.

**Given/When/Then — escenario alternativo:**
- Given: Un pedido está listo para retiro y el sistema lo ofrece a un courier disponible.
- When: El courier no acepta ni rechaza dentro del timeout.
- Then: El sistema invalida la oferta y la reasigna a otro courier elegible.

### UC-04: Procesar pago del pedido
| Campo | Valor |
| Actor primario | Sistema (Saga) |
| Capacidad PRD | Billing & Accounting (CB-06) |
| Origen | Libro Cap 3 + Brief §A.4 PCI-DSS |
| Precondiciones | Existe un pedido confirmado en proceso de pago; la integración de pago delega datos sensibles a Stripe (PCI-DSS). |
| Postcondiciones | Se registra el resultado del pago; si hay fallas temporales se aplica tolerancia (retry) sin bloquear indefinidamente el flujo. |
| Flujos alternativos | FA-01: Stripe no disponible → el sistema encola retry y continúa la estrategia definida por la saga. |

**Flujo principal:**
1. El sistema inicia el procesamiento de pago para el pedido.
2. La pasarela de pago procesa el cobro delegado.
3. El sistema registra éxito o falla del pago.
4. Si el pago es exitoso, la saga permite avanzar el pedido; si falla temporalmente, se programa recuperación.

**Given/When/Then — escenario principal:**
- Given: Existe un pedido en estado apto para pago y la pasarela de pago está disponible.
- When: El sistema ejecuta el paso de pago en la saga.
- Then: El sistema registra un estado consistente del pago para el pedido y habilita el avance del flujo.

**Given/When/Then — escenario alternativo:**
- Given: Existe un pedido en estado apto para pago y Stripe no está disponible.
- When: El sistema intenta procesar el pago y detecta indisponibilidad temporal.
- Then: El sistema encola un retry para pagos y evita bloquear el flujo principal más allá de lo permitido.

### UC-05: Tracking en tiempo real
| Campo | Valor |
| Actor primario | Consumidor |
| Capacidad PRD | Delivery (CB-05) |
| Origen | NFR Latencia UX [Brief §A.4] |
| Precondiciones | El consumidor tiene un pedido en curso; existen actualizaciones disponibles del estado de delivery para ese pedido. |
| Postcondiciones | El consumidor visualiza actualizaciones del estado del pedido con latencia UX dentro del objetivo. |
| Flujos alternativos | FA-01: Degradación temporal de tracking → se muestra último estado conocido y se continúa con el seguimiento. |

**Flujo principal:**
1. El consumidor consulta el estado del pedido.
2. El sistema obtiene/compone el estado de delivery/tracking.
3. El sistema responde con el estado actualizado.
4. El consumidor observa progreso en tiempo real.

**Given/When/Then — escenario principal:**
- Given: El consumidor tiene un pedido en curso y el sistema dispone de información de tracking.
- When: El consumidor consulta el estado del pedido en la app.
- Then: El sistema devuelve el estado actualizado con latencia UX p95 dentro del objetivo.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor consulta el estado de un pedido en curso.
- When: Se presenta una degradación temporal del tracking.
- Then: El sistema responde con el último estado conocido y mantiene el seguimiento conforme a la estrategia definida.

