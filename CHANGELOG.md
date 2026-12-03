# Historial de cambios

Los cambios se agrupan por versión y fecha de desarrollo en el repositorio. La versión corresponde a la etiqueta de las imágenes publicadas en Docker Hub (`samidxx/api-tienda` y `samidxx/web-tienda`) y al campo `version` que devuelve `GET /api/health`.

## Versión 3.0 — 2026-12-03

Proyecto final del curso (ruta B): la Tienda SENA v2 se personalizó como **TecnoStore Samuel** y se desplegó completa con Docker Compose.

### Cambios incluidos

- **Personalización de la tienda:** Se definió `TIENDA_NOMBRE=TecnoStore Samuel` en el `.env`, se cambió el texto de la página en `frontend/src/App.jsx` (accesorios tecnológicos para estudiantes y gamers, autor y ficha) y se subió la versión de la API a `3.0` en `backend/server.js`.
- **Productos propios:** Se registraron desde la página cinco productos propios (teclado mecánico RGB, mouse inalámbrico ergonómico, audífonos gamer con micrófono, memoria USB 64 GB y base refrigerante para portátil), además de los tres productos iniciales.
- **Cuarto servicio Adminer:** Se agregó `adminer:4.8.1` en el puerto `8081`, apuntando al servidor `db` y esperando a que MySQL esté `healthy`.
- **Orquestación con Compose:** `compose.yaml` define `frontend` (`8080 → 80`), `backend` (`3000 → 3000`), `db` (`mysql:8.4`, sin puerto publicado, volumen con nombre `datos` y `healthcheck` con `mysqladmin ping`) y `adminer`, todos con `restart: unless-stopped`.
- **Configuración separada del código:** Se creó `.env` con los valores reales (excluido por `.gitignore`) y `.env.example` con los mismos nombres y valores de ejemplo.
- **Publicación de imágenes:** Se construyeron y publicaron `samidxx/api-tienda:3.0` y `samidxx/web-tienda:3.0`.
- **Documentación del repositorio:** Se adaptaron `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `docs/COMMITS.md` y `docs/TESTING.md` al proyecto TecnoStore Samuel.

## Versión 2.1 — 2026-12-03

Versión heredada de la Tienda SENA v2 usada para practicar la actualización y el rollback en un servidor simulado.

### Cambios incluidos

- **Nueva versión de la API:** Se cambió la versión de `backend/server.js` a `2.1` y se publicó `samidxx/api-tienda:2.1`.
- **Actualización sin afectar los demás servicios:** Al cambiar la etiqueta en `compose.prod.yaml` y ejecutar `docker compose up -d`, Compose recreó solo la API.
- **Rollback:** Se volvió a `api-tienda:2.0` cambiando la etiqueta y repitiendo `docker compose up -d`, sin perder los productos guardados.

## Versión 2.0 — 2026-12-03

Versión base de la Tienda SENA v2 llevada a Docker Compose.

### Cambios incluidos

- **De `docker run` a Compose:** Se reemplazaron los comandos manuales por un `compose.yaml` con los servicios `web`, `api` y `db`, la red del proyecto creada por Compose y el volumen con nombre `datos`.
- **Orden de arranque:** Se agregó `depends_on` con `condition: service_healthy` y el `healthcheck` de MySQL para que la API arranque cuando la base de datos ya responde.
- **Variables de entorno:** Se movieron las credenciales y el nombre de la tienda a `.env` y se usó `${DB_PASSWORD}` en el `compose.yaml`.
- **Imágenes publicadas:** Se publicaron `samidxx/api-tienda:2.0` y `samidxx/web-tienda:2.0` para desplegar sin construir.
