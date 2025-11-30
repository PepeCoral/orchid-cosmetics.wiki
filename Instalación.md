# Manual de instalación
Este documento está dirigido a desarrolladores y personal técnico que necesiten configurar el entorno de desarrollo de Orchid Cosmetics en sus equipos locales. Le proporcionaremos la instalación nativa con Python, ideal para desarrollo activo y depuración.


## Requisitos Previos

Antes de comenzar con la instalación, asegúrese de contar con:

- **Python 3.12 o superior** instalado en su sistema. Sitio oficial: [python.org](https://www.python.org/)
- **Git** para clonar el repositorio. Sitio oficial: [git-scm.com](https://git-scm.com/)

> Solo se da soporte a Ubuntu 24 LTS.

## Estructura del Manual

Este manual está organizado en las siguientes secciones:

1. **Clonación del repositorio**: Descarga del código fuente desde GitHub
2. **Preparación del entorno**: Instalación de dependencias de python y herramientas necesarias
3. **Configuración de la base de datos**: Migraciones y populación.
4. **Configuración local del entorno**: Rellenar las variables de entorno.
5. **Verificación del entorno**: Comprobación de que todo funciona correctamente
---

### Clonación del proyecto

Para realizar la preparación del entorno lo primero será descargar el proyecto, para ello usaremos git para clonar el repositorio en local.

```bash
git clone https://github.com/PepeCoral/orchid-cosmetics.git
cd orchid-cosmetics
```

### Preparación del entorno

Para aislar las dependencias y asegurar el correcto funcionamiento usaremos un entorno virtual de python.

```bash
python3 -m venv venv
source venv/bin/activate
```

Tras esto podemos instalar las dependencias.

```bash
cd src
pip install -r requirements.txt
```

### Configuración de la base de datos

Para poder poner en marcha la aplicación primero tenemos que migrar la base de datos

```bash
python manage.py migrate
```

### Configuración del entorno local

Para poder utilizar la aplicación debes configurar previamente las siguientes variables de entorno:

```bash
ENVIRONMENT=development

BREVO_API_KEY=

SENDER_EMAIL=
SENDER_NAME="Orchid Cosmetics"

STRIPE_PUBLIC_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```
Para saber como obtenerlas revisa la [guía de configuración del entorno](https://github.com/PepeCoral/orchid-cosmetics/wiki/Configuracion-de-las-variables-de-entorno).

Para poder probar la funcionalidad de stripe en local se debe utilizar ngrok como se explica en la [guía](https://github.com/PepeCoral/orchid-cosmetics/wiki/Configuracion-de-las-variables-de-entorno), configurar el destino de stripe con la url que te genere ngrok y añadirla en el **settings.py** en la variable CSRF_TRUSTED_ORIGINS.  
```bash
CSRF_TRUSTED_ORIGINS = [
    "https://url-example.com"
]
```


### Verificación del entorno

Para comprobar que todo el entorno está funcionando podemos ejecutar la aplicación usando

```bash
python manage.py runserver
```
Además, si quisieramos lanzar los tests usariamos

```bash
python manage.py test
```


**Nota importante**: Este manual asume que está instalando la aplicación para desarrollo. Para configuraciones de producción, consulte el Manual de Puesta en Producción.


