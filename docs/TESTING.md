# Evaluación funcional y pruebas (v3.0)

Este documento concentra los resultados de las pruebas de despliegue, funcionamiento y persistencia del aplicativo **TecnoStore Samuel (v3.0)**, desplegado con Docker Compose.

## Entorno y procedimiento de prueba

- **Equipo:** Windows 11 con Docker Desktop; comandos ejecutados en PowerShell 7 desde la raíz del proyecto y páginas revisadas en Google Chrome.
- **Despliegue:** `docker compose config` para validar el archivo y `docker compose up -d --build` para construir las imágenes y crear la red `tecnostore-samuel_default`, el volumen `tecnostore-samuel_datos` y los cuatro contenedores.
- **Datos:** Los productos de prueba son ficticios y se registraron desde la página de la tienda.
- **Evidencias:** Las capturas de cada prueba están en el informe del proyecto final (`ProyectoFinal_Ramirez_Samuel.pdf`), en los anexos indicados en las tablas.

## Criterio del semáforo de evaluación

- 🟢 **Verde:** Aprobado. Cumple el comportamiento esperado sin errores ni desviaciones.
- 🟡 **Amarillo:** Parcial. Cumple parcialmente o requiere ajustes menores sin bloquear la operación.
- 🔴 **Rojo:** Grave. Presenta fallo bloqueante, inconsistencia de datos o incumplimiento funcional.

## Semáforo de resultados generales

| Aspecto evaluado | Estado | Evidencia observada |
|---|---|---|
| Validación del `compose.yaml` | 🟢 Verde | `docker compose config` sin errores, con las variables del `.env` reemplazadas, la red y el volumen del proyecto (anexo 4-1). |
| Despliegue con un solo comando | 🟢 Verde | `docker compose up -d --build` construyó `frontend` y `backend`, descargó `mysql:8.4` y `adminer:4.8.1`, y `db` llegó a `Healthy` antes de iniciar `backend` y `adminer` (anexo 4-2). |
| Estado de los servicios | 🟢 Verde | `docker compose ps` muestra los cuatro servicios `Up`, `db` en `healthy` y los puertos `8080`, `3000` y `8081` publicados; `db` no publica el `3306` (anexo 4-3). |
| Conexión del backend con MySQL | 🟢 Verde | `docker compose logs -f backend` muestra un reintento mientras MySQL terminaba de iniciar y luego `Conectado a MySQL en db:3306, base de datos "tienda"` (anexo 4-4). |
| Persistencia de datos | 🟢 Verde | Después de `docker compose down` y `docker compose up -d`, la tienda responde desde un contenedor nuevo y conserva los ocho productos (anexos 5-1 a 5-3). |
| Publicación de imágenes | 🟢 Verde | `docker push` de `samidxx/api-tienda:3.0` y `samidxx/web-tienda:3.0`; Docker Hub muestra la etiqueta `3.0` en ambos repositorios (anexos 6-1 a 6-6). |
| Seguridad de la configuración | 🟢 Verde | `.env` con los valores reales excluido en `.gitignore` y en los `.dockerignore`; `.env.example` con valores de ejemplo (anexos 3-1 a 3-3). |

## Pruebas funcionales por servicio

| Servicio | Flujos verificados | Resultado |
|---|---|---|
| **frontend** (`localhost:8080`) | Carga de la página con el nombre `TecnoStore Samuel` y el texto propio, indicador de API conectada con el contenedor que respondió y almacenamiento `mysql (db)` (anexo 4-5). | 🟢 Verde |
| **backend** (`localhost:3000`) | `GET /api/health` con versión `3.0` y nombre de la tienda; `GET /api/productos` con los productos iniciales; `POST /api/productos` desde el formulario para registrar cinco productos propios (anexos 4-5 y 4-6). | 🟢 Verde |
| **db** (`mysql:8.4`) | Creación automática de la tabla `productos` con los tres productos iniciales, `healthcheck` con `mysqladmin ping` y datos guardados en el volumen `tecnostore-samuel_datos` (anexos 4-2, 4-3 y 5-3). | 🟢 Verde |
| **adminer** (`localhost:8081`) | Inicio de sesión con el servidor `db` precargado y consulta de la tabla `productos` con los ocho registros (anexos 4-7 y 4-8). | 🟢 Verde |

## Productos registrados en la prueba

| Producto | Precio |
|---|---|
| Teclado mecánico RGB | $185.000 |
| Mouse inalámbrico ergonómico | $65.000 |
| Audífonos gamer con micrófono | $120.000 |
| Memoria USB 64 GB | $32.000 |
| Base refrigerante para portátil | $78.000 |

## Pendientes de verificación

- Respuesta `400` de `POST /api/productos` cuando faltan el nombre o el precio: el código la contempla, pero no se probó por separado.
- Despliegue desde un equipo limpio clonando el repositorio y usando solo las instrucciones del [README](../README.md#cómo-desplegar).
