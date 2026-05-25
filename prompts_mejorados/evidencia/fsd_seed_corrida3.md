# FSD Ligero — FTGO (Food To Go)

## 1. Introducción
Este documento describe Casos de Uso (UCs) del sistema FTGO en formato Markdown, formalizados con bloques Given/When/Then. El FSD se deriva del PRD ya generado en `docs/PRD.md` y utiliza como fuente secundaria el brief del Anexo A, especialmente las user stories semilla (US-01, US-02 y US-03).

El objetivo del FSD es cubrir los flujos funcionales principales necesarios para tomar pedidos, gestionar tickets desde el restaurante, asignar pedidos a un courier, y además contemplar UCs derivados indispensables para cumplir NFRs del PRD (p. ej., tracking y tolerancia a fallos en el flujo de pago).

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
| Precondiciones | El consumidor tiene un restaurante seleccionado, un carrito con al menos 1 ítem y un método de pago configurado; el restaurante está disponible. |
| Postcondiciones | Se crea el pedido con identificador único y el consumidor recibe confirmación del pedido. |
| Flujos alternativos | FA-01: Restaurante no disponible o stock insuficiente → el sistema no confirma el pedido. |

**Flujo principal:**
1. El consumidor visualiza el menú del restaurante seleccionado.
2. El consumidor agrega/quita ítems del carrito.
3. El consumidor confirma el pedido con dirección de entrega y método de pago.
4. El sistema valida disponibilidad del restaurante y stock.
5. El sistema crea el pedido y devuelve número único.

**Given/When/Then — escenario principal:**
- Given: El consumidor tiene un carrito con al menos 1 ítem y método de pago válido, y el restaurante seleccionado está disponible.
- When: El consumidor confirma el pedido con dirección de entrega y método de pago.
- Then: El sistema valida restaurante y stock, crea el pedido con número único y devuelve confirmación al consumidor.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor confirma el pedido para un restaurante seleccionado.
- When: El sistema determina que el restaurante no está disponible o que hay stock insuficiente.
- Then: El sistema rechaza la confirmación y el pedido no queda en estado confirmado.

### UC-02: Aceptar/rechazar ticket
| Campo | Valor |
| Actor primario | Restaurante |
| Capacidad PRD | Order Fulfillment (CB-04) |
| Origen | US-02 (Brief §A.5) |
| Precondiciones | El restaurante recibe un ticket de pedido entrante y el ticket está disponible para revisión. |
| Postcondiciones | El restaurante acepta o rechaza el ticket; el estado del pedido se actualiza y se notifica al consumidor. |
| Flujos alternativos | FA-01: Rechazo con motivo → el pedido se cancela y se notifica al consumidor. |

**Flujo principal:**
1. El sistema notifica al restaurante la llegada de un nuevo ticket.
2. El restaurante revisa el pedido.
3. El restaurante acepta con tiempo estimado o rechaza con motivo.
4. El sistema actualiza el estado del pedido.
5. El consumidor recibe actualización del estado.

**Given/When/Then — escenario principal:**
- Given: El restaurante tiene un ticket de pedido entrante disponible.
- When: El restaurante acepta el ticket y registra el tiempo estimado de preparación.
- Then: El sistema marca el pedido como aceptado y notifica al consumidor la actualización de estado.

**Given/When/Then — escenario alternativo:**
- Given: El restaurante tiene un ticket de pedido entrante disponible.
- When: El restaurante rechaza el ticket e informa un motivo.
- Then: El sistema cancela el pedido y notifica al consumidor la cancelación.

### UC-03: Asignar pedido a courier
| Campo | Valor |
| Actor primario | Courier |
| Capacidad PRD | Delivery (CB-05) |
| Origen | US-03 (Brief §A.5) |
| Precondiciones | El courier está marcado como disponible; existen pedidos listos para retiro cerca de su ubicación. |
| Postcondiciones | El courier acepta o rechaza dentro del timeout; si acepta, se asigna la entrega y se habilita ruta optimizada. |
| Flujos alternativos | FA-01: Courier no responde dentro del timeout → el pedido se ofrece a otro courier. |

