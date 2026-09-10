Este documento describe el "qué" y el "por qué" detrás de Gigmatch, enfocado en las necesidades del usuario y los objetivos del producto, sin profundizar en detalles de implementación técnica.

---

## 🛑 1. El Problema
Actualmente, los amantes de la música pierden tiempo buscando manualmente si sus artistas favoritos tienen giras o conciertos próximos en su ciudad. Las plataformas de boletaje obligan al usuario a buscar artista por artista, lo que resulta en una experiencia tediosa y provoca que muchas personas se pierdan eventos en vivo simplemente por no enterarse a tiempo. 

**Oportunidad de negocio:** Crear un hub centralizado que cruce automáticamente lo que el usuario ya escucha con la oferta de eventos locales en tiempo real.

---

## 🎯 2. Objetivos y lo que se queda fuera

### Objetivos (Lo que será el éxito del sistema)
* Lograr una experiencia *Zero-Input*: El usuario debe obtener recomendaciones de conciertos precisas en su ciudad con un solo clic, sin tener que teclear el nombre de ninguna banda ni su ubicación.
* Fomentar el descubrimiento musical conectando gustos actuales con artistas afines que estén de gira.

### Fuera del alcance (Lo que no hará el producto actual)
* **No somos una pasarela de pagos:** Gigmatch no venderá boletos, no procesará tarjetas de crédito ni gestionará devoluciones.
* **No hay gestión de contraseñas:** No almacenaremos correos ni crearemos un sistema de registro propio; el acceso dependerá 100% de plataformas de terceros.

---

## 👥 3. User Stories / Requerimientos
Las funcionalidades principales que el producto debe cumplir para resolver el problema del usuario:

* **Requerimiento de Acceso:** Como usuario, quiero iniciar sesión utilizando mi cuenta de Spotify para acceder rápidamente sin crear nuevas credenciales.
* **Requerimiento de Perfilado:** Como usuario, quiero que la plataforma extraiga automáticamente mi top de artistas más escuchados para no tener que ingresarlos a mano.
* **Requerimiento de Contexto:** Como usuario, quiero que la aplicación detecte mi país o ciudad de forma automática para solo mostrarme eventos que me queden cerca.
* **Requerimiento de Motor de Eventos:** Como usuario, quiero ver un *feed* de conciertos próximos de mis artistas favoritos y de bandas similares, para decidir a cuál asistir.
* **Requerimiento de Conversión:** Como usuario, quiero poder dar clic en un evento y ser redirigido directamente a la página oficial de compra para adquirir mis boletos de forma segura.

---

## 📈 4. Métricas de Éxito
¿Cómo sabremos que el producto funciona y está terminado?

1. **Tasa de Autorización:** Lograr que los usuarios completen exitosamente el flujo de OAuth 2.0 de Spotify y se extraiga su Top de Artistas sin errores.
2. **Match Rate (Tasa de coincidencia):** Porcentaje de sesiones donde el sistema logra encontrar al menos un (1) evento en vivo cercano basado en los gustos del usuario.
3. **Click-Through Rate (CTR) de Compra:** Medir cuántos usuarios hacen clic en el botón de "Comprar Boletos" que los redirige hacia el sitio oficial de Ticketmaster.

---

## ⚠️ 5. Restricciones y Supuestos

* **Dependencias de Terceros:** El núcleo del producto depende absolutamente de que las APIs de Spotify, Ticketmaster, IP-API y Last.fm estén en línea y operativas. Si Ticketmaster se cae, Gigmatch no podrá mostrar eventos.
* **Límites de Uso (Rate Limits):** Estamos restringidos por las cuotas de peticiones de las capas gratuitas (ej. 45 peticiones por minuto para la geolocalización o límites diarios de Ticketmaster). El sistema deberá contemplar esta limitación en su diseño final.
* **Seguridad de Sesión:** Los tokens de acceso de Spotify expiran en 1 hora, restringiendo el tiempo de sesión continua del usuario.
* **Supuestos del Usuario:** Asumimos que el usuario objetivo cuenta con una cuenta activa de Spotify y tiene un historial de reproducción lo suficientemente amplio (*medium_term*) para que la plataforma pueda generar recomendaciones útiles.