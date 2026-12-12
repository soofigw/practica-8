# Práctica 8 · Lenguajes y sistemas operativos en contenedores

La práctica compara el mismo programa en tres versiones de Python, ejecuta JavaScript, Java y PHP con sus imágenes oficiales y explora cuatro distribuciones de Linux desde Docker Desktop en macOS.

- [Informe en PDF](output/pdf/practica-8.pdf)
- [Registros de ejecución](evidencias/)
- [Exploración de distribuciones](distribuciones/README.md)

## 1. Versiones de Python

Desde la raíz del repositorio:

```sh
cd versiones
docker run --rm -v "${PWD}:/app" -w /app python:3.13-slim python hola.py
docker run --rm -v "${PWD}:/app" -w /app python:3.9-slim python hola.py
docker run --rm -v "${PWD}:/app" -w /app python:3.14-slim python hola.py
```

Python 3.13 entra al caso especial del curso. Python 3.9 detecta un `SyntaxError` al analizar `match`, incorporado en Python 3.10. El análisis ocurre antes de ejecutar el programa, de modo que tampoco aparece el primer saludo. Python 3.14 puede analizar el programa y entra al caso por defecto porque su versión menor es 14.

## 2. JavaScript, Java y PHP

Desde la raíz:

```sh
(cd lenguajes/javascript && docker run --rm -v "${PWD}:/app" -w /app node:24-alpine node hola.js)
(cd lenguajes/java && docker run --rm -v "${PWD}:/app" -w /app eclipse-temurin:25-jdk java Hola.java)
(cd lenguajes/php && docker run --rm -v "${PWD}:/app" -w /app php:8.4-cli-alpine php hola.php)
```

El montaje comparte la carpeta local en `/app` y `-w /app` la establece como directorio de trabajo. `--rm` elimina el contenedor cuando termina.

## 3. Imágenes propias

Desde la raíz:

```sh
(cd imagenes/javascript && docker build -t hola-javascript .)
(cd imagenes/php && docker build -t hola-php .)
docker run --rm hola-javascript
docker run --rm hola-php
docker image ls
```

Cada Dockerfile incluye el programa con `COPY` y selecciona el intérprete con `CMD`. El contenedor puede ejecutarse desde cualquier directorio porque el programa forma parte de la imagen.

## 4. Distribuciones Linux

La [guía de exploración](distribuciones/README.md) incluye las sesiones interactivas, los gestores de paquetes y la prueba de persistencia. El informe incluye la tabla comparativa con tamaños medidos y la conclusión.
