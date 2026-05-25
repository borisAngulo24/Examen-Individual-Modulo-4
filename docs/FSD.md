# FSD Ligero — FTGO (Food To Go)

## 1. Introducción
Este FSD documenta casos de uso (UCs) del sistema FTGO necesarios para habilitar la migración incremental definida en el PRD, conectando las user stories semilla con flujos concretos en formato BDD (Given/When/Then). Cubre los UCs semilla (US-01, US-02 y US-03) y agrega UCs derivados y/o necesarios por los NFRs del PRD (como tracking), manteniendo el alcance “ligero” para que luego se deriven ADRs.

Los UCs están trazados a: US-01..US-03 (Brief §A.5), capacidades del PRD (CB-03..CB-07) y, para los UCs 04-05, además al brief (NFR/PCI-DSS) o al libro Richardson según corresponda.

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
| Precondiciones | El consumidor tiene acceso a un menú de un restaurante seleccionado y un método de pago válido; el restaurante está disponible. |
| Postcondiciones | Se crea un pedido único, validado y en estado inicial de procesamiento (pendiente de pago/confirmación). |
| Flujos alternativos | FA-01: El restaurante no está disponible → el pedido no se confirma. |

**Flujo principal:**
1. El consumidor visualiza el menú del restaurante seleccionado.
2. El consumidor agrega/quita ítems al carrito.
3. El consumidor confirma el pedido indicando dirección de entrega y método de pago.
4. El sistema valida disponibilidad del restaurante y stock.
5. El sistema genera confirmación con un número de pedido único.

**Given/When/Then — escenario principal:**
- Given: El consumidor tiene un carrito con al menos 1 ítem y método de pago válido, y el restaurante elegido está disponible.
- When: El consumidor confirma el pedido con dirección de entrega y método de pago.
- Then: El sistema valida disponibilidad y stock y crea el pedido con un número único, devolviendo confirmación al consumidor.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor intenta confirmar el pedido para un restaurante seleccionado.
- When: El sistema detecta que el restaurante no está disponible o hay falta de stock.
- Then: El sistema rechaza la confirmación y muestra el motivo, manteniendo el pedido sin estado confirmado.

### UC-02: Aceptar/rechazar ticket
| Campo | Valor |
|---|---|
| Actor primario | Restaurante |
| Capacidad PRD | Order Fulfillment (CB-04) |
| Origen | US-02 (Brief §A.5) |
| Precondiciones | El restaurante tiene un dashboard operativo y existe un ticket de pedido entrante para ser atendido. |
| Postcondiciones | El ticket queda aceptado o rechazado; el consumidor recibe actualización del estado del pedido. |
| Flujos alternativos | FA-01: El restaurante rechaza con motivo → se cancela el pedido. |

**Flujo principal:**
1. El sistema notifica al restaurante la existencia de un nuevo ticket de pedido.
2. El restaurante revisa el pedido y, si está dentro de su capacidad operativa, acepta con tiempo estimado de preparación.
3. Alternativamente, el restaurante rechaza con motivo.
4. El sistema actualiza el estado del pedido.
5. El consumidor recibe actualización del estado del pedido.

**Given/When/Then — escenario principal:**
- Given: El restaurante recibe un ticket de pedido entrante en su dashboard.
- When: El restaurante acepta el ticket y define un tiempo estimado de preparación.
- Then: El sistema marca el pedido como aceptado y notifica al consumidor la actualización del estado.

**Given/When/Then — escenario alternativo:**
- Given: Existe un ticket de pedido entrante para el restaurante.
- When: El restaurante rechaza el ticket e incluye un motivo.
- Then: El sistema cancela el pedido y notifica al consumidor con la actualización correspondiente.

### UC-03: Asignar pedido a courier
| Campo | Valor |
|---|---|
| Actor primario | Courier |
| Capacidad PRD | Delivery (CB-05) |
| Origen | US-03 (Brief §A.5) |
| Precondiciones | El courier marca su disponibilidad en la app; existe un pedido listo para retiro con couriers elegibles cercanos. |
| Postcondiciones | El courier acepta o rechaza dentro del timeout; si acepta, el sistema registra la asignación y comunica la ruta optimizada. |
| Flujos alternativos | FA-01: El courier no responde en timeout → el sistema ofrece el pedido a otro courier. |

