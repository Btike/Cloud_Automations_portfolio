# ☁️ AWS Self-Hosted Infrastructure for n8n

Esta guía documenta el despliegue de una arquitectura de automatización profesional, segura y escalable utilizando **AWS EC2**, **Docker** y una capa de seguridad híbrida con **Nginx** y **Tailscale**.<br>
El objetivo de esta infraestructura es eliminar las limitaciones impuestas por el modelo SaaS (costos elevados, límite de ejecuciones y concurrencia) para obtener un entorno de ejecución ilimitado y de bajo costo.

---

## 📂 Estructura del Proyecto

El servidor está organizado mediante contenedores Docker, separando la lógica de aplicación, la gestión de certificados SSL y el proxy inverso.

```text
/home/ubuntu/n8n
├── certs/                  # Certificados SSL generados automáticamente (Let's Encrypt)
├── vhost.d/                # Configuración de seguridad Nginx (White-listing)
│   └── TU-IP.sslip.io      # Reglas de bloqueo para el dominio
├── docker-compose.yml      # Orquestación de contenedores
└── html/                   # Archivos estáticos (Challenge ACME)
```

---

## 🛠️ Guía de Despliegue (Step-by-Step)

### 1. Provisionamiento de Instancia (AWS EC2)
Para este entorno se recomienda, como mínimo, una instancia **t3.small** (2 vCPU, 2GB RAM) para producción estable, o una **t2.micro** (Free Tier) solo para pruebas muy ligeras.

1.  Crear instancia **Ubuntu Server 22.04 LTS**.
2.  **Security Group (Firewall):**
    *   Abrir puerto `22` (SSH). **Nota**: Esta acción es temporal, solo se necesitará para la configuración inicial. Aunque probablemente no sea necesario, para más seguridad puedes restringirlo a **"My IP"** en la consola de AWS.
    *   Abrir puertos `80` (HTTP) y `443` (HTTPS) a `0.0.0.0/0` (Internet).
3.  Asignar una **Elastic IP** (IP estática) para evitar que la dirección cambie al reiniciar.

### 2. Instalación de Dependencias
Conectarse vía SSH e instalar Docker y Tailscale:

```bash
# Actualizar sistema e instalar Docker
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose -y

# Habilitar Docker
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
```

### 3. Capa de Seguridad (VPN con Tailscale)
Tailscale permite crear una red privada virtual (Mesh VPN). Esto asegura que **solo dispositivos autorizados** puedan acceder al Editor de n8n, mientras que los Webhooks siguen siendo públicos.

```bash
# Instalar Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# Iniciar y autenticar (Sigue el link que aparecerá en consola)
sudo tailscale up
```
*Una vez conectado, obtendrás una IP dentro del rango `100.x.x.x` que usarás en la configuración de Nginx.*

### 4. Configuración del Entorno

Crea el directorio y los archivos de configuración:

```bash
mkdir -p ~/n8n/vhost.d
cd ~/n8n
touch docker-compose.yml
```

#### A. Archivo `docker-compose.yml`
Este archivo levanta 3 servicios: n8n, Nginx (Proxy) y Acme Companion (SSL automático).

> **Nota:** Reemplaza `TU_IP_ELASTICA` con la IP pública de tu EC2 y genera una `ENCRYPTION_KEY` segura. Reemplaza también `xxx.x.x.x`.

```yaml
services:
  nginx-proxy:
    image: jwilder/nginx-proxy
    container_name: nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - ./certs:/etc/nginx/certs
      - ./vhost.d:/etc/nginx/vhost.d
      - ./html:/usr/share/nginx/html
    restart: unless-stopped

  acme:
    image: nginxproxy/acme-companion
    environment:
      - DEFAULT_EMAIL=tu_email@ejemplo.com
      - NGINX_PROXY_CONTAINER=nginx-proxy
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./certs:/etc/nginx/certs
      - ./vhost.d:/etc/nginx/vhost.d
      - ./html:/usr/share/nginx/html
    depends_on: [nginx-proxy]
    restart: unless-stopped

  n8n:
    image: n8nio/n8n:latest
    environment:
      - VIRTUAL_HOST=TU_IP_ELASTICA.sslip.io
      - LETSENCRYPT_HOST=TU_IP_ELASTICA.sslip.io
      - VIRTUAL_PORT=5678
      - N8N_HOST=TU_IP_ELASTICA.sslip.io
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://TU_IP_ELASTICA.sslip.io/
      - N8N_EDITOR_BASE_URL=https://TU_IP_ELASTICA.sslip.io/
      - N8N_ENCRYPTION_KEY=GENERA_UNA_CLAVE_RANDOM_AQUI
      - NODE_ENV=production
      - TZ=America/Santiago
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped
    ports:
      - "xxx.x.x.x:5678:5678"

volumes:
  n8n_data:
```
También, al abrir la instancia en tu dispositivo autorizado, inmediatamente puedes abrir el puerto local 5678 y conectarte al contenedor en la instancia. 

