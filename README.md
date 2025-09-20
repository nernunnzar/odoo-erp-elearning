# ERP + Plataforma e-Learning con Odoo

## Descripción
Proyecto académico orientado a la digitalización de la **Academia DCuadrado** mediante la implantación de un ERP basado en **Odoo 17**.  
Se desarrolló y configuró una plataforma integral que combina gestión administrativa, comunicación y formación online, cubriendo las principales necesidades de la academia.

## Vídeo demostración
🔗 [Vídeo demostración del trabajo](https://youtu.be/k8UWxlD1mGA?feature=shared)

## Tecnologías utilizadas
- **Odoo 17** (Community Edition)  
- **Docker + Docker Compose**  
- **PostgreSQL**  
- **Nginx + Let's Encrypt** (proxy inverso y HTTPS)  
- **Portainer** (gestión de contenedores)  
- **Google Calendar API** (integración de calendarios)  

## Funcionalidades principales
- **Facturación y pagos**: emisión y envío automático de facturas, control de cobros y análisis económico.  
- **Comunicación interna**: videollamadas, chats y foros integrados para clases online y soporte académico.  
- **eLearning**: creación de cursos, inscripción de alumnos, subida de materiales, evaluaciones y foros de dudas.  
- **Sitio web académico**: página pública con acceso a cursos, foros, contacto y área privada de alumnos.  
- **Calendario**: planificación de clases y eventos, generación de enlaces de videollamada e integración con Google Calendar.  
- **Módulo propio de Ausencias**: registro, justificación y notificación automática de faltas a las familias.  

## Ejecución
La plataforma fue desplegada en un servidor propio utilizando **Docker Compose** con Odoo 17 y PostgreSQL.  
El acceso se realiza de forma segura mediante Nginx y certificados SSL, estando disponible públicamente en:  (dominio inactivo actualmente)
🔗 [academiadcuadrado.duckdns.org](https://academiadcuadrado.duckdns.org)

