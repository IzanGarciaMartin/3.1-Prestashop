# Despliegue de PrestaShop con Docker y HTTPS

## 1. Introducción

En esta práctica se ha realizado el despliegue de una tienda online **PrestaShop** utilizando contenedores Docker y Docker Compose, alojándola en una instancia EC2 de Amazon Web Services (AWS).

Además, se ha configurado un dominio dinámico mediante **No-IP** y se ha habilitado el acceso seguro mediante HTTPS utilizando **Let's Encrypt** y el contenedor HTTPS-PORTAL.

El objetivo es disponer de una aplicación web funcional, accesible públicamente y protegida mediante un certificado SSL/TLS.

## 2. Tecnologías utilizadas

- **Amazon EC2:** alojamiento de la aplicación en una máquina virtual.
- **Ubuntu Server:** sistema operativo de la instancia.
- **Docker:** ejecución de los diferentes servicios mediante contenedores.
- **Docker Compose:** definición y gestión de los servicios.
- **PrestaShop:** plataforma de comercio electrónico.
- **MySQL 9.1:** sistema gestor de bases de datos.
- **phpMyAdmin:** administración visual de la base de datos.
- **No-IP:** servicio de DNS dinámico.
- **HTTPS-PORTAL:** proxy inverso encargado de gestionar las conexiones HTTPS.
- **Let's Encrypt:** autoridad de certificación utilizada para obtener el certificado SSL/TLS.

## 3. Configuración de la instancia EC2

Se ha utilizado una instancia EC2 de AWS con Ubuntu Server como sistema operativo.

Esta instancia proporciona los recursos necesarios para ejecutar los contenedores Docker y mantener la tienda online accesible desde Internet.

Se han configurado las reglas del grupo de seguridad para permitir las siguientes conexiones:

| Puerto | Protocolo | Función |
|---|---|---|
| 22 | TCP | Acceso remoto mediante SSH |
| 80 | TCP | Acceso HTTP |
| 443 | TCP | Acceso HTTPS |
| 8080 | TCP | Acceso a phpMyAdmin |

La instancia dispone de una dirección IP pública que permite acceder al servidor desde el exterior.

### Captura: información de la instancia EC2

![Información de la instancia EC2](evidencias/01-Instancia.png)

### Captura: grupo de seguridad

![Configuración del grupo de seguridad](evidencias/02-GrupoSeguridad.png)

## 4. Configuración del dominio mediante No-IP

Para acceder a la aplicación mediante un nombre de dominio en lugar de utilizar directamente la dirección IP pública, se ha utilizado el servicio No-IP.

Se ha configurado el dominio:

**eagertulip721.ddns.net**

Este dominio se encuentra asociado a la dirección IP pública de la instancia EC2, permitiendo acceder al servidor mediante una dirección más sencilla de recordar.

### Captura: configuración del dominio

![Configuración del dominio en No-IP](evidencias/03DominioNoIp.png)

## 5. Despliegue mediante Docker Compose

Para organizar los diferentes servicios de la aplicación se ha utilizado Docker Compose.

El archivo `compose.yaml` define cuatro servicios principales:

### 5.1. MySQL

Se utiliza la imagen `mysql:9.1` para proporcionar el sistema gestor de bases de datos.

Se configura mediante variables de entorno para establecer:

- Contraseña del usuario root.
- Nombre de la base de datos.
- Usuario de la aplicación.
- Contraseña del usuario de la aplicación.

Los datos se almacenan en un volumen persistente llamado `mysql_data`, evitando que se pierdan al recrear el contenedor.

### 5.2. PrestaShop

Se utiliza la imagen oficial `prestashop/prestashop:8`.

Este contenedor ejecuta la aplicación web y se comunica con MySQL mediante la red interna de Docker.

La conexión con la base de datos se realiza utilizando el nombre del servicio `mysql` como servidor.

Los archivos de PrestaShop se almacenan en el volumen persistente `prestashop_data`.

### 5.3. phpMyAdmin

Se utiliza la imagen `phpmyadmin:5.2.1` para disponer de una interfaz gráfica desde la que administrar la base de datos MySQL.

Se publica el puerto 80 del contenedor en el puerto 8080 de la máquina anfitriona.

### 5.4. HTTPS-PORTAL

Se utiliza la imagen `steveltn/https-portal:1` para gestionar las conexiones HTTP y HTTPS.

Este servicio actúa como proxy inverso y redirige las peticiones hacia el contenedor de PrestaShop.

Se configura mediante las siguientes variables de entorno:

- `DOMAINS`: establece el dominio y el servicio de destino (`prestashop:80`).
- `STAGE`: se establece en `production` para utilizar certificados reales de Let's Encrypt.

Se publican los puertos 80 y 443 para permitir el acceso HTTP y HTTPS desde Internet.

### 5.5. Redes y volúmenes

Se han definido dos redes para organizar la comunicación entre los servicios:

- `backend-network`: conecta MySQL, phpMyAdmin y PrestaShop.
- `frontend-network`: conecta PrestaShop, phpMyAdmin y HTTPS-PORTAL.

También se han definido dos volúmenes persistentes:

- `mysql_data`: almacena los datos de MySQL.
- `prestashop_data`: almacena los archivos de PrestaShop.

Esta separación permite organizar los servicios y conservar los datos aunque los contenedores se detengan o se vuelvan a crear.

## 6. Puesta en marcha de los contenedores

Una vez configurado el archivo `compose.yaml` y las variables de entorno del archivo `.env`, se inicia el despliegue mediante Docker Compose.

Para levantar los servicios se utiliza:

```bash
docker compose up -d
```

El parámetro `-d` permite ejecutar los contenedores en segundo plano.

Para comprobar que los servicios se encuentran ejecutándose se utiliza:

```bash
docker compose ps
```

De esta forma se puede verificar el estado de los contenedores correspondientes a MySQL, PrestaShop, phpMyAdmin y HTTPS-PORTAL.

### Captura: contenedores Docker en ejecución

![Contenedores Docker levantados](evidencias/04-DockerLevantado.png)

## 7. Comprobación del funcionamiento de PrestaShop y HTTPS

Una vez desplegados los servicios, se comprueba que la tienda online es accesible mediante el dominio configurado.

La dirección de acceso es:

**https://eagertulip721.ddns.net**

HTTPS-PORTAL se encarga de gestionar las conexiones seguras y de utilizar el certificado SSL/TLS proporcionado por Let's Encrypt.

De esta manera, las comunicaciones entre el navegador del usuario y el servidor se realizan mediante HTTPS.

### Captura: PrestaShop funcionando

![PrestaShop funcionando mediante HTTPS](evidencias/05-Prestashop.png)

## 8. Conclusiones

Mediante esta práctica se ha conseguido desplegar una tienda online PrestaShop utilizando Docker y Docker Compose sobre una instancia EC2 de AWS.

También se ha configurado un dominio dinámico mediante No-IP y se ha habilitado el acceso seguro mediante HTTPS utilizando HTTPS-PORTAL y Let's Encrypt.

La utilización de contenedores permite separar los diferentes componentes de la aplicación, facilitando su administración, mantenimiento y despliegue.

Finalmente, se ha comprobado que PrestaShop funciona correctamente y que es posible acceder a la tienda mediante un dominio propio y una conexión HTTPS.