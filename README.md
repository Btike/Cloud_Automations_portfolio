# Automation Library 👋

Bienvenido a este portafolio técnico de automatización e infraestructura. Aquí no encontrarás solo nodos conectados o código suelto que corre, sino **soluciones de ingeniería aplicadas a problemas de negocio reales**.

En este repositorio presento flujos de trabajo especializados en cerrar la brecha entre la estrategia operativa y la ejecución tecnológica, abarcando desde automatizaciones complejas hasta el despliegue de infraestructura robusta en la nube.

---

## 📂 ¿Qué hay en este repositorio?

He organizado mis proyectos principales en dos áreas clave:

### 1. [🛒 Automatización, E-commerce & Agentes IA](./flows)
> *Carpeta: `/flows`*

Aquí encontrarás flujos de trabajo (*Workflows*) orquestados en **n8n** para optimizar operaciones críticas:

- **Recuperación Inteligente de Carritos:** Sistema que detecta abandonos en Shopify y gestiona alertas personalizadas vía WhatsApp/Email, recuperando ventas que de otro modo se perderían.
- **Asistente Farmacéutico Avanzado (Sistema Multi-agente):** Orquestación de 3 flujos sincronizados para un agente de atención al cliente. Maneja un inventario de +5.000 SKUs, categorías y principios activos. Aplica técnicas de **ETL semántico** para optimizar el uso de *tokens* y reducir el contexto, garantizando respuestas precisas y bajo costo operativo.
- **Gestión de Leads Web:** Automatización gatillada por formularios web. Procesa el lead, lo almacena y activa una secuencia de *onboarding* por correo (HTML personalizado). Incluye integración con el Frontend para mostrar notificaciones de estado (*toasters*) en tiempo real según el éxito de la operación.

### 2. [☁️ Infraestructura & Cloud (Self-Hosted)](./cloud_setup_guide)
> *Carpeta: `/cloud_setup_guide`*

Guías y scripts para el despliegue de entornos seguros, escalables y profesionales.
- **Despliegue AWS:** Configuración de instancias EC2 optimizadas.
- **Networking Seguro:** Implementación de túneles VPN con Tailscale para acceso remoto seguro a servicios internos.
- **Stack:** AWS, Bash/Shell, Tailscale, Supabase, Docker, Nginx.

#### 🛡️ Filosofía de Infraestructura
El entorno actual de automatización suele depender excesivamente de servicios SaaS que presentan limitaciones en producción (costos elevados, "vendor lock-in" y brechas de seguridad). Este repositorio propone una arquitectura **Self-Hosted profesional** para mitigar los riesgos comunes de las implementaciones básicas:

1.  **Independencia y Escalabilidad:** Al evitar el SaaS, eliminamos los límites arbitrarios de ejecuciones y concurrencia.
2.  **Optimización de Costos:** Aprovechamos la eficiencia del código abierto desplegado en infraestructura propia (AWS), reduciendo drásticamente el costo por ejecución comparado con las tarifas de reventa de los SaaS.
3.  **Contenerización (Docker):** Garantizamos portabilidad y consistencia. El entorno es reproducible, aislado y fácil de desplegar, eliminando el problema de "solo funciona en mi máquina".
4.  **Seguridad y Soberanía de Datos:** Control total sobre la información. Implementación de capas de seguridad con Nginx y bloqueo de IPs no autorizadas mediante Tailscale, protegiendo los webhooks de ataques externos.
5.  **Personalización Profunda:** Capacidad para instalar nodos comunitarios y librerías de sistema personalizadas que no están disponibles en las versiones nube estándar.

---

## 🛠️ Tech Stack Resumido

Herramientas seleccionadas para construir soluciones robustas:

| Área | Tecnologías |
| :--- | :--- |
| **Lenguaje Principal** | 🟨 JavaScript (ES6+) |
| **Infraestructura** | ☁️ AWS (EC2), 🐳 Docker, 🛡️ Nginx |
| **Networking & Seguridad** | 🔒 Tailscale, 🌐 Sslip.io |
| **Datos & Backend** | ⚡ Supabase, ⚡ n8n (Self-Hosted) |

---

## 📫 Contacto

Si te interesa saber cómo estas soluciones generan impacto medible en las operaciones de negocio, o quieres conversar sobre arquitectura de software:
- **Email:** bntike@uc.cl

---
*Este repositorio se actualiza constantemente a medida que refactorizo proyectos para su publicación.* 🚀
