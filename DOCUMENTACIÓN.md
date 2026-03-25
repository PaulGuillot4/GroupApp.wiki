# Documentación del Proyecto – GroupsApp

## Descripción general

GroupsApp es una aplicación web desarrollada con Django que permite a los usuarios crear grupos y comunicarse en tiempo real. El sistema combina APIs REST (HTTP) con WebSockets para ofrecer una experiencia de chat dinámica.

El objetivo principal del proyecto es gestionar comunidades (grupos y canales) y permitir la comunicación entre usuarios mediante mensajes grupales, por canal o privados. Además, incluye funcionalidades como estados de mensajes (enviado, entregado, leído) y presencia en línea (online/offline).

---

## Arquitectura del sistema

La aplicación está construida bajo una arquitectura modular y por capas, separando claramente responsabilidades:

- Infraestructura: configuración del proyecto (`settings.py`, `urls.py`, `asgi.py`)
- Backend (Django):
  - Models: estructura de datos
  - Serializers: validación y transformación de datos
  - Views: lógica de APIs REST
  - Consumers: lógica en tiempo real (WebSockets)
- Base de datos: PostgreSQL
- Comunicación en tiempo real: Django Channels + Channel Layer

El sistema maneja dos tipos de comunicación:
- HTTP (REST) para operaciones CRUD
- WebSockets para chat en tiempo real

---

## Diagrama de arquitectura

<img width="661" height="850" alt="image" src="https://github.com/user-attachments/assets/346672f9-afa5-4972-bf79-675dedf128d2" />

---

## Gestión de grupos y canales

El sistema permite organizar a los usuarios en grupos y canales mediante las siguientes entidades:

- Group: representa un grupo principal
- Channel: subespacios dentro de un grupo
- GroupMember: relación entre usuario y grupo con roles

### Roles disponibles:
- Owner: dueño del grupo
- Admin: administrador
- Member: usuario regular

### Reglas importantes:
- Solo los administradores pueden crear canales
- El owner no puede abandonar el grupo sin transferir propiedad
- No se puede eliminar el canal “general”
- Un usuario solo puede unirse libremente a grupos de tipo “open”

---

## Sistema de mensajería

El sistema de chat soporta tres tipos de mensajes:

- Group: mensajes dentro de un grupo
- Channel: mensajes dentro de un canal específico
- Private: mensajes entre dos usuarios

### Modelos principales:
- Message: almacena el contenido del mensaje
- MessageStatus: guarda el estado del mensaje por usuario

### Estados de mensaje:
- sent (enviado)
- delivered (entregado)
- read (leído)

Esto permite un control detallado del estado de cada mensaje para cada usuario.

---

## Comunicación en tiempo real (WebSockets)

El sistema utiliza WebSockets para manejar la comunicación en tiempo real mediante Django Channels.

### Funcionamiento:
1. El cliente se conecta al servidor mediante WebSocket
2. Se autentica usando un token JWT
3. Se une a una sala específica

### Tipos de salas:
- group_<id>
- channel_<id>
- private_<userA>_<userB>

### Acciones principales:
- join_room: unirse a una sala
- send_message: enviar mensaje
- typing: indicar que el usuario está escribiendo
- mark_as_read: marcar mensajes como leídos
- set_presence: actualizar estado online/offline

### Eventos enviados al cliente:
- Nuevos mensajes
- Confirmación de entrega y lectura
- Indicador de escritura (typing)
- Actualización de presencia

---

## Flujo del sistema

### Flujo HTTP (REST):
1. El cliente realiza una petición HTTP
2. Django valida autenticación (JWT)
3. Se verifican permisos según el rol del usuario
4. Se procesa la lógica y se consulta la base de datos
5. Se devuelve una respuesta en formato JSON

### Flujo WebSocket:
1. El cliente establece conexión con token JWT
2. Se autentica mediante middleware
3. Se une a una sala
4. Envía acciones en formato JSON
5. El servidor procesa y emite eventos
6. Los clientes conectados reciben actualizaciones en tiempo real

---

## Autenticación

El sistema utiliza JWT (JSON Web Tokens) para autenticación:

- En HTTP: mediante Django REST Framework
- En WebSockets: mediante un middleware personalizado que extrae el token desde la query string

---

## Buenas prácticas implementadas

- Separación clara de responsabilidades (models, serializers, views, consumers)
- Uso de permisos por rol (owner, admin, member)
- Validaciones centralizadas en serializers
- Uso de paginación en historial de mensajes
- Optimización de consultas con select_related y prefetch_related
- Manejo de estados de mensajes por usuario

---

## Limitaciones y mejoras futuras

- La autenticación en algunas rutas no está completamente implementada
- Algunas apps (users, files, authentication) están incompletas
- El uso de tokens en query string para WebSockets puede ser menos seguro
- El acceso a chats privados no valida relaciones entre usuarios
- Se utiliza InMemoryChannelLayer, lo cual no es adecuado para producción (se recomienda Redis)

---

## Conclusión

GroupsApp es una aplicación que integra APIs REST con comunicación en tiempo real en Django. Implementa conceptos importantes como control de acceso, arquitectura por capas y sincronización en vivo, aunque aún presenta oportunidades de mejora para un entorno de producción.