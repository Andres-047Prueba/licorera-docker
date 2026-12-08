# Historial de cambios

Todos los cambios importantes de Licorera JP se registran en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/).

## [1.2.0] - 2026-12-08

Cambios de la entrega final.

### Añadido

- Imágenes de Jenkins etiquetadas con el número de build y el commit, por ejemplo `licorera_ci-web:8-00a60f2`; el build falla si no quedan etiquetadas, y `imagenes.txt` se guarda como artefacto (`00a60f2`).
- CircleCI como segundo servicio de CI en la nube: construye, prueba la comunicación web-db y publica las imágenes en GitHub Container Registry (`db2e579`, `00f11c7`).
- Imágenes publicadas en `ghcr.io/andres-047prueba/licorera-web` y `ghcr.io/andres-047prueba/licorera-db`, con las etiquetas `latest` y `número-commit`.
- Este archivo `CHANGELOG.md` y las versiones etiquetadas en GitHub.

## [1.1.0] - 2026-11-22

Entrega 2: integración continua con Jenkins.

### Añadido

- Prueba automática `tests/test_comunicacion.sh`, que verifica que `web` resuelve `db` por nombre de servicio, que `DB_HOST` vale `db` y que un dato se guarda y se lee de vuelta; además `db/Dockerfile` y `docker-compose.ci.yml` para ejecutar el compose dentro de Jenkins (`be1a56f`).
- Jenkins en un contenedor, con volumen y plugins, mediante `jenkins/Dockerfile` y `jenkins/docker-compose.yml` (`4a86149`).
- `Jenkinsfile` con las etapas Checkout, Build y Test, bloque `post`, disparo con Poll SCM y credencial `licorera-env` (`25749da`).

### Corregido

- Se provocó un error de configuración a propósito (`DB_HOST=localhost`) para comprobar que las pruebas hacen fallar el build (`bd6daaf`), y se deshizo con `git revert` (`913e239`).

## [1.0.0] - 2026-11-09

Entrega 1: aplicación en dos contenedores con Docker Compose.

### Añadido

- Aplicación web Licorera JP en PHP, HTML y CSS, con las claves de usuario guardadas con `password_hash` (`f82ff2e`).
- Script `db/init.sql` con las tablas de la base de datos (`39ff7e7`).
- `Dockerfile` del servicio web con `php:8.2-apache`, configuración de PHP y `.dockerignore` (`f229e5f`).
- `docker-compose.yml` con red propia, volumen, `healthcheck` y comunicación entre contenedores por el nombre del servicio `db` (`6a70eed`).
- `README.md`, `.gitignore` y `.env.example`; las contraseñas viven en `.env`, que no se sube al repositorio (`f9f87e9`).
- Flujo de GitHub Actions que construye y prueba en cada push y pull request (`7531e8d`).

[1.2.0]: https://github.com/Andres-047Prueba/licorera-docker/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Andres-047Prueba/licorera-docker/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Andres-047Prueba/licorera-docker/releases/tag/v1.0.0
