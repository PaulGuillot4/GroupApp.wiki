# Documentación del Proyecto – GroupsApp

## 1. Introducción

### 1.1 Descripción General

GroupsApp es una aplicación web orientada a la gestión de comunidades y mensajería en tiempo real. El sistema permite crear grupos, organizar conversaciones mediante canales y mantener comunicación instantánea entre usuarios autenticados.

La plataforma combina APIs REST y comunicación WebSocket para ofrecer funcionalidades de administración, consulta de información y mensajería en tiempo real.

---

### 1.2 Problema que Resuelve

En muchas comunidades digitales la comunicación se vuelve desorganizada cuando no existe una plataforma centralizada que permita:

- Gestionar usuarios y permisos.
- Organizar conversaciones.
- Mantener historial de mensajes.
- Administrar grupos y canales.
- Controlar accesos y roles.

Esto genera pérdida de contexto, dificultades de coordinación y baja trazabilidad en las conversaciones.

GroupsApp busca resolver este problema mediante una plataforma centralizada que integra administración de comunidades y mensajería en tiempo real.

---

### 1.3 Objetivo del Proyecto

Desarrollar una plataforma web tipo MVP que permita a usuarios autenticados:

- Crear y administrar grupos.
- Organizar conversaciones por canales.
- Enviar mensajes grupales y privados.
- Consultar historial de mensajes.
- Compartir archivos e imágenes.
- Gestionar permisos mediante roles.

---

### 1.4 Público Objetivo

La aplicación está orientada a:

- Equipos de trabajo.
- Estudiantes.
- Comunidades digitales.
- Organizaciones pequeñas.
- Grupos que requieran comunicación organizada.

---

# 2. Arquitectura del Sistema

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

<img width="661" height="850" alt="image" src="https://github.com/user-attachments/assets/9abd45c9-1908-49de-923b-8d2bcba70f42" />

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

# 3. Stack Tecnológico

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

# 4. Estructura del Proyecto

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

# 5. Módulos del Sistema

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

### Endpoints principales

```http
GET    /api/groups/
POST   /api/groups/
GET    /api/groups/<group_id>/
PUT    /api/groups/<group_id>/
DELETE /api/groups/<group_id>/
```

### Membresías

```http
POST   /api/groups/<group_id>/join/
POST   /api/groups/<group_id>/leave/
GET    /api/groups/<group_id>/members/
POST   /api/groups/<group_id>/members/
DELETE /api/groups/<group_id>/members/<user_id>/
PUT    /api/groups/<group_id>/members/<user_id>/role/
```

### Canales

```http
GET    /api/groups/<group_id>/channels/
POST   /api/groups/<group_id>/channels/
PUT    /api/groups/<group_id>/channels/<channel_id>/
DELETE /api/groups/<group_id>/channels/<channel_id>/
```

---

## 5.5 `apps/chat_messages`

Responsable de:

- Mensajería.
- Historial de mensajes.
- Estados de mensajes.
- Comunicación WebSocket.

---

### Modelos principales

#### `Message`

Representa mensajes:

- Grupales.
- De canal.
- Privados.

Tipos soportados:

- Texto.
- Archivo.
- Imagen.

#### `MessageStatus`

Gestiona estados por usuario:

- `sent`
- `delivered`
- `read`

---

### Historial de Mensajes

El sistema implementa endpoints paginados para:

- Mensajes grupales.
- Mensajes de canales.
- Conversaciones privadas.

---

### WebSocket

#### Endpoint

```text
ws://<host>/ws/chat/?token=<access_token>
```

#### Acciones Cliente → Servidor

- `join_room`
- `send_message`
- `typing`
- `mark_as_read`
- `set_presence`

#### Eventos Servidor → Cliente

- `new_message`
- `message_delivered`
- `message_read`
- `user_typing`
- `presence_update`

---

### Salas WebSocket

```text
group_<uuid>
channel_<uuid>
private_<uid1>_<uid2>
```

---

## 5.6 `apps/files`

Responsable de:

- Subida de archivos.
- Validación de extensiones.
- Validación de tamaño.
- Generación de URLs.

Los archivos se almacenan en:

```text
media/chat_images/
media/chat_files/
```

### Endpoint principal

```http
POST /api/files/upload/
```

---

## 5.7 `apps/frontend`

Responsable de servir la interfaz del MVP.

### Templates principales

```text
/auth/login/
/auth/register/
/app/
```

### Archivos importantes

- `chat.js`
- Archivos CSS del chat.

---

# 6. Seguridad y Autenticación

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

# 7. Modelo de Datos

## Entidades Principales

| Entidad | Descripción |
|---|---|
| User | Usuario del sistema |
| Group | Comunidad principal |
| Channel | Canal dentro de un grupo |
| GroupMember | Relación usuario-grupo |
| Message | Mensajes del sistema |
| MessageStatus | Estado del mensaje por usuario |

---

## Reglas del Dominio

- Un usuario solo puede ver mensajes de grupos a los que pertenece.
- Los canales pertenecen a grupos.
- El owner posee permisos especiales.
- Los estados de mensaje se gestionan individualmente por usuario.