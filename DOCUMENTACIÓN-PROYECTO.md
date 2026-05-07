# Documentación del Proyecto – groupsapp-ms

# Sección 1. Introducción

## 1.1 Descripción General

`groupsapp-ms` es un sistema de comunicación y gestión de comunidades desarrollado bajo una arquitectura de microservicios. El proyecto integra autenticación, gestión de usuarios, grupos, mensajería en tiempo real, notificaciones asíncronas y manejo de archivos mediante servicios desacoplados que se comunican principalmente utilizando gRPC y eventos con Kafka.

La solución está diseñada para demostrar el funcionamiento completo de un sistema distribuido orientado a chat y colaboración en tiempo real, permitiendo validar flujos end-to-end mediante Docker Compose y despliegues en Kubernetes.

---

## 1.2 Problema que Resuelve

En muchas plataformas de comunicación los módulos de autenticación, mensajería y administración de usuarios suelen estar fuertemente acoplados dentro de una única aplicación, dificultando:

- La escalabilidad.
- El mantenimiento.
- La evolución independiente de componentes.
- La comunicación en tiempo real.
- El procesamiento asíncrono de eventos.

`groupsapp-ms` resuelve este problema mediante una arquitectura basada en microservicios donde cada servicio tiene una responsabilidad específica y se comunica utilizando gRPC, WebSockets y eventos distribuidos mediante Kafka.

---

## 1.3 Objetivo del Proyecto

Desarrollar una plataforma distribuida de comunicación en tiempo real que permita:

- Gestionar usuarios y autenticación.
- Administrar grupos y canales.
- Enviar mensajes privados y grupales.
- Manejar presencia y estados de lectura.
- Compartir archivos.
- Procesar eventos asíncronos.
- Validar comunicación entre microservicios.

---

## 1.4 Público Objetivo

La plataforma está orientada a:

- Equipos de trabajo.
- Comunidades digitales.
- Aplicaciones colaborativas.
- Sistemas de mensajería escalables.
- Entornos académicos y demostrativos de microservicios.

---

# Sección 2. Arquitectura del Sistema

## 2.1 Arquitectura General

`groupsapp-ms` implementa una arquitectura basada en microservicios.

El sistema se compone de múltiples servicios independientes encargados de funcionalidades específicas como autenticación, usuarios, grupos, mensajería y archivos.

La comunicación entre servicios se realiza principalmente mediante:

- gRPC.
- Kafka.
- HTTP REST.
- WebSocket.

El acceso principal del cliente se realiza a través de un Gateway que centraliza las solicitudes públicas y las distribuye hacia los servicios internos.

---

## 2.2 Diagrama Arquitectónico

```text
(Inserte aquí el diagrama arquitectónico)
```

---

## 2.3 Componentes Principales

### Gateway

Servicio principal de entrada al sistema.

Responsabilidades:

- Exponer la API pública.
- Enrutar solicitudes.
- Servir recursos HTTP.
- Realizar proxy de WebSocket y media.
- Comunicarse con servicios internos vía gRPC.

---

### Auth Service

Responsable de:

- Registro de usuarios.
- Inicio de sesión.
- Refresh de tokens.
- Validación JWT.

---

### Users Service

Responsable de:

- Gestión de perfiles.
- Búsqueda de usuarios.
- Manejo de `last_seen`.

---

### Groups Service

Responsable de:

- Gestión de grupos.
- Gestión de canales.
- Membresías.
- Roles de usuario.

---

### Messaging Service

Responsable de:

- Mensajería en tiempo real.
- Persistencia de mensajes.
- WebSockets.
- Presencia de usuarios.
- Eventos de lectura y escritura.

---

### Files Service

Responsable de:

- Subida de archivos.
- Gestión de metadatos.
- Proxy de archivos multimedia.

---

### Notifications Service

Responsable de:

- Consumo de eventos Kafka.
- Procesamiento de notificaciones.
- Actualización de presencia y `last_seen`.

---

## 2.4 Comunicación entre Servicios

El sistema utiliza múltiples mecanismos de comunicación:

### gRPC

Utilizado para:

- Comunicación interna entre microservicios.
- Operaciones del dominio.
- Consultas distribuidas.

---

### Kafka

Utilizado para:

- Publicación de eventos.
- Procesamiento asíncrono.
- Notificaciones distribuidas.

Tópicos utilizados:

- `messages.sent`
- `messages.read`
- `presence.changed`

---

### WebSocket

Utilizado para:

- Chat en tiempo real.
- Indicadores de escritura.
- Presencia de usuarios.
- Estados de lectura.

---

# Sección 3. Stack Tecnológico

| Tecnología | Uso |
|---|---|
| Python | Lenguaje principal |
| FastAPI | Gateway |
| Django | Servicios Auth y Messaging |
| Django Channels | WebSockets |
| SQLAlchemy | Persistencia en servicios |
| gRPC | Comunicación interna |
| Protocol Buffers | Definición de contratos |
| Apache Kafka | Eventos distribuidos |
| PostgreSQL | Base de datos |
| Docker Compose | Ejecución local |
| Kubernetes | Despliegue |
| WebSocket | Tiempo real |

---

# Sección 4. Estructura General del Proyecto

