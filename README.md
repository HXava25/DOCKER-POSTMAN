# Docker, Postman y Django: Product Service

API REST de productos con Django REST Framework y PostgreSQL 15. La aplicación y
la base de datos se ejecutan en servicios separados; PostgreSQL solo está
conectado a la red interna de Docker y sus datos persisten en un volumen.

## Requisitos

- Docker Desktop con Docker Compose v2.
- Postman para probar los endpoints (opcional).
- Git (opcional, para versionar el proyecto).

## Configuración y despliegue local

Este README está en la raíz del repositorio. En PowerShell, entra primero en
la carpeta del proyecto:

```powershell
Set-Location .\product_service
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Edita `.env` y sustituye tanto `DJANGO_SECRET_KEY` como
`POSTGRES_PASSWORD` por valores aleatorios propios. `.env` está excluido por
`.gitignore` y `.dockerignore`; no lo subas al repositorio.

Construye las imágenes e inicia PostgreSQL, la migración única y la API:

```powershell
docker compose up --build
```

Compose espera a que PostgreSQL esté saludable, ejecuta `migrate` como servicio
de una sola ejecución y después inicia Gunicorn. La API queda disponible en
`localhost:8000`:

```powershell
docker compose ps
curl.exe http://localhost:8000/health/
curl.exe http://localhost:8000/api/products/
```

La respuesta saludable debe ser `200` con
`{"status":"ok","database":"connected"}`. El listado de productos inicialmente
devuelve `[]`.

## Endpoints

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/health/` | Comprueba que Django puede consultar PostgreSQL |
| GET | `/api/products/` | Lista productos |
| POST | `/api/products/` | Crea un producto |
| GET | `/api/products/{id}/` | Consulta un producto |
| PUT/PATCH | `/api/products/{id}/` | Actualiza un producto |
| DELETE | `/api/products/{id}/` | Elimina un producto |

Ejemplo para crear un producto:

```json
{
  "name": "Teclado",
  "price": "49.99",
  "stock": 12,
  "category": "Accesorios"
}
```

## Pruebas con Postman

Inicia los servicios desde esta carpeta y confirma que `web` y `db` estén
saludables:

```powershell
docker compose up --build -d
docker compose ps
```

En Postman, crea una petición, selecciona el método y usa estas URL:

| Prueba | Método y URL | Resultado esperado |
| --- | --- | --- |
| Salud de la API | `GET http://localhost:8000/health/` | `200` y `{"status":"ok","database":"connected"}` |
| Listar productos | `GET http://localhost:8000/api/products/` | `200` y una lista JSON; inicialmente `[]` |
| Crear producto | `POST http://localhost:8000/api/products/` | `201` y el producto creado con su `id` |
| Consultar producto | `GET http://localhost:8000/api/products/{id}/` | `200` y el producto |
| Actualizar producto | `PATCH http://localhost:8000/api/products/{id}/` | `200` y el producto actualizado |
| Eliminar producto | `DELETE http://localhost:8000/api/products/{id}/` | `204` |

Para crear un producto, abre **Body → raw → JSON** y envía:

```json
{
  "name": "Teclado",
  "price": "49.99",
  "stock": 12,
  "category": "Accesorios"
}
```

Copia el `id` de la respuesta del POST para las peticiones individuales.
Postman muestra el código HTTP y el cuerpo de respuesta en el panel inferior
después de pulsar **Send**.

Para comprobar el `503`, detén temporalmente la base de datos, vuelve a enviar
el GET de salud y luego inicia la base otra vez:

```powershell
docker compose stop db
# En Postman: GET http://localhost:8000/health/ → 503
docker compose start db
docker compose ps
```

Espera a que `db` aparezca como `healthy`; después repite el GET y debe
responder `200`. Captura en Postman el método, la URL, el estado HTTP y el JSON
de respuesta. No incluyas el archivo `.env` ni sus valores en las capturas.

## Observabilidad

Usa una segunda terminal de PowerShell, en la carpeta del proyecto, para ver
los contenedores, el consumo y los logs del servidor:

