# 🎵 Integración API: Last.fm

Esta página documenta los hallazgos técnicos para usar Last.fm como el motor de recomendación de artistas similares en Gigmatch.

## 🔗 Endpoint Principal
Utilizaremos exclusivamente el método `artist.getSimilar`:
`http://ws.audioscrobbler.com/2.0/?method=artist.getsimilar&artist=[NOMBRE]&api_key=[KEY]&format=json`

## 🔐 Autenticación
* **Tipo:** API Key simple.
* **Seguridad:** NO requiere que el usuario inicie sesión. La `api_key` se debe almacenar de forma segura en las variables de entorno (`.env`) del proyecto y nunca subirse dura en el código.

## 📊 Hallazgos y Reglas de Negocio
1. **Formato:** Siempre se debe agregar `&format=json` al final de la URL para evitar respuestas en XML.
2. **Precisión (`match`):** La API devuelve un valor llamado `match` que va de `0.0` a `1.0`. Gigmatch utilizará este valor para filtrar qué tan similar debe ser un artista para recomendarle su concierto al usuario.
3. **⚠️ Limitación de Imágenes:** Por derechos de autor, Last.fm ya no devuelve fotografías reales de los artistas en el array `"image"`, sino una estrella gris por defecto. **Decisión del equipo:** Las fotos de los artistas deberán ser extraídas mediante la API de Spotify.