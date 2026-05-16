<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Setup y Configuración</h1>
<h2>Requisitos</h2>

Herramienta | Versión mínima
-- | --
Java | 21
Maven | 3.9+ (o usar ./mvnw)
Docker + Docker Compose | cualquier versión reciente


<p>Para producción, todas las variables sensibles deben pasarse como variables de entorno:</p>
<pre><code class="language-bash">DB_URL=jdbc:postgresql://host:5432/zunochat
DB_USER=usuario_prod
DB_PASSWORD=password_prod
BREVO_API_KEY=tu_api_key
</code></pre></body></html><!--EndFragment-->
</body>
</html># 🚀 Setup y Configuración

## Requisitos

| Herramienta | Versión mínima |
|---|---|
| Java | 21 |
| Maven | 3.9+ (o usar `./mvnw`) |
| Docker + Docker Compose | cualquier versión reciente |

---

## 1. Clonar el repositorio

```bash
git clone https://github.com/EderLG2020/ZunoChat.git
cd ZunoChat
```

---

## 2. Levantar la infraestructura con Docker

El proyecto requiere **PostgreSQL**, **Redis** y **RabbitMQ**. Todos están definidos en `docker-compose.yml`:

```bash
docker compose up -d
```

Servicios que se levantan:

| Servicio | Puerto | Credenciales |
|---|---|---|
| PostgreSQL | `5432` | `admin` / `admin123` |
| pgAdmin | `5050` | `admin@admin.com` / `admin123` |
| Redis | `6379` | password: `redis123` |
| RabbitMQ | `5672` | `rabbit` / `rabbit123` |
| RabbitMQ Management UI | `15672` | `rabbit` / `rabbit123` |

---

## 3. Configurar variables de entorno locales

> ⚠️ **IMPORTANTE:** El archivo `application-dev.properties` no debe commitearse con credenciales reales. Ver [[Issue #21](https://github.com/EderLG2020/ZunoChat/issues/21)](https://github.com/EderLG2020/ZunoChat/issues/21).

Crea el archivo `src/main/resources/application-dev.properties` basándote en el ejemplo:

```properties
# Base de datos
spring.datasource.url=jdbc:postgresql://localhost:5432/zunochat
spring.datasource.username=admin
spring.datasource.password=admin123
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# JWT (mínimo 32 caracteres para HS256)
jwt.secret=zunochat_dev_secret_clave_super_segura_2024!

# Email (Brevo)
brevo.api-key=TU_API_KEY_DE_BREVO
brevo.from.email=tu_correo@ejemplo.com
brevo.from.name=ZunoChat
email.enabled=true

# Redis
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.password=redis123
spring.data.redis.timeout=2000ms

# RabbitMQ
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=rabbit
spring.rabbitmq.password=rabbit123
spring.rabbitmq.virtual-host=zunochat

# WebSocket — orígenes permitidos
websocket.allowed-origins=http://localhost:3000,http://localhost:5173
```

---

## 4. Ejecutar la aplicación

```bash
# Con el wrapper de Maven incluido en el proyecto
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

# O si tienes Maven instalado globalmente
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

La aplicación arranca en `http://localhost:8080`.

---

## 5. Verificar que todo está corriendo

```bash
# Health check básico (Spring Boot Actuator si está habilitado)
curl http://localhost:8080/actuator/health

# O probar el login del superadmin creado por el DataSeeder
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"identifier": "superadmin", "password": "Super@2024!"}'
```

---

## 6. Datos de prueba (DataSeeder)

Al arrancar en modo `dev`, el `DataSeeder` crea automáticamente:

| Usuario | Password | Rol |
|---|---|---|
| `superadmin` | `Super@2024!` | SUPERADMIN |
| `admin1` | `Admin@2024!` | ADMIN |
| `admin2` | `Admin@2024!` | ADMIN |
| 200 usuarios fake | `User@2024!` | USER |

Los usuarios fake tienen username del tipo `juan_4821`, email `juan_4821@mail.com` y DNI aleatorio de 8 dígitos.

> El seeder es idempotente: si los usuarios ya existen, no los duplica.

---

## 7. Colección Bruno

El proyecto incluye una colección Bruno en `zunochat-bruno/` con los endpoints organizados:

```
zunochat-bruno/
├── environments/
│   └── dev.bru          ← define baseUrl = http://localhost:8080
├── users/
│   ├── auth/
│   │   ├── register.bru
│   │   ├── verify-otp.bru
│   │   └── login.bru
│   └── admin/
│       ├── dashboard-ver.bru
│       ├── usuario-ban.bru
│       ├── usuario-eliminar.bru
│       ├── usuario-rol.bru
│       └── usuarios-listar.bru
└── message/
    ├── crear conversacion.bru
    ├── listar conversacion.bru
    ├── Enviar mensaje.bru
    ├── Mensajes paginados.bru
    └── Marcar como visto.bru
```

Para usarla: instala [[Bruno](https://www.usebruno.com/)](https://www.usebruno.com/), abre la carpeta `zunochat-bruno/` como colección y activa el entorno `dev`.

---

## Perfiles disponibles

| Perfil | Descripción |
|---|---|
| `dev` | OTP visible en la respuesta API, logs detallados, DDL auto-update |
| `prod` | OTP solo por email, DDL validate, logs reducidos, secretos por variables de entorno |

Para producción, todas las variables sensibles deben pasarse como variables de entorno:

```bash
DB_URL=jdbc:postgresql://host:5432/zunochat
DB_USER=usuario_prod
DB_PASSWORD=password_prod
BREVO_API_KEY=tu_api_key
```