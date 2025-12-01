# Manual de puesta en producción

Este manual proporciona las directrices y procedimientos necesarios para realizar un despliegue de la aplicación.

## Acerca de este Manual

Este documento está dirigido a los responsables de llevar la aplicación Orchid Cosmetics desde el entorno de desarrollo hasta un servidor de producción accesible para usuarios finales. Se asume que ya se ha clonado el repositorio.

## Opciones de Despliegue

Este manual cubre las siguientes opciones de despliegue:

1. **Contenedores Docker**: Orquestación con Docker Compose para facilitar el despliegue
2. **Platform as a Service (PaaS)**: Despliegue simplificado en Heroku, Railway, Render, etc.


**Software necesario:**
- Sistema operativo: [Ubuntu 24 LTS](https://ubuntu.com/download)
- [Docker](https://www.docker.com/)

## Estructura del Manual

1. **Preparación del servidor**: Configuración inicial del sistema operativo
2. **Configuración de la base de datos**: Instalación y setup de PostgreSQL
3. **Despliegue de la aplicación**: Despliegue usando Docker

### Preparación del servidor

Para poner en producción la aplicación es necesario configurar varias variables de entorno. Para ello se suministra un archivo .env.render en el que se especifican las variables a rellenar. No se recomienda editar directamente ya que este archivo **NO** es ignorado por git.

```bash
ENVIRONMENT=production

CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_CLOUD_NAME=

DATABASE_URL=

BREVO_API_KEY=

SENDER_EMAIL=
SENDER_NAME="Orchid Cosmetics"

STRIPE_PUBLIC_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```

Para ello crearemos un archivo .env en el que configuraremos todos las variables dentro de la carpeta src.

La explicación de como obtener las distintas claves de APIs y servicios están disponibles en [configuración de las variables de entorno](https://github.com/PepeCoral/orchid-cosmetics/wiki/Configuracion-de-las-variables-de-entorno)

### Configuración de la base de datos

Recomendamos usar un DBaaS, como por ejemplo [Neon](https://neon.com/).

En caso de no querer usar un DBaaS es necesario iniciar un contendor de Docker en el que ejecutemos PostgreSQL

```bash
docker network create orchid-network
```

```bash
docker run -d \
  --name orchid-postgres \
  --network orchid-network \
  -e POSTGRES_USER=orchid_user \
  -e POSTGRES_PASSWORD=orchid_pass \
  -e POSTGRES_DB=orchid_db \
  -v orchid_pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16


```

Puedes configurar en el entorno la base de datos de está manera


```bash
DATABASE_URL=postgresql://orchid_user:orchid_pass@orchid-postgres:5432/orchid_db
```

Para popular la base de datos usaremos el siguiente script SQL

```sql
INSERT INTO app_category (name) VALUES
('Pintalabios'),
('Pintauñas'),
('Eyeliner'),
('Perfume'),
('Manicura'),
('Peluqueria'),
('Sombra de ojos'),
('Facial'),
('Depilacion'),
('Maquillaje'),
('Masaje');

```

En caso de tener el PostgreSQL en un contenedor en local se puede usar este comando para introducir las categorias facilmente

```bash
docker exec -i orchid-postgres psql -U orchid_user -d orchid_db <<EOF
INSERT INTO app_category (name) VALUES
('Pintalabios'),
('Pintauñas'),
('Eyeliner'),
('Perfume'),
('Manicura'),
('Peluqueria'),
('Sombra de ojos'),
('Facial'),
('Depilacion'),
('Maquillaje'),
('Masaje');
EOF
```

### Despliegue de la Aplicación

Para desplegar la aplicación usaremos Docker

```bash
docker build -t orchid .
docker run --env-file .env -p 8000:8000 --name orchid_app orchid
```

En caso de estar usando la base de datos en local usando un contenedor de PostgreSQL, es necesario arrancar el contenedor usando este comando que añade una network

```bash
docker run --env-file .env --network orchid-network -p 8000:8000 --name orchid_app orchid
```

Ahora podremos acceder a [http://localhost:8000](http://localhost:8000) para poder usar nuestra aplicación


### Configuración de un administrador

Para crear un administrador será necesario conectarnos a la consola interna de nuestro contenedor para ello usaremos el siguiente comando

```bash
docker exec -it orchid_app /bin/bash
```

Una vez dentro podremos usar 

```bash
python manage.py createsuperuser
```

Para crear un nuevo super usuario.

En caso de estar desplegando en render o algún PaaS y no tener acceso a la consola el primer usuario que se cree se convertirá automaticamente en un administrador