**Flujo principal:**
1. El courier marca disponibilidad en la app.
2. El sistema ofrece pedidos cercanos listos para retirar.
3. El courier acepta o rechaza dentro de un timeout.
4. Si acepta, el sistema asigna la entrega.
5. El courier recibe la ruta optimizada hacia restaurante y consumidor.

**Given/When/Then — escenario principal:**
- Given: El courier está disponible y hay un pedido listo para retiro ofrecido en su zona.
- When: El courier acepta la asignación dentro del timeout.
- Then: El sistema asigna el pedido al courier y habilita la ruta optimizada hacia restaurante y consumidor.

**Given/When/Then — escenario alternativo:**
- Given: El sistema ofrece un pedido listo para retiro al courier.
- When: El courier no acepta ni rechaza dentro del timeout.
- Then: El sistema invalida la oferta y reasigna el pedido a otro courier elegible.

### UC-04: Procesar pago del pedido
| Campo | Valor |
| Actor primario | Sistema (Saga) |
| Capacidad PRD | Billing & Accounting (CB-06) |
| Origen | Libro Cap 3 + Brief §A.4 PCI-DSS |
| Precondiciones | Existe un pedido confirmado listo para pago; el flujo puede enfrentar fallas temporales de la pasarela externa. |
| Postcondiciones | El pago se procesa o se programa recuperación mediante retry, manteniendo la continuidad del negocio según tolerancia a fallos. |
| Flujos alternativos | FA-01: Stripe no está disponible → encolar retry/recuperación del pago. |

**Flujo principal:**
1. El sistema inicia el paso de pago del pedido.
2. El sistema delega el procesamiento del cobro a Stripe.
3. El sistema registra el resultado del cobro.
4. Si el cobro es exitoso, la saga permite continuar con la siguiente fase del pedido.
5. Si hay fallas temporales, la saga programa recuperación (retry) sin bloquear indefinidamente el flujo.

**Given/When/Then — escenario principal:**
- Given: Un pedido confirmado está apto para pago y el sistema puede delegar el cobro.
- When: El sistema ejecuta el paso de pago (delegado) en la saga.
- Then: El sistema registra el resultado del pago y habilita la continuidad del flujo del pedido.

**Given/When/Then — escenario alternativo:**
- Given: Un pedido confirmado está apto para pago pero la pasarela externa de pago no responde.
- When: El sistema detecta indisponibilidad temporal durante el cobro.
- Then: El sistema encola un retry de recuperación y evita bloquear el flujo principal de toma de pedidos.

### UC-05: Tracking en tiempo real
| Campo | Valor |
| Actor primario | Consumidor |
| Capacidad PRD | Delivery (CB-05) |
| Origen | NFR Latencia UX [Brief §A.4] |
| Precondiciones | El consumidor tiene un pedido en curso y el sistema cuenta con actualizaciones de estado del delivery disponibles para consulta. |
| Postcondiciones | El consumidor visualiza el estado del pedido; el servicio mantiene el objetivo de latencia UX. |
| Flujos alternativos | FA-01: Degradación temporal del tracking → se muestra el último estado conocido. |

**Flujo principal:**
1. El consumidor consulta el estado del pedido en la app.
2. El sistema obtiene/ensambla la información de tracking.
3. El sistema responde con el estado actualizado.
4. El consumidor ve el avance del pedido.

**Given/When/Then — escenario principal:**
- Given: El consumidor tiene un pedido en curso y el sistema dispone de información de tracking.
- When: El consumidor consulta el estado del pedido.
- Then: El sistema devuelve el estado actualizado manteniendo latencia UX p95 dentro del objetivo.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor consulta el estado de un pedido en curso.
- When: Ocurre una degradación temporal del mecanismo de actualización de tracking.
- Then: El sistema responde con el último estado conocido y continúa el seguimiento cuando se reanuda la disponibilidad de actualizaciones.

