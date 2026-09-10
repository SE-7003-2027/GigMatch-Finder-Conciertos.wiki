# 📖 Historias de Usuario: Gigmatch

## 📋 Resumen de Épicas (Epics)

| ID Épica | Nombre | Descripción Breve |
| :--- | :--- | :--- |
| **EPIC-01** | Autenticación y Perfil Musical (Spotify) | Gestión del acceso del usuario y extracción automatizada de sus gustos musicales. |
| **EPIC-02** | Contexto y Geolocalización (IP-API) | Detección automática de la región del usuario para segmentar la búsqueda de eventos. |
| **EPIC-03** | Motor de Conciertos (Ticketmaster) | Búsqueda, filtrado y visualización de eventos musicales en vivo. |
| **EPIC-04** | Descubrimiento Musical | Ampliación de recomendaciones basadas en artistas afines a los gustos del usuario. |

---

## 🏗️ Desglose de Épicas (Backlog)

### 🎧 EPIC-01: Autenticación y Perfil Musical

#### US-01: Inicio de sesión transparente
> **Como** usuario amante de la música,
> **quiero** iniciar sesión en Gigmatch utilizando mi cuenta de Spotify,
> **para** acceder a la plataforma rápidamente sin tener que registrar contraseñas ni correos nuevos.

**Criterios de Aceptación:**
* La pantalla principal debe mostrar un botón claro de "Iniciar sesión con Spotify".
* El sistema debe utilizar el flujo OAuth 2.0 (Authorization Code).
* Al autorizar los permisos, el backend debe generar/guardar el Token y redirigir al usuario al dashboard principal de Gigmatch.

#### US-02: Extracción automática de gustos musicales
> **Como** usuario de Gigmatch,
> **quiero** que la aplicación identifique mis artistas favoritos automáticamente,
> **para** no tener que configurar mis preferencias musicales manualmente.

**Criterios de Aceptación:**
* El sistema debe consumir el endpoint de Spotify `/v1/me/top/artists` inmediatamente después del login.
* La interfaz debe renderizar una sección llamada "Tus Artistas Top" mostrando al menos las 5 bandas/artistas principales con su respectiva fotografía.

---

### 🌍 EPIC-02: Contexto y Geolocalización

#### US-03: Detección automática de región
> **Como** usuario,
> **quiero** que la plataforma detecte en qué país o ciudad me encuentro,
> **para** mostrarme únicamente los conciertos que me quedan cerca.

**Criterios de Aceptación:**
* El backend debe capturar la IP del usuario y consultar IP-API para obtener el código de país (ej. `MX`).
* El dashboard debe mostrar un indicador visual de la ubicación detectada (ej. "Buscando conciertos en México").
* *(Opcional)* El usuario debe tener un botón para cambiar la ciudad/país si planea viajar.

---

### 🎟️ EPIC-03: Motor de Conciertos

#### US-04: Visualización de próximos eventos
> **Como** usuario,
> **quiero** ver una lista de próximos conciertos de mis artistas favoritos en mi país,
> **para** planear mi asistencia y no perderme ninguna gira.

**Criterios de Aceptación:**
* El backend cruzará la lista de artistas (Spotify) y el país (IP-API) contra el buscador de Ticketmaster.
* El frontend mostrará una tarjeta por evento que incluya: Título del concierto, fecha, nombre del recinto y foto del artista.
* Si el artista no tiene fechas programadas, se debe mostrar un estado vacío amigable (ej. "Sin giras próximas por tu zona").

#### US-05: Redirección segura a compra
> **Como** usuario interesado en un concierto,
> **quiero** poder hacer clic en el evento y ser enviado a la página oficial de venta,
> **para** adquirir mis boletos de forma segura y evitar fraudes.

**Criterios de Aceptación:**
* Cada tarjeta de evento debe tener un botón primario de "Comprar Boletos".
* Al hacer clic, se abrirá una nueva pestaña en el navegador con la URL oficial extraída del JSON de Ticketmaster.

---

### 🎸 EPIC-04: Descubrimiento Musical

#### US-06: Recomendación por similitud musical
> **Como** usuario que busca expandir sus horizontes,
> **quiero** ver recomendaciones de conciertos de bandas similares a las que ya escucho,
> **para** descubrir experiencias nuevas en vivo.

**Criterios de Aceptación:**
* El sistema enviará el "Top de Artistas" a la API de Last.fm para obtener una lista de bandas afines.
* Se buscarán eventos en Ticketmaster para esta nueva lista de bandas.
* Estos eventos se renderizarán en una fila o carrusel separado titulado "Descubre nuevas bandas en vivo".