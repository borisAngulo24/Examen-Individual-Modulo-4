# C4 (seed v0.1) — FTGO (Food To Go)

## 1) c4_context.mmd (nivel 1)
```mermaid
C4Context
  title FTGO — Diagrama de contexto (nivel 1)

  Person(consumer, "Consumidor", "Ordena comida y sigue el estado del pedido")
  Person(restaurant, "Restaurante", "Gestiona tickets y prepara comida")
  Person(courier, "Courier", "Acepta entregas y realiza seguimiento")
  Person(backoffice, "Empleado FTGO (back office)", "Soporte, operaciones y resolución de incidentes")

  System(ftgo, "FTGO Platform", "Plataforma de marketplace de delivery (toma de pedidos, fulfillment, delivery, billing y notificaciones)")

  System_Ext(stripe, "Stripe", "Pasarela de pago")
  System_Ext(google_maps, "Google Maps", "Mapas: geocoding y rutas")
  System_Ext(sendgrid_twilio, "SendGrid/Twilio", "Notificaciones (email/SMS)")

  Rel(consumer, ftgo, "Ordena comida", "iOS/Android o Web — JSON/HTTPS REST")
  Rel(ftgo, consumer, "Entrega confirmación y estado", "JSON/HTTPS REST y/o eventos")

  Rel(restaurant, ftgo, "Acepta/rechaza tickets", "Dashboard — JSON/HTTPS REST")
  Rel(ftgo, restaurant, "Notifica tickets y actualiza estado", "Eventos y/o consultas — JSON/HTTPS REST")

  Rel(courier, ftgo, "Acepta/rechaza asignaciones", "App courier — JSON/HTTPS REST")
  Rel(ftgo, courier, "Envía asignaciones y ruta", "Eventos async — Kafka protocol")

  Rel(backoffice, ftgo, "Opera y monitorea", "UI back office — JSON/HTTPS REST")

  Rel(ftgo, stripe, "Procesa cobros delegando PCI-DSS", "JSON/HTTPS REST")
  Rel(ftgo, google_maps, "Obtiene rutas/coord. para optimización", "HTTPS API")
  Rel(ftgo, sendgrid_twilio, "Envía notificaciones", "Email API / SMS API")
```

## 2) c4_container.mmd (nivel 2)
```mermaid
C4Container
  title FTGO — Diagrama de contenedores (nivel 2)

  Person(consumer, "Consumidor", "Ordena comida desde iOS/Android")
  Person(restaurant, "Restaurante", "Gestiona tickets y preparación")
  Person(courier, "Courier", "Gestiona asignaciones y tracking")
  Person(backoffice, "Empleado FTGO (back office)", "Soporte y operaciones")

  System_Ext(stripe, "Stripe", "Pasarela de pago")
  System_Ext(google_maps, "Google Maps", "Mapas: rutas y geocoding")
  System_Ext(sendgrid_twilio, "SendGrid/Twilio", "Notificaciones")

  System_Boundary(ftgo, "FTGO Platform") {
    Container(mobile_app, "Mobile App", "React Native", "Interfaz del consumidor")
    Container(api_gw, "API Gateway", "Spring Cloud Gateway", "Acceso al ecosistema")

    Container(consumer_svc, "Consumer Service", "Java/Spring Boot", "Gestión de consumidor")
    Container(order_svc, "Order Service", "Java/Spring Boot", "Toma de pedidos")
    Container(kitchen_svc, "Kitchen Service", "Java/Spring Boot", "Fulfillment en cocina")
    Container(delivery_svc, "Delivery Service", "Java/Spring Boot", "Asignación y tracking")
    Container(billing_svc, "Billing Service", "Java/Spring Boot", "Facturación y cobros")
    Container(notification_svc, "Notification Service", "Java/Spring Boot", "Notificaciones")

    ContainerDb(consumer_db, "Consumer DB", "PostgreSQL", "Direcciones y preferencias")
    ContainerDb(order_db, "Order DB", "PostgreSQL", "Pedidos y estado")
    ContainerDb(kitchen_db, "Kitchen DB", "PostgreSQL", "Tickets y preparación")
    ContainerDb(delivery_db, "Delivery DB", "PostgreSQL", "Asignaciones y tracking")
    ContainerDb(billing_db, "Billing DB", "PostgreSQL", "Cobros y contabilidad")
    ContainerDb(notification_db, "Notification DB", "PostgreSQL", "Estado/colas de notificaciones")

    Container(kafka, "Event Broker", "Apache Kafka", "Eventos de dominio")
  }

  Rel(consumer, mobile_app, "Ordena comida", "iOS/Android — JSON/HTTPS REST")
  Rel(mobile_app, api_gw, "Crea/consulta pedidos", "JSON/HTTPS REST")

  Rel(api_gw, consumer_svc, "Gestiona consumidor", "JSON/HTTPS REST")
  Rel(consumer_svc, consumer_db, "Lee/escribe", "JDBC")

  Rel(api_gw, order_svc, "Crea pedidos", "JSON/HTTPS REST")
  Rel(order_svc, order_db, "Lee/escribe", "JDBC")
  Rel(order_svc, kafka, "Publica OrderCreated/OrderUpdated", "Kafka protocol")

  Rel(api_gw, kitchen_svc, "Gestiona tickets", "JSON/HTTPS REST")
  Rel(kitchen_svc, kitchen_db, "Lee/escribe", "JDBC")
  Rel(kitchen_svc, kafka, "Consume/produce ticket events", "Kafka protocol")

  Rel(api_gw, delivery_svc, "Gestiona entrega", "JSON/HTTPS REST")
  Rel(delivery_svc, delivery_db, "Lee/escribe tracking", "JDBC")
  Rel(delivery_svc, kafka, "Consume/produce delivery events", "Kafka protocol")

  Rel(api_gw, billing_svc, "Gestiona pago", "JSON/HTTPS REST")
  Rel(billing_svc, billing_db, "Lee/escribe cobros", "JDBC")
  Rel(billing_svc, kafka, "Consume/produce Saga de pago", "Kafka protocol")

  Rel(api_gw, notification_svc, "Gestiona notificaciones", "JSON/HTTPS REST")
  Rel(notification_svc, notification_db, "Lee/escribe notificaciones", "JDBC")
  Rel(notification_svc, kafka, "Consume/produce eventos de notificación", "Kafka protocol")

  Rel(billing_svc, stripe, "Procesa cobros", "JSON/HTTPS REST")
  Rel(order_svc, google_maps, "Obtiene rutas", "HTTPS API")
  Rel(notification_svc, sendgrid_twilio, "Envía email/SMS", "Email API / SMS API")
```

