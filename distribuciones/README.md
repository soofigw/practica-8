# Exploración de distribuciones Linux

Abre una sesión por imagen con `docker run -it --rm IMAGEN sh`.

| Imagen | Gestor | Instalación dentro del contenedor |
| --- | --- | --- |
| `ubuntu:24.04` | APT | `apt-get update && apt-get install -y curl` |
| `debian:trixie` | APT | `apt-get update && apt-get install -y curl` |
| `alpine:3.22` | apk | `apk add --no-cache curl` |
| `rockylinux/rockylinux:9` | DNF | `dnf swap -y curl-minimal curl` |

Antes de instalar, ejecuta `cat /etc/os-release` y `command -v curl` para identificar la versión y saber si la imagen ya trae el ejecutable. Después de instalar, ejecuta `curl --version` y `curl -I https://www.djangoproject.com`. La opción `-I` solicita las cabeceras HTTP mediante HEAD.

Sal con `exit`, vuelve a abrir la misma imagen y repite `command -v curl` y, si está disponible, `curl --version`. Cada contenedor nuevo parte de la imagen base. La instalación afecta la capa escribible del contenedor, que se elimina al salir cuando se usa `--rm`. Un ejecutable incluido de origen vuelve a estar disponible en cada contenedor nuevo.

## Referencias

- [Gestión de paquetes en Ubuntu](https://ubuntu.com/server/docs/how-to/software/package-management/)
- [Gestión de paquetes en Debian](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html)
- [Gestión de paquetes en Alpine](https://docs.alpinelinux.org/user-handbook/0.1a/Working/apk.html)
- [DNF en Rocky Linux](https://docs.rockylinux.org/guides/package_management/dnf_package_manager/)
- [Capas de imágenes y contenedores en Docker](https://docs.docker.com/engine/storage/drivers/)

En la imagen de Rocky probada, el paquete base `curl-minimal` proporciona el ejecutable. El registro muestra el conflicto de `dnf install -y curl` y el reemplazo exitoso con `dnf swap`. Al abrir un contenedor nuevo, `rpm -q curl curl-minimal` confirma que regresó el paquete mínimo. En Ubuntu, Debian y Alpine, el ejecutable instalado desapareció al volver a abrir la imagen. Las cuatro sesiones completaron la solicitud HEAD.