### ⚠️ Consideración sobre DNS Dinámico (`sslip.io`)
Esta arquitectura utiliza `sslip.io` para facilitar el despliegue de HTTPS sin necesidad de comprar un dominio. Se debe notar que este servicio expone visualmente la dirección IP del servidor en la URL (`https://IP-DEL-SERVIDOR.sslip.io`), lo que facilita la identificación del objetivo para un atacante potencial.

**🛡️ Estrategia de Mitigación (Defensa en Profundidad):**
A pesar de la exposición de la IP, el riesgo de intrusión es mínimo debido a las capas de seguridad implementadas:
1.  **AWS Security Groups:** El firewall de nube bloquea todos los puertos excepto 80/443 (Web). **Recordar que el puerto 22 (SSH) se mantiene cerrado permanentemente** en producción, ya que el acceso administrativo se realiza exclusivamente a través del túnel encriptado de Tailscale.
2.  **Nginx Whitelisting:** Incluso si un atacante conoce la IP, el proxy inverso rechaza cualquier conexión al panel administrativo que no provenga de la red VPN (Tailscale).

**✅ Path to Production (Dominio Propio):**
Esta guía está diseñada para ser agnóstica del dominio, sin embargo, la idea es que finalmente se aplique al setup la solución a continuación:

Para un entorno productivo definitivo ocultando la IP detrás de un CDN (como Cloudflare), simplemente debes:
1.  Adquirir un dominio propio.
2.  Reemplazar toda referencia a `sslip.io` por tu dominio en el archivo `docker-compose.yml`. También hacer el reemplazo del nombre del archivo dentro de `vhost.d/`. Para niveles serios de produccion **se DEBE contar con dominio propio**. 
3.  Reiniciar los contenedores para que Let's Encrypt genere el nuevo certificado.

#### B. Archivo de Seguridad Nginx (`vhost.d`)
Aquí reside la magia de la seguridad. Bloqueamos todo el tráfico al editor, excepto el que viene de la VPN (Tailscale) o Localhost (nota: para acceder desde Localhost hay que contar con las credenciales de la instancia y mantenerla abierta en la terminal).<br>
Archivo: `vhost.d/TU_IP_ELASTICA.sslip.io`. 

*Reemplazar los `x` con tus valores*. 
```nginx
# --------------------------------------------------------
# 🛡️ LISTA BLANCA (ACCESO AL EDITOR)
# --------------------------------------------------------
# Permitir rango de Tailscale (Tu red privada segura como muestran las x)
allow xxx.xx.x.x/xx; 

# Permitir redes internas de Docker (las x hacen referencia a tus direcciones)
allow xxx.x.x.x; 
allow xxx.xx.x.x/xx;
allow xx.x.x.x/x;

# --------------------------------------------------------
# ⛔ REGLA POR DEFECTO
# --------------------------------------------------------
# Si no es tu VPN, BLOQUEAR acceso (Error 403 Forbidden)
deny all;

# --------------------------------------------------------
# 🌍 EXCEPCIONES PÚBLICAS (WEBHOOKS)
# --------------------------------------------------------
# Permitir que servicios externos (Shopify, Stripe, Meta) envíen datos (editar según la necesidad)
location ~ ^/(webhook|webhook-test) {
    allow all; 
    proxy_pass http://n8n:5678;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

# Callback de OAuth2 (Para conectar Google, Slack, etc. También editar según la necesidad) 
location ~ ^/rest/oauth2-credential/callback {
    allow all;
    proxy_pass http://n8n:5678;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```
**Importante:** Después de configurar Tailscale y el archivo de seguridad de Nginx (`vhost.d/....`) **ya no es necesario tener activo el puerto 22**, ya que contarás con el túnel seguro hecho con Tailscale entre tu dispositivo y la instancia. 

### 5. Despliegue Final
```bash
docker-compose up -d
```
En unos minutos, el contenedor `acme` generará los certificados SSL y podrás acceder a `https://TU_IP_ELASTICA.sslip.io`.

---

## 🧩 Componentes Clave Explicados

