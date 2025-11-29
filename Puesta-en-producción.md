# Manual de puesta en producción

Este manual proporciona las directrices y procedimientos necesarios para realizar un despliegue de la aplicación.

### Acerca de este Manual

Este documento está dirigido a los responsables de llevar la aplicación Orchid Cosmetics desde el entorno de desarrollo hasta un servidor de producción accesible para usuarios finales.

### Opciones de Despliegue

Este manual cubre las siguientes opciones de despliegue:

1. **Contenedores Docker**: Orquestación con Docker Compose para facilitar el despliegue
2. **Platform as a Service (PaaS)**: Despliegue simplificado en Heroku, Railway, Render, etc.


**Software necesario:**
- Sistema operativo: Ubuntu 22.04 LTS o superior
- Python 3.12+
- PostgreSQL 
- Docker 24+ y Docker Compose (si se usa contenedorización)

### Estructura del Manual

1. **Preparación del servidor**: Configuración inicial del sistema operativo
2. **Configuración de la base de datos**: Instalación y setup de PostgreSQL/MySQL
3. **Despliegue de la aplicación**: Configuración de Django para producción


### Soporte y Recursos Adicionales

- Documentación oficial de Django: https://docs.djangoproject.com/
- Repositorio del proyecto: https://github.com/PepeCoral/orchid-cosmetics
