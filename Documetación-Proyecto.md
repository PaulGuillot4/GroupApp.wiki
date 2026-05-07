<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># Documentación del Proyecto – GroupsApp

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

```text
(Inserte aquí el diagrama arquitectónico)
</code></pre><hr><h2>2.3 Capas del Sistema</h2><h3>Infraestructura (<code inline="">config/</code>)</h3><p>Encargada de:</p><ul><li><p>Configuración general del proyecto.</p></li><li><p>Routing.</p></li><li><p>Configuración ASGI.</p></li><li><p>Configuración de Channels.</p></li></ul><h3>API</h3><p>Encargada de:</p><ul><li><p>Validación de datos.</p></li><li><p>Serialización.</p></li><li><p>Respuestas JSON.</p></li><li><p>Exposición de endpoints.</p></li></ul><h3>Dominio</h3><p>Encargada de:</p><ul><li><p>Reglas de negocio.</p></li><li><p>Servicios.</p></li><li><p>Lógica desacoplada.</p></li></ul><h3>Persistencia</h3><p>Encargada de:</p><ul><li><p>Modelos.</p></li><li><p>Relaciones.</p></li><li><p>Gestión de PostgreSQL.</p></li></ul><h3>Tiempo Real</h3><p>Encargada de:</p><ul><li><p>Conexiones WebSocket.</p></li><li><p>Difusión de eventos.</p></li><li><p>Estados de mensajes.</p></li><li><p>Presencia de usuarios.</p></li></ul><hr><h1>3. Stack Tecnológico</h1>
Tecnología | Uso
-- | --
Django 4.2 | Backend principal
Django REST Framework | API REST
Django Channels 4 | Comunicación WebSocket
Daphne | Servidor ASGI
PostgreSQL | Base de datos
SimpleJWT | Autenticación JWT
Docker | Contenedorización
Docker Compose | Orquestación local
HTML/CSS/JavaScript | Frontend del MVP

<hr><h2>Reglas del Dominio</h2><ul><li><p>Un usuario solo puede ver mensajes de grupos a los que pertenece.</p></li><li><p>Los canales pertenecen a grupos.</p></li><li><p>El owner posee permisos especiales.</p></li><li><p>Los estados de mensaje se gestionan individualmente por usuario.</p></li></ul><pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>