# Contenedores de Sistemas Gestor de Bases de Datos
![ImagenDocker](./img/Docker.jpg)

## Comandos Docker con Descripcion
| Comando | Descripción |
| :--- | :--- |
| **docker --version** | _Verifica la versión del docker_ |
| **docker pull nombre_imagen** | _Descarga una imagen de Docker Hub [DockerHub] (https://hub.docker.com/) |
| **docker images** | _Visualiza las imagenes_ |
| **docker run** | _Crea un contenedor_ |
| **docker ps** | _Vizualiza los contenedores en ejecucion_ |
| **docker ps -a** | _Vizualiza los contenedores en ejecuciony tambien los que no_ |
| **docker containers ls -a** | _Vizualiza los contenedores en ejecucion_ |
| **docker stop  nombre-contenedor o ID** | _Detiene un contenedor_ |
| **docker start nombre-contenedor o ID** | _Inicia un contenedor_ |
| **docker rm nombre_contenedor o ID** | _Elimina un contenedor que no esta en ejecucion_ |
| **docker rm -f nombre_contenedor o ID** | _Elimina un contenedor que esta en ejecucion_ |
| **docker volume ls** | _Lista los volumenes que tiene docker_ |
| **docker volume create nombre_volumen** | _Crea un volumen_ |
| **docker volume rm nombre_volumen** | _Elimina un volumen_ |

## Comandos de Contenedores SGBD

``` 
docker pull docker/getting started
```

### Contenedor de tutorial de docker

```
docker run -d --name tutorial-docker -p 80:80 docker/getting-started:latest
o
docker run -d --name tutorial-docker -p 80:80 d7933
```

### Contenedor de tutorial de docker

```
docker run -d --name tutorial-docker -p 80:80 docker/getting-started:latest
o
docker run -d --name tutorial-docker -p 80:80 d7933
```

### Contenedores de MariaDB sin volumen 

```
docker run -d --name server-MariaDBG3 -p 3342:3306 -e MARIADB_ROOT_PASSWORD=12345
8763a
```

### Contenedores de MariaDB con volumen 

```
docker run -d --name server-MariaDBG3 \
-p 3342:3306 -e MARIADB_ROOT_PASSWORD=12345 \
-v vol-mariadbg3:/var/lib/mysql e0236f
```

### Contenedores de Postgres con volumen 

```
docker run -d --name server-postgresg3 \
-e POSTGRES_PASSWORD=123456 \
-p 5456:5432 -v vol-postgresg3:/var/lib/postgresql/data/pgdata \
78481
```

### Contenedores de SQL con volumen 

```
docker run -d --name server-postgresg3 \
-e POSTGRES_PASSWORD=123456 \
-p 5456:5432 -v vol-postgresg3:/var/lib/postgresql/data/pgdata \
78481
```