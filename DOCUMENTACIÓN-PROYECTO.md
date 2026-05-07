# Documentación del Proyecto – GroupsApp

# Sección 1. Introducción

## 1.1 Descripción General

GroupsApp es una aplicación web orientada a la gestión de comunidades y mensajería en tiempo real. El sistema permite crear grupos, organizar conversaciones mediante canales y mantener comunicación instantánea entre usuarios autenticados.

La plataforma combina APIs REST y comunicación WebSocket para ofrecer funcionalidades de administración, consulta de información y mensajería en tiempo real.

---

## 1.2 Problema que Resuelve

En muchas comunidades digitales la comunicación se vuelve desorganizada cuando no existe una plataforma centralizada que permita:

- Gestionar usuarios y permisos.
- Organizar conversaciones.
- Mantener historial de mensajes.
- Administrar grupos y canales.
- Controlar accesos y roles.

Esto genera pérdida de contexto, dificultades de coordinación y baja trazabilidad en las conversaciones.

GroupsApp busca resolver este problema mediante una plataforma centralizada que integra administración de comunidades y mensajería en tiempo real.

---

## 1.3 Objetivo del Proyecto

Desarrollar una plataforma web tipo MVP que permita a usuarios autenticados:

- Crear y administrar grupos.
- Organizar conversaciones por canales.
- Enviar mensajes grupales y privados.
- Consultar historial de mensajes.
- Compartir archivos e imágenes.
- Gestionar permisos mediante roles.


---

# Sección 2. Arquitectura del Sistema

## 2.1 Arquitectura General

GroupsApp utiliza una arquitectura monolítica modular basada en Django.

El sistema combina dos mecanismos principales de comunicación:

### HTTP / REST

Utilizado para:

- Gestión de grupos.
- Administración de usuarios.
- Consulta de historial.
- Gestión de canales.
- Subida de archivos.

### WebSocket

Utilizado para:

- Mensajería en tiempo real.
- Indicadores de escritura.
- Estados de lectura.
- Presencia de usuarios.

El proyecto funciona sobre ASGI mediante Daphne, permitiendo manejar HTTP y WebSocket simultáneamente.

---

## 2.2 Diagrama Arquitectónico
<img width="661" height="850" alt="image" src="https://github.com/user-attachments/assets/007ab469-a3d2-4f0b-9163-1b13ae8bc7e9" />

---

## 2.3 Capas del Sistema

### Infraestructura (`config/`)

Encargada de:

- Configuración general del proyecto.
- Routing.
- Configuración ASGI.
- Configuración de Channels.

### API

Encargada de:

- Validación de datos.
- Serialización.
- Respuestas JSON.
- Exposición de endpoints.

### Dominio

Encargada de:

- Reglas de negocio.
- Servicios.
- Lógica desacoplada.

### Persistencia

Encargada de:

- Modelos.
- Relaciones.
- Gestión de PostgreSQL.

### Tiempo Real

Encargada de:

- Conexiones WebSocket.
- Difusión de eventos.
- Estados de mensajes.
- Presencia de usuarios.

---

# Sección 3. Stack Tecnológico

| Tecnología | Uso |
|---|---|
| Django 4.2 | Backend principal |
| Django REST Framework | API REST |
| Django Channels 4 | Comunicación WebSocket |
| Daphne | Servidor ASGI |
| PostgreSQL | Base de datos |
| SimpleJWT | Autenticación JWT |
| Docker | Contenedorización |
| Docker Compose | Orquestación local |
| HTML/CSS/JavaScript | Frontend del MVP |

---

# Sección 4. Estructura del Proyecto

```text
GroupsApp/
│
├── README.md
├── DOCUMENTACION.md
├── groupsapp/
│   ├── manage.py
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── config/
│   ├── apps/
│   ├── templates/
│   └── static/
```

---

## 4.1 Configuración (`config/`)

### `settings.py`

Contiene:

- Configuración de PostgreSQL.
- Configuración JWT.
- Configuración de Channels.
- Variables de entorno.
- Configuración ASGI.

### `urls.py`

Define:

- Rutas web.
- Endpoints API.
- Integración de aplicaciones.

### `asgi.py`

Encargado de:

- Configuración ASGI.
- Integración HTTP y WebSocket.
- Middleware JWT para WebSocket.

---

# Sección 5. Módulos del Sistema

