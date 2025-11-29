# Manual de puesta en producción

Este manual proporciona las directrices y procedimientos necesarios para realizar un despliegue de la aplicación.

### Acerca de este Manual

Este documento está dirigido a administradores de sistemas, ingenieros DevOps y profesionales de TI responsables de llevar la aplicación Orchid Cosmetics desde el entorno de desarrollo hasta un servidor de producción accesible para usuarios finales.

### Opciones de Despliegue

Este manual cubre las siguientes opciones de despliegue:

1. **Servidor dedicado/VPS**: Despliegue tradicional en infraestructura propia o alquilada
2. **Contenedores Docker**: Orquestación con Docker Compose para facilitar el despliegue
4. **Platform as a Service (PaaS)**: Despliegue simplificado en Heroku, Railway, Render, etc.

### Arquitectura de Producción Recomendada

La configuración de producción estándar incluye:

```
Internet
   ↓
[Balanceador de Carga / CDN]
   ↓
[Servidor Web - Nginx/Apache]
   ↓
[Servidor de Aplicación - Gunicorn]
   ↓
[Aplicación Django - Orchid Cosmetics]
   ↓
[Base de Datos - PostgreSQL/MySQL]
```

### Requisitos del Sistema

**Hardware mínimo recomendado:**
- CPU: 2 núcleos (4 recomendados)
- RAM: 4 GB (8 GB recomendados)
- Almacenamiento: 20 GB SSD
- Ancho de banda: 100 Mbps

**Software necesario:**
- Sistema operativo: Ubuntu 22.04 LTS o superior (recomendado)
- Python 3.12+
- PostgreSQL 14+ o MySQL 8+
- Nginx 1.18+ o Apache 2.4+
- Docker 24+ y Docker Compose (si se usa contenedorización)
- Certificado SSL/TLS válido

### Aspectos Críticos de Seguridad

Este manual pone especial énfasis en:

- Configuración de `DEBUG = False` y gestión de secretos
- Implementación de HTTPS con certificados SSL/TLS
- Configuración de CORS y protección CSRF
- Hardening del servidor y firewall
- Gestión segura de contraseñas y tokens
- Políticas de acceso y permisos

### Estructura del Manual

1. **Preparación del servidor**: Configuración inicial del sistema operativo
2. **Configuración de la base de datos**: Instalación y setup de PostgreSQL/MySQL
3. **Despliegue de la aplicación**: Configuración de Django para producción
4. **Servidor web y proxy inverso**: Configuración de Nginx/Apache
5. **Configuración de SSL/TLS**: Implementación de HTTPS
6. **Optimización y caché**: Configuración de rendimiento
7. **Monitorización y logs**: Sistemas de seguimiento
8. **Copias de seguridad**: Estrategias de backup
9. **Despliegue continuo**: CI/CD con GitHub Actions

### Tiempo Estimado

El despliegue completo en producción, incluyendo configuración y pruebas, tomará aproximadamente **2-4 horas** para un administrador experimentado, y hasta **6-8 horas** si es su primer despliegue de Django.

### Checklist Previo al Despliegue

Antes de comenzar, asegúrese de tener:

- [ ] Acceso root/sudo al servidor de producción
- [ ] Dominio configurado y DNS apuntando al servidor
- [ ] Credenciales de base de datos
- [ ] Claves SSH configuradas
- [ ] Plan de rollback en caso de fallos
- [ ] Backup del servidor actual (si aplica)

### Soporte y Recursos Adicionales

- Documentación oficial de Django: https://docs.djangoproject.com/
- Repositorio del proyecto: https://github.com/PepeCoral/orchid-cosmetics
- Guías de despliegue de Django en producción

---

**Advertencia**: El despliegue en producción requiere atención meticulosa a los detalles de seguridad. Revise cuidadosamente cada paso y realice pruebas exhaustivas antes de poner el sistema en servicio para usuarios reales.