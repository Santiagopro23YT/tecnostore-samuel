# Guía de colaboración

Para preparar y desplegar el proyecto en tu entorno local, consulta las instrucciones en el [README](README.md#cómo-desplegar).

## Ramas

| Rama | Propósito |
|---|---|
| `dev` | Integración del trabajo de desarrollo. |
| `qa` | Verificación de los cambios integrados antes de promoverlos a la rama estable. |
| `main` | Estado estable aprobado del aplicativo. |

1. Crea la rama de trabajo a partir de `dev` y abre un Pull Request hacia `dev`.
2. Promueve los cambios de `dev` a `qa` mediante un Pull Request. Comprueba en `qa` el alcance del cambio con `docker compose up -d --build`, `docker compose ps` (los cuatro servicios arriba y `db` en `healthy`) y los flujos de la tienda (`GET` y `POST` de productos).
3. Promueve de `qa` a `main` mediante un Pull Request una vez aprobada la verificación. Si encuentras un problema, corrígelo en `dev` y repite la promoción.

El propietario puede autorizar publicaciones directas en `dev`. Consulta las [reglas de autoría y publicación](docs/COMMITS.md).

## Issues

- Usa un título específico e indica el servicio afectado (`frontend`, `backend`, `db` o `adminer`) o el archivo (`compose.yaml`, `Dockerfile`, `.env.example`).
- Para un error, describe los pasos para reproducirlo, el comando o la dirección usada (`localhost:8080`, `localhost:3000`, `localhost:8081`), el mensaje o código HTTP mostrado y el resultado esperado. Si aplica, adjunta la salida de `docker compose ps` y `docker compose logs <servicio>`.
- Para una mejora, explica la necesidad, el alcance y el resultado esperado.
- Usa datos ficticios en ejemplos y capturas, y nunca pegues el contenido de tu `.env`.

## Pruebas con datos aislados

Verifica los cambios en un proyecto de Compose aparte, para no dejar productos de prueba en el volumen de la tienda (`tecnostore-samuel_datos`).

1. Detén la tienda principal sin borrar sus datos, porque las pruebas usan los mismos puertos:

   ```text
   docker compose down
   ```

2. Levanta una copia con otro nombre de proyecto; Compose crea una red y un volumen nuevos (`tecnostore-pruebas_default` y `tecnostore-pruebas_datos`):

   ```text
   docker compose -p tecnostore-pruebas up -d --build
   ```

3. Abre `http://localhost:8080/` y `http://localhost:8081/`, realiza las pruebas y al terminar elimina la copia con su volumen:

   ```text
   docker compose -p tecnostore-pruebas down -v
   ```

4. Vuelve a subir la tienda principal con `docker compose up -d`; sus productos siguen en el volumen.

Nunca ejecutes `docker compose down -v` sin `-p tecnostore-pruebas`: borraría el volumen de la tienda y todos sus productos.

## Pull Requests

- Usa en la descripción dos secciones: **Objetivo**, con una frase sobre qué se integra y en qué rama, y **Cambios incorporados**, con un punto breve por cambio. No incluyas verificaciones ni pendientes. Referencia el Issue si existe.
- Comprueba que los archivos incluidos correspondan al alcance, que no aparezca el `.env` y que la rama de destino sea la correcta.
- Si el cambio modifica una imagen, actualiza la versión en `backend/server.js`, la etiqueta publicada y el [historial de cambios](CHANGELOG.md).
- Atiende las observaciones de revisión antes de integrar el cambio.
