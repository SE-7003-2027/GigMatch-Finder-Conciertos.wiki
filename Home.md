# 🎸 Bienvenido a la Wiki de Gigmatch

Gigmatch es una plataforma web desarrollada para conectar a los fanáticos de la música con conciertos en vivo basándose en sus gustos musicales reales. Este proyecto es desarrollado como parte de nuestro curso de Ciencias de la Computación en la Facultad de Ciencias (UNAM).

## 📌 Visión del Proyecto
Nuestra aplicación analiza los artistas más escuchados del usuario (vía Spotify), descubre artistas similares utilizando algoritmos de recomendación (vía Last.fm) y busca boletos disponibles para conciertos de todos ellos en su ciudad (vía Ticketmaster y geolocalización IP-API).

## 🛠️ Stack Tecnológico 
* **Backend:** Python con FastAPI
* **Frontend:** JavaScript
* **Base de Datos:** PostgreSQL
* **Herramientas de Pruebas:** Postman

### 🔌 Servicios Externos (APIs)
* **[Spotify Web API](https://developer.spotify.com/documentation/web-api):** Autenticación OAuth 2.0 y extracción del historial musical de los usuarios.
* **[Last.fm API](https://www.last.fm/api):** Algoritmo de recomendación y obtención de "Artistas Similares".
* **[Ticketmaster Discovery API](https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/):** Búsqueda de conciertos, festivales y disponibilidad de boletos.
* **[IP API](https://ip-api.com/docs):** Geolocalización del usuario para recomendar eventos cercanos.

## 📅 Gestión del Proyecto

* **Metodología:** Scrum
* **Control de Tareas:** GitHub Projects (Kanban / Issue Tracking)
* **Control de Versiones:** Git y GitHub

## 📚 Índice de Documentación
*(Estos enlaces se irán activando conforme creemos las páginas)*
- [Documentación de APIs](https://github.com/SE-7003-2027/GigMatch-Finder-Conciertos/wiki/APIs)
- [Historias de Usuario y Backlog]()
- [Arquitectura y Diagramas UML]()
- [Diseño UI/UX (Figma)]()
