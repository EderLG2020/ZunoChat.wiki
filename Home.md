<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ZunoChat — Wiki</h1>
<p>Bienvenido a la documentación técnica del proyecto <strong>ZunoChat</strong>, un clon de WhatsApp construido con Spring Boot. Este wiki cubre la arquitectura, configuración, módulos, API y flujos de la aplicación.</p>
<hr>
<h2>Navegación</h2>

Página | Descripción
-- | --
🏠 Home | Esta página
🚀 Setup & Configuración | Levantar el proyecto en local
🏗️ Arquitectura | Stack, infraestructura y decisiones de diseño
🔐 Autenticación | Registro, OTP, JWT y roles
💬 Mensajería | Conversaciones, mensajes y tipos soportados
⚡ Tiempo Real | WebSocket (STOMP), RabbitMQ, presencia y typing
📧 Servicio de Email | Integración con Brevo, templates y configuración
🛡️ Seguridad | Filtros JWT, permisos granulares y roles
🗄️ Base de Datos | Modelos, índices y estrategia de desnormalización
🐇 RabbitMQ | Exchanges, queues, routing keys y dead-letter
📮 API Reference | Todos los endpoints documentados
🔑 Códigos de Respuesta | Catálogo completo de AppCodes

</body></html><!--EndFragment-->
</body>
</html>

# ZunoChat — Wiki

Bienvenido a la documentación técnica del proyecto **ZunoChat**, un clon de WhatsApp construido con Spring Boot. Este wiki cubre la arquitectura, configuración, módulos, API y flujos de la aplicación.

---

## Navegación

| Página | Descripción |
|---|---|
| [[🏠 Home](https://claude.ai/chat/Home)](Home) | Esta página |
| [[🚀 Setup & Configuración](https://claude.ai/chat/Setup-y-Configuracion)](Setup-y-Configuracion) | Levantar el proyecto en local |
| [[🏗️ Arquitectura](https://claude.ai/chat/Arquitectura)](Arquitectura) | Stack, infraestructura y decisiones de diseño |
| [[🔐 Autenticación](https://claude.ai/chat/Autenticacion)](Autenticacion) | Registro, OTP, JWT y roles |
| [[💬 Mensajería](https://claude.ai/chat/Mensajeria)](Mensajeria) | Conversaciones, mensajes y tipos soportados |
| [[⚡ Tiempo Real](https://claude.ai/chat/Tiempo-Real)](Tiempo-Real) | WebSocket (STOMP), RabbitMQ, presencia y typing |
| [[📧 Servicio de Email](https://claude.ai/chat/Servicio-de-Email)](Servicio-de-Email) | Integración con Brevo, templates y configuración |
| [[🛡️ Seguridad](https://claude.ai/chat/Seguridad)](Seguridad) | Filtros JWT, permisos granulares y roles |
| [[🗄️ Base de Datos](https://claude.ai/chat/Base-de-Datos)](Base-de-Datos) | Modelos, índices y estrategia de desnormalización |
| [[🐇 RabbitMQ](https://claude.ai/chat/RabbitMQ)](RabbitMQ) | Exchanges, queues, routing keys y dead-letter |
| [[📮 API Reference](https://claude.ai/chat/API-Reference)](API-Reference) | Todos los endpoints documentados |
| [[🔑 Códigos de Respuesta](https://claude.ai/chat/Codigos-de-Respuesta)](Codigos-de-Respuesta) | Catálogo completo de AppCodes |

---

## Resumen del proyecto

ZunoChat es un backend de mensajería en tiempo real. A diferencia de WhatsApp, **no requiere número de teléfono**: el usuario crea su cuenta con DNI, username y email, verifica su identidad via OTP y puede empezar a chatear.

### Stack principal

| Capa | Tecnología |
|---|---|
| Framework | Spring Boot 3.3.2 · Java 21 |
| Base de datos | PostgreSQL 16 |
| Caché / Presencia | Redis 7.2 |
| Mensajería asíncrona | RabbitMQ 3.13 |
| Tiempo real | WebSocket + STOMP |
| Autenticación | JWT (jjwt 0.11.5) · BCrypt (strength 12) |
| Email | Brevo (ex-Sendinblue) |
| Colección de pruebas | Bruno |

---

## Estado actual

| Módulo | Estado |
|---|---|
| Registro + OTP | ✅ Implementado |
| Login JWT | ✅ Implementado |
| Conversaciones 1-a-1 | ✅ Implementado |
| Mensajes (TEXT, IMAGE, FILE, PAYLOAD) | ✅ Implementado |
| WebSocket tiempo real | ✅ Implementado |
| Typing indicator | ✅ Implementado |
| Presencia online/offline | ✅ Implementado |
| Read receipts (SENT → READ) | ✅ Implementado |
| Admin panel (ban, rol, delete) | ⚠️ Endpoints sin lógica real |
| Perfil de usuario | ❌ Pendiente |
| Chats grupales | ❌ Pendiente |
| Notificaciones push | ❌ Pendiente |