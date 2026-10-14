# 📐 Guía de Estilo de Backend (Python / FastAPI) — GigMatch

Esta guía establece las normas, convenciones y buenas prácticas de desarrollo para el backend de **GigMatch**. Su objetivo es garantizar que todo el equipo escriba código homogéneo, legible, seguro, testeable y mantenible.

---

## 1. Principios Generales

1. **Cumplimiento de PEP 8**: Todo el código debe adherirse al estándar de estilo oficial de Python ([PEP 8](https://peps.python.org/pep-0008/)).
2. **Tipado Estricto (Type Hints)**: Todas las funciones, métodos y parámetros deben tener anotaciones de tipo explícitas (`type hints`).
3. **Asincronía Consistente**: Las operaciones de I/O (consultas a base de datos con SQLAlchemy, peticiones HTTP con `httpx`, lectura de archivos) deben ser asíncronas (`async` / `await`).
4. **Prohibido `print()` en producción**: Todo registro de eventos y errores debe usar el módulo `logging`.
5. **Separación de Responsabilidades**: Las rutas (`api/`) no deben contener lógica de negocio pesada ni queries SQL complejas; eso pertenece a `services/`.

---

## 2. Convenciones de Nomenclatura (Naming Conventions)

Para evitar mezclas de estilos, adoptamos la siguiente regla uniforme:

| Elemento | Convención | Ejemplo | Notas |
| :--- | :--- | :--- | :--- |
| **Archivos y Módulos** | `snake_case.py` | `auth_service.py`, `crypto_utils.py` | Todo en minúsculas con guiones bajos. |
| **Directorios / Paquetes** | `snake_case` | `api`, `core`, `services`, `utils` | Nombres cortos y en minúsculas. |
| **Clases** | `PascalCase` | `AuthService`, `Usuario`, `TokenOut` | Sin guiones bajos, primera letra de cada palabra en mayúscula. |
| **Funciones y Métodos** | `snake_case` | `get_spotify_login_url()`, `verify_token()` | Iniciar preferentemente con verbos (`get_`, `create_`, `update_`, `delete_`, `validate_`). |
| **Variables y Parámetros** | `snake_case` | `access_token`, `spotify_id`, `expires_at` | **Evitar** concatenaciones como `accesstoken` o `idspotify`. |
| **Constantes** | `UPPER_SNAKE_CASE` | `SPOTIFY_CLIENT_ID`, `TOKEN_EXPIRATION_SECONDS` | Definidas a nivel de módulo o en configuración. |
| **Rutas de Endpoints (URLs)**| `kebab-case` | `/api/auth/login`, `/api/conciertos/top-matches` | En minúsculas con guiones medios para palabras compuestas. |
| **Modelos de Pydantic (DTO)**| `PascalCase` + Sufijo | `UsuarioBase`, `UsuarioCreate`, `UsuarioResponse` | Indicar claramente el rol del esquema. |
| **Modelos de SQLAlchemy** | `PascalCase` | `Usuario`, `Token`, `Concierto` | Representan la entidad en la base de datos. |
| **Columnas de BD (SQLAlchemy)**| `snake_case` | `id_spotify`, `access_token`, `expires_at` | Mapeadas 1:1 con nombres en minúsculas de PostgreSQL. |

---

## 3. Arquitectura y Capas del Backend

El proyecto sigue una arquitectura en capas modular:

```text
backend/
├── api/          # Capa de presentación (Routers, Endpoints, Dependencias)
├── core/         # Configuración central, conexión a BD, modelos ORM y esquemas DTO
│   ├── config.py    # Variables de entorno y configuración centralizada (Pydantic BaseSettings)
│   ├── database.py  # Engine de SQLAlchemy y sesión asíncrona (get_db)
│   ├── models.py    # Modelos ORM (SQLAlchemy)
│   └── schemas.py   # Esquemas de validación y respuesta (Pydantic)
├── db/           # Scripts DDL/DML, migraciones (Alembic) y SQL inicial
├── services/     # Capa de negocio (Integración Spotify, lógica de matches, persistencia)
├── utils/        # Funciones auxiliares puras y reutilizables (criptografía, helpers)
└── main.py       # Punto de entrada de la aplicación FastAPI
```

### Responsabilidades por Capa:

1. **`api/` (Routers)**:
   - Valida datos de entrada (vía esquemas Pydantic y `Depends`).
   - Llama al servicio correspondiente.
   - Retorna la respuesta HTTP con el código adecuado (`status_code`).
   - Lanza `HTTPException` cuando corresponda.
   - 🚫 **Nunca debe realizar consultas SQL directas ni interactuar directamente con librerías externas.**

2. **`services/` (Lógica de Negocio)**:
   - Contiene la lógica del dominio, cálculos y orquestación.
   - Consume APIs externas (Spotify, Ticketmaster) usando `httpx.AsyncClient`.
   - Realiza consultas y persistencia en base de datos a través de SQLAlchemy.
   - Métodos estructurados como funciones o clases con métodos `@staticmethod` / inyección de sesión `db: AsyncSession`.

3. **`core/`**:
   - `models.py`: Solo define la estructura de tablas y relaciones de BD.
   - `schemas.py`: Define contratos de entrada/salida (DTOs).
   - `database.py`: Define el ciclo de vida de la sesión `get_db`. **No duplicar `get_db` en `main.py`**.
   - `config.py`: Centraliza variables de entorno para evitar llamadas sueltas a `os.getenv()`.

---

## 4. Tipado Estricto (Type Annotations)

Todas las funciones deben tener tipado de argumentos y tipo de retorno explícito.

### ✅ Correcto:
```python
from sqlalchemy.ext.asyncio import AsyncSession
from core.models import Usuario

async def get_user_by_spotify_id(db: AsyncSession, spotify_id: str) -> Usuario | None:
    result = await db.execute(select(Usuario).where(Usuario.id_spotify == spotify_id))
    return result.scalars().first()
```

### ❌ Incorrecto:
```python
async def get_user(db, spotify_id):  # Falta tipado de argumentos y retorno
    result = await db.execute(...)
    return result.scalars().first()
```

---

## 5. Manejo de Errores y Excepciones

### 1. Usar `HTTPException` con códigos semánticos
No retornar diccionarios con `"error": str(e)` y código HTTP 200. Usa las excepciones nativas de FastAPI:

```python
from fastapi import HTTPException, status

# Recurso no encontrado
raise HTTPException(
    status_code=status.HTTP_404_NOT_FOUND,
    detail="Usuario no encontrado"
)

# Error de autenticación
raise HTTPException(
    status_code=status.HTTP_401_UNAUTHORIZED,
    detail="Token de acceso inválido o expirado"
)

# Error de validación de negocio
raise HTTPException(
    status_code=status.HTTP_400_BAD_REQUEST,
    detail="El código de autorización de Spotify no es válido"
)
```

### 2. Prohibido capturar excepciones genéricas silenciosamente
```python
# ❌ INCORRECTO: Oculta el origen real del fallo
try:
    ...
except Exception as e:
    return {"error": str(e)}

# ✅ CORRECTO: Capturar errores específicos o loguear con traceback antes de relanzar
import logging
logger = logging.getLogger(__name__)

try:
    ...
except httpx.HTTPStatusError as e:
    logger.error("Fallo al consultar la API de Spotify: %s", e.response.text)
    raise HTTPException(
        status_code=status.HTTP_502_BAD_GATEWAY,
        detail="Error de comunicación con el servicio externo de Spotify"
    )
```

---

## 6. Sistema de Logging (Prohibido `print()`)

Configurar y usar siempre el módulo `logging`:

```python
import logging

logger = logging.getLogger(__name__)

# Niveles de Log:
logger.debug("Detalle técnico solo útil durante depuración: %s", debug_data)
logger.info("Operación exitosa: Usuario %s inició sesión", spotify_id)
logger.warning("Advertencia: Token próximo a expirar para %s", spotify_id)
logger.error("Error al procesar callback de Spotify: %s", error_msg, exc_info=True)
```

> **Seguridad**: NUNCA loguear credenciales, access tokens descifrados, refresh tokens o contraseñas.

---

## 7. Modelos de SQLAlchemy y Esquemas de Pydantic

### 1. SQLAlchemy (Modelos ORM)
- Nombres de campos en `snake_case`.
- Especificar siempre `nullable=False` o `nullable=True` explícitamente.
- Relaciones con nombres descriptivos y cascades definidos.

```python
# core/models.py
from sqlalchemy import Column, String, Text, DateTime, ForeignKey
from sqlalchemy.orm import relationship
from core.database import Base

class Usuario(Base):
    __tablename__ = "usuario"

    id_spotify = Column(String(100), primary_key=True, nullable=False)
    nombre = Column(String(100), nullable=False)

    token = relationship("Token", back_populates="usuario", uselist=False, cascade="all, delete-orphan")


class Token(Base):
    __tablename__ = "token"

    id_spotify = Column(
        String(100), 
        ForeignKey("usuario.id_spotify", ondelete="CASCADE", onupdate="CASCADE"), 
        primary_key=True, 
        nullable=False
    )
    access_token = Column(Text, nullable=False)
    refresh_token = Column(Text, nullable=False)
    expires_at = Column(DateTime, nullable=False)

    usuario = relationship("Usuario", back_populates="token")
```

### 2. Pydantic (DTOs y Schemas)
- Para mantener la compatibilidad con el frontend en `camelCase` sin romper la convención `snake_case` de Python, usar aliases de Pydantic v2:

```python
# core/schemas.py
from datetime import datetime
from pydantic import BaseModel, ConfigDict, Field

class TokenBase(BaseModel):
    access_token: str = Field(..., serialization_alias="accessToken")
    refresh_token: str = Field(..., serialization_alias="refreshToken")
    expires_at: datetime = Field(..., serialization_alias="expiresAt")

class UsuarioBase(BaseModel):
    id_spotify: str = Field(..., serialization_alias="idSpotify")
    nombre: str

class UsuarioResponse(UsuarioBase):
    model_config = ConfigDict(from_attributes=True, populate_by_name=True)
```

---

## 8. Documentación de Código (Docstrings)

Seguir el estilo **Google Style Docstrings** en funciones y métodos de servicios:

```python
async def process_spotify_callback(code: str, db: AsyncSession) -> dict[str, str]:
    """Intercambia el código de autorización de Spotify por tokens y los almacena cifrados.

    Args:
        code: Código de autorización devuelto por Spotify OAuth.
        db: Sesión asíncrona de base de datos activa.

    Returns:
        Diccionario con el resultado de la operación y el nombre del usuario.

    Raises:
        HTTPException: Si el código es inválido o Spotify rechaza la solicitud.
    """
```

---

## 9. Checklist de Revisión para Pull Requests (PR)

Antes de solicitar un *code review*, verifica que tu código cumpla:

- [ ] Todas las funciones nuevas tienen `type hints` de parámetros y retornos.
- [ ] No existen llamadas a `print()`, se utilizó `logger`.
- [ ] No hay secretos ni URLs hardcodeadas (se leen desde variables de entorno).
- [ ] No hay código SQL directo en los routers (`api/`).
- [ ] Las operaciones con base de datos usan `await` y liberan recursos correctamente.
- [ ] Las respuestas de error utilizan `HTTPException` con status codes adecuados (4xx, 5xx).
