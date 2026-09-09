### IP-API (`http://ip-api.com/json/`)

API REST de geolocalización por dirección IP para determinar la ubicación del usuario y consultar eventos cercanos en Ticketmaster.

---

### 📌 Endpoint y Uso

* **URL Base:** `GET http://ip-api.com/json/{ip}` *(Si se omite `{ip}`, toma la IP de la solicitud)*.
* **Filtro de campos:**  
  `GET http://ip-api.com/json/{ip}?fields=status,message,countryCode,city,lat,lon`  
  Permite solicitar únicamente los atributos requeridos para reducir latencia y consumo de datos.

---

### Datos de Respuesta Utiles

| Campo | Tipo | Descripción | Uso en la App |
| :--- | :--- | :--- | :--- |
| **`countryCode`** | `string` | Código de país en formato ISO 3166-1 alpha-2 (ej. `"CA"`, `"MX"`). | Parámetro `countryCode` en Ticketmaster. |
| **`city`** | `string` | Nombre de la ciudad (ej. `"Montreal"`). | Indicador en la interfaz ("Buscando en Montreal"). |
| **`lat`** | `float` | Latitud geográfica (ej. `45.6085`). | Coordenada para parámetro `latlong` en Ticketmaster. |
| **`lon`** | `float` | Longitud geográfica (ej. `-73.5493`). | Coordenada para parámetro `latlong` en Ticketmaster. |
| **`status`** | `string` | Estado de la solicitud (`"success"` o `"fail"`). | Control de flujo en backend. |

---

### Consideraciones de Integración y Límites

* **Límite de solicitudes:** Máximo **45 peticiones por minuto** por IP pública (HTTP `429 Too Many Requests`).

---

### ⚠️ Manejo de Errores Comunes

| Código | Condición | Acción recomendada |
| :--- | :--- | :--- |
| **`200 OK`** (`status: "fail"`) | IP privada, reservada o mal formada. | Desplegar el selector manual de país/ciudad. |
| **`429 Too Many Requests`** | Superado el límite de 45 req/min. | Aplicar caché (Redis/memoria) o fallback manual. |