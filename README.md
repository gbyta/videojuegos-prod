# Despliegue de Producción - Mini-Sistema de Videojuegos

Este repositorio contiene la versión de producción del sistema web de videojuegos en Flask, configurado para ejecutarse con Gunicorn y conectarse a MySQL 8.0 mediante Docker y Docker Compose.

## Pasos para levantar la aplicación en producción

Para correr el sistema en entorno de producción se requiere tener Docker Desktop instalado y en ejecución. Primero se clona el repositorio y se accede a la carpeta del proyecto desde la terminal:

```bash
git clone [https://github.com/gbyta/videojuegos-prod.git](https://github.com/gbyta/videojuegos-prod.git)
cd videojuegos-prod
```

Dentro del directorio se construyen las imágenes y se inician los contenedores en segundo plano con `docker compose up --build -d`. Esto levanta la base de datos MySQL 8.0 y el servidor Gunicorn en el puerto 8000, mapeado al puerto 80 local. Una vez que ambos servicios inician, se abre `http://localhost` en el navegador para registrar un usuario, iniciar sesión y gestionar el listado y edición de videojuegos.

## Variables de entorno necesarias

La configuración se lee mediante `os.environ` en `app.py` a partir de lo definido en el `Dockerfile` y `docker-compose.yml`. El servicio `web` utiliza `DATABASE_URL` (`mysql+pymysql://user:pwd@db/videojuegos`) para conectarse a la base de datos, `SECRET_KEY` (`cambia_esta_clave`) para las sesiones de Flask-Login y `FLASK_ENV` en `production`. Por su parte, el servicio `db` emplea `MYSQL_ROOT_PASSWORD` (`rootpwd`), `MYSQL_DATABASE` (`videojuegos`), `MYSQL_USER` (`user`) y `MYSQL_PASSWORD` (`pwd`), almacenando los datos en el volumen `db_data`.

## Comandos Docker y Docker Compose usados

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f web
docker compose down
```

## Capturas de pantalla de la app en ejecución

<img width="959" height="547" alt="Captura de pantalla 2026-11-24 174336" src="https://github.com/user-attachments/assets/3b390302-9cea-402d-988b-2d45cff46018" />
<img width="959" height="556" alt="Captura de pantalla 2026-11-24 174327" src="https://github.com/user-attachments/assets/f87feb71-a857-4cec-ac09-59a1846aedfb" />
<img width="959" height="545" alt="Captura de pantalla 2026-11-24 174250" src="https://github.com/user-attachments/assets/13f2d92d-7578-4676-a27f-4eab0b4453fd" />
<img width="959" height="543" alt="Captura de pantalla 2026-11-24 174234" src="https://github.com/user-attachments/assets/d2fdc565-cbe6-4922-bd1d-a571b0fdacac" />
<img width="959" height="574" alt="Captura de pantalla 2026-11-24 174217" src="https://github.com/user-attachments/assets/744cdcc8-a578-4153-a58a-2bc3661b62fa" />
<img width="866" height="475" alt="Captura de pantalla 2026-11-24 174127" src="https://github.com/user-attachments/assets/1d9e33f6-523d-46e8-a557-db0f0787ab58" />