**Flujo principal:**
1. El courier marca disponibilidad en la app.
2. El sistema ofrece pedidos listos para retirar cercanos.
3. El courier acepta o rechaza dentro del timeout.
4. Si acepta, el courier recibe la ruta optimizada al restaurante y al consumidor.
5. El sistema registra el estado de asignación.

**Given/When/Then — escenario principal:**
- Given: El courier está disponible y hay un pedido listo para retirar con couriers cercanos.
- When: El sistema ofrece el pedido y el courier lo acepta dentro del timeout.
- Then: El sistema asigna el pedido al courier y devuelve la ruta optimizada para retirar en el restaurante y continuar hacia el consumidor.

**Given/When/Then — escenario alternativo:**
- Given: El sistema ofrece un pedido listo para retirar al courier.
- When: El courier no acepta o rechaza dentro del timeout.
- Then: El sistema invalida la oferta y reintenta la asignación con otro courier elegible.

### UC-04: Procesar pago del pedido
| Campo | Valor |
|---|---|
| Actor primario | Sistema (Saga) |
| Capacidad PRD | Billing & Accounting (CB-06) |
| Origen | Libro Cap 3 + Brief §A.4 PCI-DSS |
| Precondiciones | Existe un pedido confirmado por el consumidor en proceso de pago; la pasarela de pago es Stripe (delegación PCI-DSS). |
| Postcondiciones | El pago queda procesado o el pedido queda en un estado que permite reintentos/degradación según tolerancia a fallos externos; el resultado se refleja en el flujo de negocio. |
| Flujos alternativos | FA-01: Stripe no está disponible → el sistema encola retry y evita bloquear la toma de pedidos. |

**Flujo principal:**
1. El sistema intenta procesar el pago asociado al pedido.
2. El sistema delega el procesamiento sensible a Stripe cumpliendo PCI-DSS.
3. El sistema registra el resultado del intento de pago.
4. Si el pago es exitoso, habilita la transición del pedido hacia el flujo de fulfillment (tickets/cocina).
5. Si hay fallas temporales, aplica tolerancia a fallos externos con cola de retry.

**Given/When/Then — escenario principal:**
- Given: Existe un pedido listo para pago y Stripe está disponible para procesar el cobro.
- When: El sistema procesa el pago para el pedido (delegando el dato sensible a Stripe).
- Then: El sistema registra el cobro y habilita la continuidad del pedido hacia los siguientes estados de fulfillment.

**Given/When/Then — escenario alternativo:**
- Given: Existe un pedido listo para pago y la pasarela Stripe no está disponible.
- When: El sistema intenta procesar el pago y detecta indisponibilidad temporal.
- Then: El sistema encola un retry y evita bloquear el flujo de toma de pedidos, reflejando la eventual resolución del pago.

### UC-05: Tracking en tiempo real
| Campo | Valor |
|---|---|
| Actor primario | Consumidor |
| Capacidad PRD | Delivery (CB-05) |
| Origen | NFR Latencia UX [Brief §A.4] |
| Precondiciones | El consumidor tiene un pedido creado y aceptado en proceso de entrega; el sistema cuenta con eventos/actualizaciones de estado de entrega. |
| Postcondiciones | El consumidor visualiza el estado del pedido y avances del tracking con latencia UX dentro del objetivo. |
| Flujos alternativos | FA-01: Degradación temporal de tracking → se reduce frecuencia/estilo de actualización sin romper el flujo principal. |

**Flujo principal:**
1. El consumidor solicita/consulta el estado del pedido en la app.
2. El sistema obtiene las actualizaciones de delivery/tracking.
3. El sistema presenta el estado actualizado al consumidor.
4. El sistema mantiene continuidad de actualizaciones para seguir el recorrido del pedido.

**Given/When/Then — escenario principal:**
- Given: El consumidor tiene un pedido en curso y existe información de tracking disponible.
- When: El consumidor consulta el estado del pedido en la app.
- Then: El sistema devuelve el estado actualizado con latencia UX dentro del objetivo (p95 < 200 ms) y mantiene la trazabilidad end-to-end para el contexto del pedido.

**Given/When/Then — escenario alternativo:**
- Given: El consumidor consulta el estado de un pedido en curso.
- When: Ocurre degradación temporal en la actualización de tracking.
- Then: El sistema muestra el último estado conocido y continúa el seguimiento con degradación temporal, sin bloquear el flujo principal de la entrega.

