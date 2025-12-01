
***
# Introducción

En esta sección se detalla como obtener y configurar las herramientas utilizadas para lanzar la aplicación de Orchid Cosmetics, en concreto las que se listan a continuación:

* Brevo
* Stripe
* Ngrok
* Cloudinary
* Neon (Opcional)

## Brevo

Brevo es la herramienta que se ha utilizado para el envio de correo electrónico a los clientes tras la compra. En el caso de la aplicación solo requeriremos de obtener su API key.

**Paso 1**. Registrarnos en Brevo.Sitio oficial: [brevo.com](https://www.brevo.com/)  
Se solicitarán datos personales, rellenelo con los que vea conveniente.

**Paso 2**. Obtener la API key.  
Nos dirigimos a la página para obtener la API key a través de este [enlace](https://app.brevo.com/settings/keys/api) y pulsamos en _Generar una nueva clave API_. De nombre podemos ponerle el que queramos, por ejemplo orchid_brevo_key y paso seguido damos a generar.

**Paso 3**. Copiar la API key.  
Copie la key de la ventana que le ha aparecido y añadala donde corresponda.

## Stripe

Stripe es la pasarela de pago que se ha utilizado para la aplicación. A continuación, se detallan los pasos a seguir para configurarlo:

**Paso 1**. Registrarse en Stripe. Sitio oficial: [stripe.com](https://stripe.com/es)  

**Paso 2**. Ir al entorno de pruebas.  
Una vez registrado le aparecera una ventana con datos de la empresa, omita hasta que le aparezca un boton de ir al entorno de pruebas y pulselo.

**Paso 3**. Obtener las claves secretas.  
En la ventana de inicio, si se fija en la parte derecha aparecen dos claves de API, copielas y añadalas donde corresponda.  
Clave secreta <=> STRIPE_SECRET_KEY  
Clave publicable <=> STRIPE_PUBLIC_KEY  
Estas claves tambien pueden obtenerse si pulsamos en la esquina inferior izquierda donde pone __Desarrolladores__ y vamos a Claves de API.  

**Paso 4**. Ir a la página para configurar el webhook de stripe.  
Pulsando en __Desarrolladores__ y seguidamente en Webhooks llegamos a la ventana para poder configurarlo.

**Paso 5**. Añadir un destino que responda a los mensajes que nos interese.  
Pulse en Añadir un destino y en la parte de Eventos selecciones todos los siguientes:  
* Charge: captured, expired, failed, pending, succeeded, updated.
* Checkout: Todos los eventos
* Payment Intent: canceled, created, payment_failed, processing, succeeded.  
A continuación, pulse continuar y __Punto de conexión webhook__. En nombre de destino ponga cualquiera y en **Url de punto de conexión** ponga la url base de la aplicación + /stripe/webhook/. Ejemplo: https://miweb.example/stripe/webhook/.  
> IMPORTANTE la "/" al final.  

Una vez rellenado, cree el destino.  

**Paso 6**. Secreto del webhook.  
En la ventana que se encuentra tras crear el destino, verá que a la derecha aparece __Secreto del destino__, copielo, verá que empieza por whsec_.  
Este secreto se corresponde con la variable de entorno STRIPE_WEBHOOK_SECRET.  
> Para probar stripe con la aplicación lanzada en local(con docker o sin el) es necesario configurar el destino del webhook con la url que proporciona la herramienta ngrok.
 
## Ngrok

Herramienta utilizada para poder acceder a la página desde internet.

### Prerrequisitos
Tener instalado npm, en caso de que no sea así aquí está el sitio oficial: [docs.npmjs.com](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)  

### Instalación ngrok

```bash
npm install -g ngrok
```  
> En caso de problema añada **sudo** delante.  

### Autenticación en ngrok
**Paso 1**. Registrarse en ngrok. Sitio oficial: [ngrok.com](https://ngrok.com/)  
  
**Paso 2**. Obtener Authtoken.  
Acceda al siguiente [enlace](https://dashboard.ngrok.com/get-started/your-authtoken) y copie su token.  
  
**Paso 3**. Autenticarse.  
Desde la terminar ejecute el siguiente comando.  
```bash
ngrok config add-authtoken TU_TOKEN
```  
> Remplace TU_TOKEN por el token copiado en el Paso 2.

### Usar ngrok

Mientras la aplicación está en ejecución, ejecutar en otra terminal lo siguiente:
```bash
ngrok http 8000
```
Se le abrirá una terminal, para esta guía lo único que nos importa es la url a la derecha de Forwarding (la que NO es localhost). Con ella, si tenemos la aplicación ejecutando, se podrá acceder a la web de orchid cosmetics a través de Internet.  

## Cloudinary

Sistema que se ha utilizado para almacenar las imagenes. A continuación, los pasos para obtener los datos necesarios para la aplicación:  

**Paso 1**. Registrarse en clodinary. Sitio oficial: [cloudinary.com](https://cloudinary.com/)  
**Paso 2**. Entre en las settings y acceda las API keys. [Settings](https://console.cloudinary.com/app/settings)  
**Paso 3**. Cree una API key.  
<img width="1490" height="398" alt="Cloudinary_key" src="https://github.com/user-attachments/assets/b7213085-3df1-4cd1-8f88-a7dc4a0ddf45" />  
Cree una API key desde el botón para generar y copie los datos señalados. Se corresponden con las siguientes variables de entorno:
* CLOUDINARY_CLOUD_NAME
* CLOUDINARY_API_KEY
* CLOUDINARY_API_SECRET

## Neon

Base de datos Postgres en la nube.

**Paso 1**. Registrese en Neon. Sitio oficial: [neon.com](https://neon.com/)  
**Paso 2**. Cree un nuevo proyecto.  
<img width="1047" height="347" alt="New_project" src="https://github.com/user-attachments/assets/93ced5af-387f-4823-868e-3311d3e49ff2" />  
 **Paso 3**. Obtener el entorno de la base de datos.  
Pulse en connect:  
<img width="297" height="279" alt="image" src="https://github.com/user-attachments/assets/8b21784c-e2c1-4ac0-9a56-6f69c2bb2c55" />  
Por último, añada la variable de entorno que le genere donde corresponda.
<img width="759" height="587" alt="image" src="https://github.com/user-attachments/assets/b0d8f759-26c9-44d4-8a5b-76be54369393" />  
> DATABASE_URL=......
