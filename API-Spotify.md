# Integración con la API de Spotify

**Enlaces Oficiales:**
* **Página Principal:** [Documentación Web API](https://developer.spotify.com/documentation/web-api)
* **Referencia y Consola Interactiva:** [Referencia API](https://developer.spotify.com/documentation/web-api/reference/) *(Útil para probar peticiones y ver los JSON en vivo).*

⚠️ **Nota sobre Modo Desarrollo:** Actualmente nuestra app está en fase de desarrollo. Solo pueden iniciar sesión las cuentas de Spotify que se agreguen manualmente por correo en el Dashboard (hasta un límite de 25 usuarios).

---

## Lenguajes y Bibliotecas Recomendadas

Contemplamos el uso de una biblioteca oficial (`Spotipy` en Python o `spotify-web-api-node` en JS). Utilizar cualquiera de estas bibliotecas, ahorra:
* Realizar nuestra propia codificación de las credenciales (`ClientID`, `ClientSecret`).
* Procesar texto plano manualmente para convertirlo a JSON.
* Programar un temporizador desde cero para controlar la caducidad del token.

---

## Autenticación OAuth 2.0 (Authorization Code Flow)

Guías de Autorización: 
* [Flujo de Autorización recomendado](https://developer.spotify.com/documentation/web-api/tutorials/code-flow)
* [Ejemplos de Código (GitHub)](https://github.com/spotify/web-api-examples/tree/master/authorization/authorization_code)

La implementación requiere programar 3 pasos clave en nuestro backend:

**1. Preparación y Configuración (Dashboard)**
* Necesitamos registrar Gigmatch en el *Spotify Developer Dashboard*.
* Obtendremos un `Client ID` y un `Client Secret`.
* Registraremos una `Redirect URI` (ej. `http://localhost:3000/callback`), que es la ruta de nuestro servidor a donde Spotify devolverá al usuario después de iniciar sesión.

**2. Endpoint de Login (El redireccionamiento)**
* Debemos crear una ruta en nuestra app (ej. `/login`).
* Cuando el usuario entre ahí, la biblioteca generará una URL de autorización de Spotify y redirigirá al navegador del usuario hacia allá.
* **Importante:** En este paso debemos solicitar explícitamente los *Scopes* (permisos). Para Gigmatch, pediremos `user-top-read` y `user-read-private`.

**3. Endpoint de Callback (El intercambio de tokens)**
* Crearemos la ruta `/callback` en nuestro servidor.
* Una vez que el usuario acepta dar permisos a Gigmatch, Spotify lo redirige a esta ruta agregando un código temporal en la URL (`?code=ABCD123...`).
* Usaremos un método de la biblioteca elegida (ej. `authorizationCodeGrant()`) que toma ese código y nuestro `Client Secret`, se comunica con Spotify en segundo plano, y nos devuelve dos llaves maestras:
  * **Access Token:** La llave para extraer el "Top de Artistas" (dura 1 hora).
  * **Refresh Token:** La llave para pedir nuevos *Access Tokens* en el futuro sin que el usuario tenga que volver a iniciar sesión.

> 💡 **Nota de Base de Datos:** Guardar el `Refresh Token` de cada usuario de forma segura en nuestra base de datos es indispensable para mantener sus perfiles actualizados.

---

## Endpoints Útiles

| Endpoint | Método | Scope Requerido | Utilidad |
| :--- | :--- | :--- | :--- |
| `/v1/me` | GET | `user-read-private`, `user-read-email` | **Creación de Perfiles:** Devuelve el ID único de Spotify, el nombre y el link de la foto asociada con la cuenta. |
| `/v1/me/top/artists` | GET | `user-top-read` | **Extracción de Gustos:** Devuelve los artistas más escuchados. Requiere el parámetro `time_range` (`short_term`: 4 semanas, `medium_term`: 6 meses, `long_term`: años). |
| `/v1/me/player/recently-played` | GET | `user-read-recently-played` | **Detector de obsesiones:** Devuelve las últimas 50 canciones reproducidas con la fecha y hora exacta (`played_at`). |
| `/v1/me/following?type=artist` | GET | `user-follow-read` | **Intención de usuario:** Devuelve la lista de artistas que sigue el usuario. |
| `/v1/artists` | GET | *(No aplica)* | **Mapeo de géneros:** Devuelve los géneros asociados a los artistas (Gustos similares -> Recomendaciones de festivales). |

---

## Códigos de Estado HTTP a interceptar en el código

| Código | Significado | Acción Requerida en Código |
| :--- | :--- | :--- |
| **401 Unauthorized** | El Access Token expiró o es inválido. | Ocurre cada 60 minutos. Nuestro código debe usar el *Refresh Token* para pedir un nuevo acceso y reintentar la petición automáticamente. |
| **403 Forbidden** | Acceso denegado. | Ocurre si: 1) Intentamos hacer algo sin pedir el Scope necesario, o 2) Alguien no registrado en la lista de los 25 usuarios del Modo Desarrollo intenta acceder. |
| **429 Too Many Requests** | Límite de peticiones excedido. | El límite es dinámico. Nuestro código debe capturar este error y leer el encabezado `Retry-After` para saber cuántos segundos pausar las peticiones. |