## 5.1 `apps/core`

Módulo compartido encargado de centralizar:

- Manejo de errores.
- Respuestas estándar.
- Excepciones personalizadas.

Archivos principales:

- `exceptions.py`
- `exception_handler.py`
- `responses.py`

---

## 5.2 `apps/authentication`

Responsable de:

- Registro de usuarios.
- Inicio de sesión.
- Refresh de tokens.
- Logout.

La autenticación se implementa mediante JWT.

### Endpoints principales

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/refresh
```

---

## 5.3 `apps/users`

Responsable de:

- Modelo de usuario personalizado.
- Perfil de usuario.
- Búsqueda de usuarios.

### Modelo `User`

Extiende `AbstractUser` e incluye:

- `avatar`
- `bio`
- `last_seen`
- `created_at`

### Endpoints principales

```http
GET /api/users/me/
GET /api/users/search/?q=<texto>
```

---

## 5.4 `apps/groups`

Responsable de:

- Gestión de grupos.
- Gestión de canales.
- Membresías.
- Roles.

### Modelos principales

#### `Group`

Representa una comunidad.

Campos importantes:

- `owner`
- `subscription_type`
- `avatar`

#### `Channel`

Representa un canal dentro de un grupo.

#### `GroupMember`

Relaciona usuarios con grupos y roles.

Roles disponibles:

- `admin`
- `member`

El owner se gestiona mediante `Group.owner`.

---

### Reglas de Negocio

- El canal `general` se crea automáticamente.
- El canal `general` no puede eliminarse.
- Solo administradores pueden gestionar canales.
- El owner no puede abandonar el grupo.
- Solo grupos abiertos permiten unión libre.

---

## 5.5 `apps/chat_messages`

Responsable de:

- Mensajería.
- Historial de mensajes.
- Estados de mensajes.
- Comunicación WebSocket.

### Tipos de Mensajes

- Grupales.
- De canal.
- Privados.

### Estados de Mensajes

- `sent`
- `delivered`
- `read`

### Endpoint WebSocket

```text
ws://<host>/ws/chat/?token=<access_token>
```

### Eventos WebSocket

- `new_message`
- `message_delivered`
- `message_read`
- `user_typing`
- `presence_update`

---

## 5.6 `apps/files`

Responsable de:

- Subida de archivos.
- Validación de extensiones.
- Validación de tamaño.
- Generación de URLs.

---

## 5.7 `apps/frontend`

Responsable de servir la interfaz del MVP.

Templates principales:

- `/auth/login/`
- `/auth/register/`
- `/app/`

---

# Sección 6. Seguridad y Autenticación

## 6.1 Autenticación HTTP

La API utiliza JWT mediante:

```text
Authorization: Bearer <token>
```

---

## 6.2 Autenticación WebSocket

La autenticación WebSocket se realiza mediante:

```text
?token=<access_token>
```

El middleware `JWTAuthMiddleware` valida el token y asigna el usuario autenticado al `scope`.

---

## 6.3 Permisos

Permisos implementados:

- `IsGroupMember`
- `IsGroupAdmin`
- `IsGroupOwner`

---

# Sección 7. Modelo de Datos

## 7.1 Entidades Principales

| Entidad | Descripción |
|---|---|
| User | Usuario del sistema |
| Group | Comunidad principal |
| Channel | Canal dentro de un grupo |
| GroupMember | Relación usuario-grupo |
| Message | Mensajes del sistema |
| MessageStatus | Estado del mensaje por usuario |

---

## 7.2 Reglas del Dominio

- Un usuario solo puede ver mensajes de grupos a los que pertenece.
- Los canales pertenecen a grupos.
- El owner posee permisos especiales.
- Los estados de mensaje se gestionan individualmente por usuario.

---

# Sección 8. Conclusión

GroupsApp es una plataforma orientada a la gestión de comunidades y mensajería en tiempo real que integra APIs REST y comunicación WebSocket dentro de una arquitectura modular basada en Django.

El sistema implementa funcionalidades de autenticación, administración de grupos, canales, mensajería y control de permisos, permitiendo mantener conversaciones organizadas y seguras dentro de diferentes tipos de comunidades digitales.

La estructura modular del proyecto facilita la separación de responsabilidades y permite mantener una arquitectura clara para el desarrollo y mantenimiento de la aplicación.