```powershell
docker compose ps
docker stats --no-stream
docker compose logs --tail=100 web
docker compose logs --tail=100 db
```

`web` muestra los accesos HTTP de Gunicorn y los errores de Django; `db`
muestra el inicio y los mensajes de PostgreSQL. Para seguir logs en vivo,
abre una terminal por servicio y ejecuta `docker compose logs -f web` o
`docker compose logs -f db`. Para ver el consumo en vivo, ejecuta
`docker stats`. Pulsa `Ctrl+C` para salir sin detener los contenedores.

El puerto fijo `localhost:8000` permite probar la API desde Postman. Con esta
publicación solo se puede ejecutar una réplica web a la vez; para escalarla se
necesita configurar puertos distintos o un proxy inverso. La base de datos no
publica ningún puerto al host. Para apagar los servicios sin borrar los datos:

```powershell
docker compose down
```

Para borrar también los datos persistidos (acción irreversible):

```powershell
docker compose down --volumes
```

## Arquitectura

```mermaid
flowchart LR
    client["Postman / curl<br/>localhost:8000"] -->|"HTTP :8000"| web["web<br/>Django REST + Gunicorn"]
    web -->|"SQL :5432"| db[("PostgreSQL 15")]
    migrate["migrate<br/>ejecución única"] -->|"aplica migraciones"| db
    db --> volume[("postgres_data<br/>volumen persistente")]
    web -.->|"conectada"| frontend["frontend<br/>red bridge"]
    web -.->|"conectada"| backend["backend<br/>red interna"]
    migrate -.->|"conectado"| backend
    db -.->|"conectado"| backend
```

`web` usa `frontend` para publicar la API solo en el host local y `backend`
para hablar con PostgreSQL. La base de datos y el servicio de migraciones solo
usan `backend`; la base de datos no publica un puerto al host.

## Flujo de una petición

Este diagrama muestra qué ocurre al comprobar `/health/`. Para los endpoints
de productos, Django REST Framework también valida y serializa los datos antes
de devolverlos como JSON.

```mermaid
sequenceDiagram
    actor Cliente as Postman / curl
    participant Web as Gunicorn + Django
    participant DB as PostgreSQL
    Cliente->>Web: GET /health/
    Web->>DB: SELECT 1
    alt Base de datos disponible
        DB-->>Web: Resultado 1
        Web-->>Cliente: 200 JSON status ok
    else Base de datos no disponible
        DB--xWeb: Error de conexión
        Web-->>Cliente: 503 JSON status unhealthy
    end
```

La imagen Docker tiene etapas builder/runtime, instala dependencias desde
`requirements.txt` antes de copiar el código, ejecuta como usuario no-root y
usa Gunicorn en vez del servidor de desarrollo. Las variables sensibles se
cargan desde `.env`; `.env.example` contiene solo valores de muestra.

## Decisiones técnicas y limitaciones

- PostgreSQL se usa también en desarrollo local para evitar divergencias de
  configuración; no se usa `db.sqlite3`.
- El endpoint de salud responde `503` si la consulta `SELECT 1` a la base falla.
- Las migraciones se ejecutan como un servicio separado para evitar que las
  réplicas de Gunicorn intenten migrar simultáneamente al escalar.
- PostgreSQL solo se conecta a la red `backend`, que es interna. `web` se
  conecta también a `frontend` para que Docker Desktop pueda publicar la API
  en localhost; la base de datos no publica puertos al host.
- No se configura TLS ni autenticación de negocio; no expongas este ejemplo
  directamente a Internet sin añadir controles adecuados.

## Evidencias para la práctica

Captura los resultados de `docker compose ps`, la respuesta JSON de
`/health/`, la prueba de `/api/products/` en Postman/Insomnia, `docker stats` y
`docker compose logs web`. Esta configuración publica `web` en el puerto fijo
`8000`, por lo que no admite `docker compose up --scale web=2` sin añadir un
proxy inverso o cambiar la publicación de puertos.