### 🔗 ¿Qué es sslip.io?
`sslip.io` es un servicio de DNS dinámico. Convierte cualquier dirección IP en un nombre de dominio válido.
*   **Funcionamiento:** `1.2.3.4.sslip.io` resuelve a la IP `1.2.3.4`.
*   **Ventaja:** Nos permite obtener un **Certificado SSL (HTTPS) válido** con Let's Encrypt sin necesidad de comprar un dominio `.com` ni configurar registros DNS manuales. Ideal para infraestructuras ágiles y entornos de desarrollo/producción privados.

### 🔒 ¿Por qué Tailscale?
Tailscale crea una malla de red encriptada (WireGuard) sobre internet.
*   **Seguridad:** Al configurar Nginx para permitir solo la IP `xxx.xx.x.x/xx`, hacemos que el panel de administración de n8n sea **invisible para internet**.
*   **Acceso:** Solo los dispositivos con Tailscale instalado y autenticado en tu cuenta pueden ver el editor. Si un hacker intenta entrar a tu URL, recibirá un error `403 Forbidden`, pero tus webhooks seguirán funcionando públicamente.

---

## 📊 Análisis Comparativo: AWS Self-Hosted vs n8n Cloud (SaaS)

La decisión de usar infraestructura propia (AWS) versus el servicio en la nube de n8n se basa en **costos, control y escalabilidad**. El modelo SaaS cobra por "ejecución", penalizando los flujos complejos o de alto volumen.<br>
*Comentario: Créanme que utilizar el Saas de n8n con webhooks de aplicaciones que no ocupan ningún *debouncer* les será una pesadilla, por el hecho de tener límite de ejecuciones.*

### Tabla de Costos y Capacidad

| Característica | n8n Cloud (Pro Plan) | AWS EC2 (t3.small) | AWS EC2 (t3.medium) |
| :--- | :--- | :--- | :--- |
| **Costo Mensual** | ~€50 EUR ($55 USD) | **~$15 USD** | ~$30 USD |
| **Ejecuciones Mensuales** | Límite de 10.000 | **∞ Infinitas** | **∞ Infinitas** |
| **Concurrencia (Paralelo)** | 5 a 10 máx. | **~10 - 15** (Estimado) | **~25 - 40** (Estimado) |
| **Memoria RAM** | Compartida | 2 GB Dedicados | 4 GB Dedicados |
| **Timeout de Ejecución** | Limitado (x mins) | Ilimitado | Ilimitado |
| **Control de Datos** | Servidores n8n (Alemania) | Tu VPC Privada | Tu VPC Privada |

### Análisis de Rendimiento (Benchmark)
*   **Instancia Actual (t3.small):** Con 2 vCPU y 2GB de RAM, esta instancia es capaz de manejar flujos de IA y automatización estándar con una concurrencia superior al plan "Pro" de n8n, por un **25% del costo**.
*   **Escalabilidad Vertical:** Si el negocio escala y necesitamos procesar miles de webhooks por minuto, simplemente cambiamos el tipo de instancia a una **t3.medium** o **c5.large** (Compute Optimized). En AWS, escalar es cuestión de un reinicio; en SaaS, implica saltar a planes "Enterprise" de cientos de dólares.

### Conclusión
Esta arquitectura **Self-Hosted** no solo reduce costos operativos drásticamente, sino que elimina el "Vendor Lock-in" y proporciona soberanía total sobre los datos de los clientes y la lógica del negocio.
### Visualización del funcionamiento 

#### 🔐 Acceso a la instancia 
**Con el dispositivo dentro del túnel seguro (Tailscale activado):** Se puede acceder a la instancia desde la terminal, posterior a la deshabilitación del puerto 22 en la consola AWS. 

<img src="./assets/EC2_with_tailscale.png" width="600" /><br>
**Desde un dispositivo fuera del túnel seguro (sin Tailscale activado):** Tras desactivar Tailscale o acceder desde otro dispositivo que no forma parte del túnel seguro, incluso teniendo la `llave.pem`, la instancia no será accesible. 

<img src="./assets/EC2_without_tailscale.png" width="600" />

#### ⚡ Acceso al editor<br>
**Con el dispositivo autorizado dentro del túnel seguro:** El editor se abrirá al visitar la `url` generada con la `ip_elástica`. 

<img src="./assets/editor_with_tailscale.png" width="600" />

**Con cualquier otro dispositivo (fuera del túnel de Tailscale):** El editor jamás podrá abrirse desde otro dispositivo que no esté autorizado en la *whitelist de nginx* y que no forme parte del túnel seguro. 

<img src="./assets/editor_without_tailscale.png" width="600" />
