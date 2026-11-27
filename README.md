# catalogo-service

Servicio de catálogo y sincronización del proyecto integrador 2026. Guarda la copia local del catálogo de profesionales que publica la cátedra y responde las búsquedas con esos datos.

Es uno de los tres repositorios de la entrega, junto con `turnos-service` y `app-kmp`. Los requisitos, la arquitectura, los contratos y las decisiones (ADR) están en el repositorio [`docs`](https://github.com/Martin-Salvatore-ProgII/docs).

## Estado

Listado de categorías de profesionales (`GET /api/professional-categories`), búsqueda de profesionales por categoría, nombre, estado habilitado y disponibilidad de agenda, paginada (`GET /api/professionals`), agenda vigente de un profesional (`GET /api/professionals/{id}/agenda`), y estado de sincronización (`GET /api/catalog/sync-status`), con la seguridad activa: todo pedido exige un JWT de usuario válido emitido por `turnos-service`, salvo `/actuator/health`. Al arrancar obtiene de la cátedra la configuración de la integración y, si la base está vacía, carga el catálogo completo desde el snapshot de la cátedra. Después se mantiene al día: cada aviso `CatalogUpdated` de Kafka, el arranque y un chequeo periódico comparan la versión local con las de Redis y aplican las versiones pendientes una por una, o reconstruyen la copia desde el snapshot si falta historial (`docs/arq/sincronizacion.md`). Mientras no haya versión local, las categorías, la búsqueda y la agenda responden `503 CATALOG_NOT_READY`.

## Requisitos

- **Docker** con Docker Compose. Alcanza para levantar el servicio y para correr las pruebas.
- **Acceso a la red de la cátedra**, para levantar el servicio: al arrancar le pide la configuración de la integración, y sin respuesta no arranca. Las pruebas no lo necesitan.
- **Java 25**, solo para compilar o correr las pruebas fuera de Docker. Gradle no hace falta instalarlo: se usa el wrapper (`./gradlew`).

## Configuración

La configuración sale de variables de entorno. Para Docker Compose se leen de un archivo `.env`, que no se commitea:

```
cp .env.example .env
```

| Variable | Para qué | Valor de ejemplo |
| --- | --- | --- |
| `DB_NAME` | Nombre de la base del catálogo | `catalogo` |
| `DB_USER` | Usuario de la base | `catalogo` |
| `DB_PASSWORD` | Clave de la base. Cambiarla | `cambiar-esta-clave` |
| `CATALOGO_PORT` | Puerto del servicio en la máquina | `8081` |
| `CATALOGO_DB_PORT` | Puerto de PostgreSQL en la máquina | `5433` |
| `CATEDRA_API_URL` | URL base de la API de la cátedra | La que indica la cátedra |
| `CATEDRA_TECHNICAL_TOKEN` | JWT técnico de la cuenta del proyecto ante la cátedra. Es un secreto | El `id_token` del registro de la cuenta técnica |

El servicio recibe la conexión en `DB_URL`, `DB_USER` y `DB_PASSWORD`. Con Docker Compose, `DB_URL` se arma sola a partir de `DB_NAME`. No hay valores por defecto: si falta alguna, el servicio no arranca.

### Integración con la cátedra

En el `.env` van solo la URL base y el JWT técnico. Redis, Kafka y sus topics no se configuran: al arrancar, el servicio los pide con `GET /api/student/integration` y los guarda solo en memoria (ADR-0005). Si la cátedra no responde (con un reintento), rechaza el JWT o la integración no está `PROVISIONED`, el servicio no arranca y lo informa en el log, sin mostrar valores.

Los timeouts hacia la cátedra tienen un valor inicial de 2 segundos para conectar y 5 para la respuesta (ADR-0029). Se pueden cambiar con `CATALOGO_CATEDRA_CONNECT_TIMEOUT` y `CATALOGO_CATEDRA_READ_TIMEOUT` (por ejemplo, `3s`).

El chequeo periódico de sincronización corre cada 5 minutos (ADR-0006). Se cambia con `CATALOGO_SYNC_CHECK_INTERVAL` (por ejemplo, `1m`). En el mismo momento se purgan los `eventId` de avisos procesados de más de 7 días (ADR-0008); se cambia con `CATALOGO_SYNC_PROCESSED_EVENT_RETENTION`.

### Clave pública del JWT de usuario

Este servicio no emite tokens: valida los que emite `turnos-service`, con la clave pública de su par RSA. La lee de `secrets/jwt-public.pem`. La carpeta `secrets/` no se commitea.

La clave pública se exporta de la clave privada de turnos, que tiene que existir antes (su README explica cómo generarla):

```
mkdir -p secrets
openssl pkey -in ../turnos-service/secrets/jwt-private.pem -pubout -out secrets/jwt-public.pem
```

Docker Compose monta esa carpeta en el contenedor en solo lectura. Sin ese archivo, el servicio no arranca. Si se cambia la clave de turnos, hay que volver a exportar la pública.

### HTTPS

En Docker Compose el servicio expone su API solo por HTTPS, en el mismo puerto (ADR-0035), con un certificado autofirmado que comparte con turnos. Ese certificado lo genera el script `generar-certificado.sh` del repo de turnos, que deja `tls.crt` y `tls.key` en `secrets/` de los dos repos, fuera de Git. Para levantar solo el catálogo, hace falta haberlo corrido antes:

```
../turnos-service/generar-certificado.sh
```

HTTPS se activa con el perfil `tls`, que el Compose prende siempre. Sin el perfil (las pruebas y `./gradlew bootTestRun`) el servicio queda en HTTP. Turnos llama al catálogo por HTTPS, confiando en ese certificado.

## Arranque

```
docker compose up --build
```

Construye la imagen del servicio y levanta dos contenedores: `catalogo-db` (PostgreSQL 18, con su propio volumen) y `catalogo-service`, que espera a que la base esté lista.

Para verificar que está en pie:

```
curl --cacert secrets/tls.crt https://localhost:8081/actuator/health
```

Tiene que responder `{"status":"UP"}` (con el detalle de los grupos de salud).

Para detenerlo:

```
docker compose down
```

Agregando `-v` se borra también el volumen con los datos de la base.

### Swagger UI

Para ver y probar los endpoints desde el navegador (ADR-0083). Está apagado por defecto: se prende con `SWAGGER_ENABLED=true` en el `.env`, o solo para una vez con

```
SWAGGER_ENABLED=true docker compose up --build
```

y queda en `https://localhost:8081/swagger-ui.html` (el navegador pide aceptar el certificado autofirmado la primera vez). La página es pública, pero las operaciones siguen exigiendo el JWT de usuario: se carga con el botón **Authorize**. Los tokens los emite turnos: primero hay que iniciar sesión en su Swagger (`https://localhost:8080/swagger-ui.html`, `POST /api/authenticate`) y pegar acá el `id_token`.

### Sin Docker Compose

Para probar el servicio a mano sin configurar nada, con una base descartable y una cátedra simulada (no hace falta la red de la cátedra):

```
./gradlew bootTestRun
```

Necesita Docker en ejecución; los datos se pierden al detenerlo.

## Pruebas

```
./gradlew test
```

Las pruebas usan PostgreSQL real y una cátedra simulada con WireMock, las dos en contenedores de Testcontainers, así que **Docker tiene que estar corriendo**. Ninguna prueba habla con la cátedra real. No hay que levantar nada a mano ni definir variables. El detalle de qué prueba cada cosa está en [`src/test/README.md`](src/test/README.md).

Las mismas pruebas corren en GitHub Actions en cada pull request hacia `develop` o `main` (`.github/workflows/ci.yml`).

## Estructura

El código sigue la arquitectura hexagonal de la cátedra: un paquete por feature con las capas `domain`, `application` e `infrastructure`, y un paquete `shared` para lo transversal. Cada paquete tiene un `package-info.java` que explica qué va ahí. La regla de dependencias entre capas, y que una feature solo use el `domain` de otra (ADR-0062), las verifica `ArchitectureTest`.

```
com.example.catalogo
├── category/      feature de categorías de profesionales
├── professional/  feature de profesionales y sus horarios semanales
├── sync/          feature de sincronización con la cátedra (por ahora, su estado)
└── shared/        configuración (cliente e integración de la cátedra, seguridad) y manejo de errores comunes
```

### Piezas de `shared` y quién las usa

Lo que sirve a más de una feature se lleva a `shared` en cuanto aparece el segundo uso (ADR-0063).

| Pieza | Qué hace | La usan |
| --- | --- | --- |
| `config/CatedraRestClientConfig` | Cliente HTTP de la cátedra, con el JWT técnico y los timeouts | Integración al arrancar, `sync` (snapshot) |
| `rest/CatedraReadExecutor` | Lectura a la cátedra con un reintento (ADR-0029) y mensajes de falla sin su dirección | Integración al arrancar, `sync` (snapshot) |
| `rest/NoRetryRequestFactory` | La conexión HTTP del cliente de la cátedra: timeouts configurados y sin reintentos propios (ADR-0029) | `CatedraRestClientConfig` |
| `config/CatedraIntegrationConfig` | Pide la integración al arrancar; sin ella, el servicio no arranca (ADR-0005) | `RedisConfig`, `KafkaConfig` |
| `config/RedisConfig` | Conexión de solo lectura al Redis de la cátedra, armada con la integración, con los timeouts de la cátedra y sin encolar comandos si la conexión cae | `sync` (lectura de versiones, cambios y entidades) |
| `config/KafkaConfig` | Consumidor del Kafka de la cátedra, armado con la integración: texto crudo, ack manual, sin commit automático | `sync` (aviso `CatalogUpdated`) |
| `config/JwtConfig`, `config/SecurityConfig` | Validación del JWT de usuario y reglas de acceso | Todos los endpoints |
| `web/advice/GlobalExceptionHandler` | Errores `problem+json` | Todos los endpoints |
| `web/catalog/RequiresCatalogReady` | Marca un endpoint que responde con la copia local: sin versión local, 503 `CATALOG_NOT_READY`. La hace cumplir `sync` | `category`, `professional` (búsqueda y agenda) |
| `config/ClockConfig` | La hora como `Clock` inyectado, para poder fijarla en las pruebas | `sync` |
| `config/SchedulingConfig` | Habilita los disparadores por tiempo (`@Scheduled`) | `sync` (chequeo periódico) |
| `config/AvailabilityConfig` | Pasa al dominio el horizonte de fechas configurable (ADR-0065, RNF-09) | `professional` (filtro de disponibilidad) |
| `config/PaginationConfig`, `web/pagination/*` | La convención de las listas paginadas del contrato: tamaño por defecto y máximo configurables (RNF-09), `X-Total-Count` y `Link` | `professional` (búsqueda) |
