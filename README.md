# TecnoStore Samuel

Tienda de accesorios tecnológicos para estudiantes y gamers, basada en la Tienda SENA v2 y desplegada con Docker Compose. Tiene cuatro servicios:

- **frontend**: página web hecha con React + Vite y servida con Nginx.
- **backend**: API REST en Node.js 20 + Express que guarda los productos en MySQL.
- **db**: base de datos MySQL 8.4 con un volumen con nombre (`datos`) y healthcheck.
- **adminer**: cliente web para ver y administrar la base de datos.

## Requisitos
- Docker y Docker Compose

## Cómo desplegar
1. Clonar el repositorio
2. Copiar `.env.example` a `.env` y completar los valores (sobre todo `DB_PASSWORD`)
3. Ejecutar: `docker compose up -d --build`
4. Abrir http://localhost:8080 (tienda) y http://localhost:8081 (Adminer: servidor `db`, usuario `root` y la contraseña del `.env`)

Para detener la aplicación sin perder los datos: `docker compose down`.
No usar `docker compose down -v`, porque borra el volumen y todos los productos.

## Servicios y puertos
| Servicio | Imagen | Puerto |
|---|---|---|
| frontend | samidxx/web-tienda:3.0 (build: ./frontend) | 8080 → 80 |
| backend | samidxx/api-tienda:3.0 (build: ./backend) | 3000 → 3000 |
| db | mysql:8.4 | no se publica (solo red interna) |
| adminer | adminer:4.8.1 | 8081 → 8080 |

## Imágenes en Docker Hub
- https://hub.docker.com/r/samidxx/api-tienda
- https://hub.docker.com/r/samidxx/web-tienda

## Documentación
- [Historial de cambios](CHANGELOG.md)
- [Guía de colaboración](CONTRIBUTING.md)
- [Convenciones de commits](docs/COMMITS.md)
- [Evaluación funcional y pruebas](docs/TESTING.md)

## Autor
Samuel Santiago Ramírez Fierro · Ficha 3407799
