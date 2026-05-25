# C4 (seed v0.1) — FTGO (Food To Go)

## 1) c4_context.mmd (nivel 1)
```mermaid
C4Context
  title FTGO — Diagrama de contexto (nivel 1)

  Person(consumer, "Consumidor", "Ordena comida y recibe estado del pedido")
  Person(restaurant, "Restaurante", "Acepta/rechaza tickets y prepara comida")
  Person(courier, "Courier", "Acepta entregas y realiza tracking")
  Person(backoffice, "Empleado FTGO (back office)", "Soporte, operaciones y resolución de incidentes")

  System(ftgo, "FTGO Platform", "Marketplace de delivery (toma de pedidos, fulfillment, delivery, billing, notificaciones)")

  System_Ext(stripe, "Stripe", "Pasarela de pago")
  System_Ext(google_maps, "Google Maps", "Servicio de mapas")
  System_Ext(sendgrid_twilio, "SendGrid/Twilio", "Notificaciones (email/SMS)")

  Rel(consumer, ftgo, "Ordena comida", "iOS/Android o Web — JSON/HTTPS REST")
  Rel(ftgo, consumer, "Actualiza estado y confirmación", "Eventos y/o JSON/HTTPS REST")

  Rel(restaurant, ftgo, "Gestiona tickets", "Dashboard — JSON/HTTPS REST")
  Rel(ftgo, restaurant, "Notifica tickets y actualiza estado", "JSON/HTTPS REST y/o eventos")

  Rel(courier, ftgo, "Acepta/rechaza asignaciones", "App courier — JSON/HTTPS REST")
  Rel(ftgo, courier, "Entrega asignaciones y ruta", "Eventos async — Kafka protocol")

  Rel(backoffice, ftgo, "Opera y monitorea", "UI back office — JSON/HTTPS REST")

  Rel(ftgo, stripe, "Procesa cobros", "JSON/HTTPS REST")
  Rel(ftgo, google_maps, "Obtiene rutas y coordenadas", "HTTPS API")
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
  System_Ext(google_maps, "Google Maps", "Mapas y rutas")
  System_Ext(sendgrid_twilio, "SendGrid/Twilio", "Notificaciones")

  System_Boundary(ftgo, "FTGO Platform") {
    Container(mobile_app, "Mobile App", "React Native", "Interfaz del consumidor")
    Container(api_gw, "API Gateway", "Spring Cloud Gateway", "Punto de entrada")

    Container(consumer_svc, "Consumer Service", "Java/Spring Boot", "Consumer management")
    Container(order_svc, "Order Service", "Java/Spring Boot", "Order taking")
    Container(kitchen_svc, "Kitchen Service", "Java/Spring Boot", "Order fulfillment")
    Container(delivery_svc, "Delivery Service", "Java/Spring Boot", "Delivery y tracking")
    Container(billing_svc, "Billing Service", "Java/Spring Boot", "Billing y accounting")
    Container(notification_svc, "Notification Service", "Java/Spring Boot", "Notifications")

    ContainerDb(consumer_db, "Consumer DB", "PostgreSQL", "Datos de consumidor")
    ContainerDb(order_db, "Order DB", "PostgreSQL", "Pedidos")
    ContainerDb(kitchen_db, "Kitchen DB", "PostgreSQL", "Tickets")
    ContainerDb(delivery_db, "Delivery DB", "PostgreSQL", "Tracking")
    ContainerDb(billing_db, "Billing DB", "PostgreSQL", "Cobros/contabilidad")
    ContainerDb(notification_db, "Notification DB", "PostgreSQL", "Estado de notificaciones")

    Container(kafka, "Event Broker", "Apache Kafka", "Eventos de dominio")
  }

  Rel(consumer, mobile_app, "Ordena comida", "iOS/Android — JSON/HTTPS REST")
  Rel(mobile_app, api_gw, "Crea/consulta pedidos", "JSON/HTTPS REST")

  Rel(restaurant, api_gw, "Acepta/rechaza tickets", "JSON/HTTPS REST")
  Rel(api_gw, kitchen_svc, "Gestiona tickets", "JSON/HTTPS REST")

  Rel(courier, api_gw, "Acepta/rechaza asignaciones", "JSON/HTTPS REST")
  Rel(api_gw, delivery_svc, "Asigna entregas y tracking", "JSON/HTTPS REST")

  Rel(backoffice, api_gw, "Opera/monitorea", "JSON/HTTPS REST")

  Rel(api_gw, consumer_svc, "Consulta/actualiza consumidor", "JSON/HTTPS REST")
  Rel(consumer_svc, consumer_db, "Lee/escribe", "JDBC")

  Rel(api_gw, order_svc, "Crea pedidos", "JSON/HTTPS REST")
  Rel(order_svc, order_db, "Lee/escribe", "JDBC")
  Rel(order_svc, kafka, "Publica OrderCreated/OrderStateChanged", "Kafka protocol")

  Rel(kitchen_svc, kitchen_db, "Lee/escribe", "JDBC")
  Rel(kitchen_svc, kafka, "Consume/produce Ticket events", "Kafka protocol")

  Rel(delivery_svc, delivery_db, "Lee/escribe tracking", "JDBC")
  Rel(delivery_svc, kafka, "Consume/produce Delivery events", "Kafka protocol")

  Rel(billing_svc, billing_db, "Lee/escribe cobros", "JDBC")
  Rel(billing_svc, kafka, "Consume/produce Saga payment events", "Kafka protocol")

  Rel(notification_svc, notification_db, "Lee/escribe notificaciones", "JDBC")
  Rel(notification_svc, kafka, "Consume eventos para notificar", "Kafka protocol")

  Rel(billing_svc, stripe, "Procesa cobros", "JSON/HTTPS REST")
  Rel(order_svc, google_maps, "Obtiene rutas", "HTTPS API")
  Rel(notification_svc, sendgrid_twilio, "Envía email/SMS", "Email API / SMS API")
```

