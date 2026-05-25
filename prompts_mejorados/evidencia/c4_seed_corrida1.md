# C4 (seed v0.1) — FTGO (Food To Go)

## 1) c4_context.mmd (nivel 1)
```mermaid
C4Context
  title FTGO — Diagrama de contexto (nivel 1)

  Person(consumer, "Consumidor", "Ordena comida desde app/web")
  Person(restaurant, "Restaurante", "Gestiona tickets y prepara pedidos")
  Person(courier, "Courier", "Acepta/entrega pedidos y actualiza tracking")
  Person(backoffice, "Empleado FTGO (back office)", "Soporte, operaciones y resolución de incidentes")

  System(ftgo, "FTGO Platform", "Plataforma de delivery: toma de pedidos, fulfillment, delivery, billing y notificaciones")

  System_Ext(stripe, "Stripe", "Pasarela de pago")
  System_Ext(google_maps, "Google Maps", "Geocoding y rutas")
  System_Ext(sendgrid_twilio, "SendGrid/Twilio", "Notificaciones email/SMS")
  System_Ext(legacy_monolith, "Monolito Legacy", "Sistema previo durante migración Strangler Fig")

  Rel(consumer, ftgo, "Ordena comida", "iOS/Android o Web — JSON/HTTPS REST")
  Rel(ftgo, consumer, "Entrega confirmación y estado del pedido", "JSON/HTTPS REST + eventos")

  Rel(restaurant, ftgo, "Acepta/rechaza tickets", "Dashboard — JSON/HTTPS REST")
  Rel(ftgo, restaurant, "Notifica tickets y actualiza estado", "Eventos/consultas — JSON/HTTPS REST")

  Rel(courier, ftgo, "Acepta/rechaza asignaciones y actualiza tracking", "App courier — JSON/HTTPS REST")
  Rel(ftgo, courier, "Envía asignaciones y ruta", "Eventos — async")

  Rel(backoffice, ftgo, "Opera y monitorea", "UI back office — JSON/HTTPS REST")

  Rel(ftgo, stripe, "Procesa cobros delegando PCI-DSS", "JSON/HTTPS REST")
  Rel(ftgo, google_maps, "Obtiene coordenadas y rutas", "HTTPS API")
  Rel(ftgo, sendgrid_twilio, "Envía notificaciones", "Email API / SMS API")

  Rel(legacy_monolith, ftgo, "Convive por migración incremental", "routing/proxy — JSON/HTTPS REST")
```

## 2) c4_container.mmd (nivel 2)
```mermaid
C4Container
  title FTGO — Diagrama de contenedores (nivel 2)

  Person(consumer, "Consumidor", "Ordena comida desde iOS/Android")
  Person(restaurant, "Restaurante", "Opera la cocina mediante dashboard")
  Person(courier, "Courier", "Acepta/entrega y actualiza tracking")
  Person(backoffice, "Empleado FTGO (back office)", "Soporte y operaciones")

  System_Ext(stripe, "Stripe", "Pasarela de pago")
  System_Ext(google_maps, "Google Maps", "Geocoding y rutas")
  System_Ext(sendgrid_twilio, "SendGrid/Twilio", "Notificaciones")

  System_Boundary(ftgo, "FTGO Platform") {
    Container(mobile_app, "Mobile App", "React Native", "App del consumidor")
    Container(api_gw, "API Gateway", "Spring Cloud Gateway", "Entrada/salida al ecosistema")

    Container(consumer_svc, "Consumer Service", "Java/Spring Boot", "Gestión de consumidor")
    Container(order_svc, "Order Service", "Java/Spring Boot", "Toma de pedidos y estado de orden")
    Container(kitchen_svc, "Kitchen Service", "Java/Spring Boot", "Tickets y preparación en cocina")
    Container(delivery_svc, "Delivery Service", "Java/Spring Boot", "Asignación a courier y tracking")
    Container(billing_svc, "Billing Service", "Java/Spring Boot", "Pagos y contabilidad")
    Container(notification_svc, "Notification Service", "Java/Spring Boot", "Notificaciones por eventos")

    ContainerDb(consumer_db, "Consumer DB", "PostgreSQL", "Datos de consumidor")
    ContainerDb(order_db, "Order DB", "PostgreSQL", "Datos de pedidos")
    ContainerDb(kitchen_db, "Kitchen DB", "PostgreSQL", "Datos de tickets y preparación")
    ContainerDb(delivery_db, "Delivery DB", "PostgreSQL", "Tracking y asignaciones")
    ContainerDb(billing_db, "Billing DB", "PostgreSQL", "Pagos y contabilidad")
    ContainerDb(notification_db, "Notification DB", "PostgreSQL", "Estado/colas de notificaciones")

    Container(kafka, "Event Broker", "Apache Kafka", "Bus de eventos de dominio")
  }

  Rel(consumer, mobile_app, "Ordena comida", "iOS/Android — JSON/HTTPS REST")
  Rel(mobile_app, api_gw, "Crea/consulta pedidos", "JSON/HTTPS REST")

  Rel(api_gw, consumer_svc, "Consulta/actualiza datos", "JSON/HTTPS REST")
  Rel(consumer_svc, consumer_db, "Lee/escribe", "JDBC")

  Rel(api_gw, order_svc, "Crea/consulta pedidos", "JSON/HTTPS REST")
  Rel(order_svc, order_db, "Lee/escribe", "JDBC")

  Rel(order_svc, kafka, "Publica OrderCreated/OrderStateChanged", "Kafka protocol")

  Rel(kitchen_svc, kitchen_db, "Lee/escribe tickets", "JDBC")
  Rel(kitchen_svc, kafka, "Consume TicketCreated/TicketUpdated", "Kafka protocol")
  Rel(kitchen_svc, kafka, "Publica TicketAccepted/TicketRejected", "Kafka protocol")

  Rel(delivery_svc, delivery_db, "Lee/escribe tracking", "JDBC")
  Rel(delivery_svc, kafka, "Consume DeliveryAssigned/TrackingUpdated", "Kafka protocol")
  Rel(delivery_svc, kafka, "Publica DeliveryAssigned/TrackingUpdated", "Kafka protocol")

  Rel(billing_svc, billing_db, "Lee/escribe pagos", "JDBC")
  Rel(billing_svc, kafka, "Consume eventos de pago (Saga)", "Kafka protocol")
  Rel(billing_svc, kafka, "Publica PaymentSucceeded/Failed", "Kafka protocol")

  Rel(notification_svc, notification_db, "Lee/escribe notificaciones", "JDBC")
  Rel(notification_svc, kafka, "Consume eventos para notificar", "Kafka protocol")

  Rel(billing_svc, stripe, "Cobra/consulta estado de pago", "JSON/HTTPS REST")
  Rel(order_svc, google_maps, "Obtiene rutas", "HTTPS API")
  Rel(notification_svc, sendgrid_twilio, "Envía email/SMS", "Email API / SMS API")
```

