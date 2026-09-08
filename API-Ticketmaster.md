# Integración API: Discovery API Ticketmaster
Esta página documenta los hallazgos técnicos para usar Discovery API como el motor de busqueda de eventos en Gigmatch.

## Endpoints generales
url raiz que deberan llevar todos los endpoints al inicio: https://app.ticketmaster.com/discovery/v2/

Para obtener todos los eventos de un pais utilizaremos (codigo para mexico -> MX): events.json?countryCode=[CodigoPais]&apikey=[KEY]

Para obtener los conciertos: events.json?classificationName=Music&apikey=[KEY]

Para obtener los festivales: events.json?classificationName=Festival&apikey=[KEY]

Para obtener eventos dependiendo del genero: classifications/genres/{id}.json?apikey=[KEY]

Para obtener eventos de un artista especifico: events.json?attractionId=[IdArtista]&countryCode=[CodigoPais]&apikey=[KEY]

o si se decide usar una keyword: events.json?countryCode=[CodigoPais]&keyword=[cadena]&apikey=[KEY]

_Los endpoints descritos anteriormente son generales, se delimitaran aun mas agregandoles parametros extra._

## Limitaciones

- 5000 llamadas por día
- 5 peticiones por segundo
- Si el limite se excede la API devolvera el código de estado HTTP 429

## Autenticación
Tipo: API Key simple.

Seguridad: NO requiere que el usuario inicie sesión. La api_key se debe almacenar de forma segura en las variables de entorno (.env) del proyecto y nunca subirse en el código.

## Hallazgos y Reglas de Negocio
La API no solo comparte informacion de ticketmaster, tambien da información de TicketWeb, Universe, FrontGate, Ticketmaster Resale.

Ademas de regresar la informacion sobre los eventos, devuelve imagenes de los eventos e informacion relacionada.

si se desea consultar mas acerca la API: [API Discovery](https://docs.google.com/document/d/19Uh1UbpygOwRTqmCOvC4zRtLDjvbRFLsiPrRtz6jfos/edit?tab=t.ialxhvwp8hgk)