```text
groupsapp-ms/
│
├── docker-compose.yml
├── proto/
├── scripts/
├── k8s/
├── services/
│   ├── gateway/
│   ├── auth/
│   ├── users/
│   ├── groups/
│   ├── messaging/
│   ├── files/
│   └── notifications/
```

---

## 4.1 `proto/`

Contiene los contratos gRPC definidos mediante Protocol Buffers.

Archivos `.proto` utilizados para:

- Definir servicios.
- Definir mensajes.
- Establecer comunicación entre microservicios.

---

## 4.2 `services/`

Contiene todos los microservicios del sistema.

Cada servicio implementa una responsabilidad específica y puede ejecutarse de manera independiente.

---

## 4.3 `scripts/`

Incluye scripts utilizados para:

- Validaciones end-to-end.
- Pruebas manuales.
- Automatización básica.

---

## 4.4 `k8s/`

Contiene manifiestos Kubernetes para despliegue de:

- Servicios.
- Deployments.
- StatefulSets.
- Ingress.
- Autoscaling.

---

# Sección 5. Servicios del Sistema

## 5.1 Gateway Service

Servicio FastAPI encargado de exponer la API pública.

### Responsabilidades

- Enrutamiento de solicitudes.
- Comunicación gRPC.
- Proxy de WebSocket.
- Proxy de archivos multimedia.
- Validación de autenticación.

### Puerto principal

```text
:8000
```

---

## 5.2 Auth Service

Servicio encargado de autenticación y validación JWT.

### Funcionalidades

- Registro.
- Login.
- Refresh.
- Logout.
- Validación de tokens.

### Tecnologías

- Django
- SimpleJWT
- gRPC

---

## 5.3 Users Service

Servicio encargado de usuarios y perfiles.

### Funcionalidades

- Perfil de usuario.
- Búsqueda de usuarios.
- Actualización de `last_seen`.

### Protocolos

- REST
- gRPC

---

## 5.4 Groups Service

Servicio encargado de grupos y canales.

### Funcionalidades

- CRUD de grupos.
- Gestión de miembros.
- Gestión de roles.
- Gestión de canales.

---

## 5.5 Messaging Service

Servicio encargado de la comunicación en tiempo real.

### Funcionalidades

- WebSockets.
- Persistencia de mensajes.
- Eventos de lectura.
- Typing indicators.
- Presencia.

### Protocolos

- WebSocket
- gRPC

---

## 5.6 Files Service

Servicio encargado de archivos multimedia.

### Funcionalidades

- Upload de archivos.
- Gestión de metadatos.
- Proxy de archivos.

---

## 5.7 Notifications Service

Servicio encargado del procesamiento de eventos asíncronos.

### Funcionalidades

- Consumo de Kafka.
- Push de notificaciones.
- Actualización de presencia.

---

# Sección 6. Requisitos Funcionales

| ID | Requisito |
|---|---|
| RF-01 | Registro e inicio de sesión |
| RF-02 | Validación JWT |
| RF-03 | Gestión de perfiles |
| RF-04 | Búsqueda de usuarios |
| RF-05 | CRUD de grupos |
| RF-06 | Gestión de membresías |
| RF-07 | Gestión de roles |
| RF-08 | Gestión de canales |
| RF-09 | Mensajería WebSocket |
| RF-10 | Historial de mensajes |
| RF-11 | Notificaciones asíncronas |
| RF-12 | Presencia y `last_seen` |
| RF-13 | Subida de archivos |

---

# Sección 7. Tiempo Real y Eventos

## 7.1 WebSocket

El sistema implementa comunicación en tiempo real mediante WebSocket autenticado.

### Funcionalidades

- Envío de mensajes.
- Recepción de mensajes.
- Typing indicators.
- Presencia.
- Read receipts.

---

## 7.2 Eventos Kafka

Messaging publica eventos hacia Kafka para desacoplar el procesamiento de notificaciones.

### Eventos utilizados

```text
messages.sent
messages.read
presence.changed
```

---

# Sección 8. Infraestructura y Despliegue

## 8.1 Docker Compose

La ejecución local utiliza Docker Compose para levantar:

- PostgreSQL.
- Kafka.
- Zookeeper.
- Gateway.
- Auth.
- Users.
- Groups.
- Messaging.
- Files.
- Notifications.

---

## 8.2 Kubernetes

El proyecto incluye manifiestos Kubernetes para despliegue de:

- Servicios.
- Deployments.
- StatefulSets.
- Ingress.
- HPA (Horizontal Pod Autoscaler).

---

# Sección 9. Modelo del Dominio

| Entidad | Responsabilidad |
|---|---|
| Usuario | Identidad y perfil |
| Grupo | Comunidad principal |
| Canal | Espacio de conversación |
| Mensaje | Comunicación entre usuarios |
| Archivo | Recursos multimedia |
| Evento | Comunicación asíncrona |

---

# Sección 10. Conclusión

`groupsapp-ms` implementa una arquitectura distribuida orientada a mensajería y colaboración en tiempo real mediante microservicios desacoplados.

El sistema integra autenticación JWT, comunicación gRPC, eventos distribuidos con Kafka y WebSockets para construir una plataforma capaz de manejar grupos, usuarios, mensajes y notificaciones en tiempo real.

La separación por servicios permite mantener responsabilidades claras dentro de la arquitectura, facilitando la comunicación interna, la organización del sistema y la validación completa de flujos end-to-end en entornos locales y distribuidos.