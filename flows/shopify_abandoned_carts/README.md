# 🛒 Shopify Abandoned Checkout Recovery System via WhatsApp

Este proyecto es una solución de ingeniería robusta diseñada para recuperar ventas perdidas en e-commerce (Shopify) mediante automatización de marketing directo.

A diferencia de las soluciones estándar de "email marketing", este sistema utiliza **n8n** y **PostgreSQL (Supabase)** para orquestar un motor de estados (`State Machine`) que gestiona el ciclo de vida del checkout. Permite detectar abandonos, generar enlaces permanentes (*permalinks*) con descuentos únicos y atribuir la conversión final con precisión, todo a través de la API de **WhatsApp Business**.

---

## 🚀 Características Principales

- **Gestión de Estados (State Machine):** Lógica SQL avanzada para clasificar checkouts en `pending`, `sent`, `purchased` y `recovered`.
- **Anti-Spam & Deduplicación:** Algoritmos `UPSERT` que previenen envíos duplicados y reconocen si un usuario está retomando un checkout antiguo (cacheado) o iniciando uno nuevo.
- **Permalinks Dinámicos:** Generación de enlaces de "One-Click Checkout" que reconstruyen el carrito exacto del usuario y aplican un cupón de descuento de un solo uso.
- **Atribución de Ventas:** Sistema de *tracking* que diferencia entre una compra orgánica (`recovered = 0`) y una recuperada por la campaña (`recovered = 1`).
- **Infraestructura:** Orquestado en n8n con persistencia de datos en Supabase (PostgreSQL).

---

## ⚙️ Guía de Configuración Inicial

Para desplegar este sistema, necesitas configurar las credenciales en Shopify y Meta (WhatsApp).

### 1. Configuración Shopify App (Admin API)
Para que n8n pueda leer los checkouts y las órdenes, debes crear una "Custom App":

1.  Ve a tu panel de Shopify: **Settings > Apps and sales channels > Develop apps**.
2.  Haz clic en **"Create an app"** y asigna un nombre (ej: `n8n-automation`).
3.  En **Configuration > Admin API integration**, selecciona los siguientes permisos (Scopes):
    *   `read_orders` / `write_orders` (Para detectar compras).
    *   `read_checkouts` (Para detectar abandonos).
    *   `read_customers` (Para asociar datos del cliente).
    *   `read_price_rules` / `write_price_rules` (Para generar cupones dinámicos).
    *   `read_discounts` / `write_discounts`.
4.  Haz clic en **Save** y luego en **Install app**.
5.  **IMPORTANTE:** Copia el **Admin API access token** (empieza con `shpat_...`). Esta será tu credencial en n8n.

### 2. Configuración WhatsApp Business API
Para enviar plantillas de marketing:

1.  Accede a [Meta for Developers](https://developers.facebook.com/).
2.  Crea una app de tipo "Business" y agrega el producto **WhatsApp**.
3.  Verifica antes tu negocio/empresa con Meta. Este paso es **CRUCIAL**.
4.  Debes agregar un número a la Whatsapp business API (cloud), activarlo y verificarlo. **Este paso también es crucial**.
5.  En el **WhatsApp Manager**, ve a la sección de **Plantillas (Templates)**.
6.  Crea una nueva plantilla de categoría **Marketing**.
    *   *Ejemplo de cuerpo:* "Hola {{1}}, notamos que dejaste productos en tu carrito. Completa tu compra aquí con un 10% OFF: {{2}}"
    *   Asegúrate de configurar el botón o la variable `{{2}}` para recibir el *Permalink*.
7.  Obtén tu `Access Token`, `Phone Number ID` y `WhatsApp Business Account ID`.

---

## 🗄️ Esquema de Base de Datos (Supabase)

El sistema utiliza una tabla relacional en PostgreSQL para mantener la integridad de los datos y evitar condiciones de carrera.
*Evita usar google sheets, ya que una tienda grande (200-300 interacciones diarias) puede resultar en lentitud e ineficacia (consultas en sheets toman segundos, mientras que las consultas en postgres se miden en milisegundos).*

### Tabla: `abandoned_checkouts`

| Columna | Tipo | Descripción |
| :--- | :--- | :--- |
| `checkout_id` | `int8` | **Primary Key**. ID único del checkout en Shopify. |
| `checkout_token` | `text` | Token identificador para la construcción de URLs. |
| `customer_id` | `int8` | ID del cliente en Shopify. |
| `customer_name` | `text` | Nombre para personalización del mensaje. |
| `customer_phone` | `text` | Teléfono normalizado (E.164) para envío de WhatsApp. |
| `customer_email` | `text` | Email de respaldo. |
| `total_price` | `numeric` | Valor total del carrito abandonado. |
| `discount` | `text` | Código de descuento generado (si aplica). |
| `checkout_url` | `text` | URL original del checkout. |
| `line_items` | `jsonb` | JSON con el detalle de productos (para reconstruir el carrito). |
| `updated_at` | `timestamptz` | Última actualización del registro. |
| `created_at` | `timestamptz` | Fecha de creación del registro. |
| `status` | `text` | Estado del flujo: `pending`, `sent`, `purchased`. |
| `recovered` | `text` | Bandera de éxito: `1` (Recuperado con bot), `0` (Orgánico). |

---

## 🔄 Lógica del Workflow (Arquitectura)

El sistema se divide en tres procesos orquestados:

### 1. Ingesta y Clasificación (Real-time)
*   **Trigger:** Webhooks de Shopify (`Checkout Created`, `Checkout Updated`).
*   **Lógica SQL:** Se utiliza una sentencia `UPSERT` en Supabase.
    *   Si el checkout es nuevo → Se inserta con estado `pending`.
    *   Si es un *permalink* (el usuario hizo clic en el enlace del bot) → Se reconoce para no volver a enviar campaña.
    *   Si es un checkout "cacheado" (antiguo que se reactiva) → Se actualiza la fecha y se mantiene la coherencia del estado (dependiendo del tiempo de abandono limpia el status o lo mantiene).

### 2. Motor de Recuperación (Cron Job - Cada 1 Hora)
*   **Filtrado:** Consulta a base de datos buscando registros que cumplan:
    *   `status` = 'pending'
    *   `updated_at` > 30 minutos (abandono confirmado).
    *   Tiene número de teléfono válido.
*   **Generación de Oferta:**
    *   Crea un **Permalink** hacia el carrito reconstruido.
    *   Genera un cupón de descuento único (Prefijo fijo + Sufijo aleatorio) vía API de Shopify.
*   **Acción:** Envía el mensaje de WhatsApp Template.
*   **Update:** Marca el registro como `status` = 'sent'.

### 3. Atribución y Limpieza (Post-Compra)
*   **Trigger:** Webhook de Shopify (`Order Paid`).
*   **Lógica de Cruce:**
    *   Busca si el `checkout_id` de la orden existe en nuestra base de datos.
    *   Si existe y tenía estado `sent` → Marca `recovered` = '1' (Éxito del bot 🤖).
    *   Si existe y tenía estado `pending` → Marca `recovered` = '0' (Compra orgánica).
    *   Actualiza el estado final a `purchased` para detener cualquier futuro envío de mensajes.

---

## 🛠️ Stack Tecnológico

*   **Orquestador:** n8n (Self-Hosted + aws setup documentado en el root directory).
*   **Base de Datos:** Supabase (PostgreSQL).
*   **E-commerce:** Shopify Admin API (GraphQL/REST).
*   **Mensajería:** WhatsApp Business API (Cloud API).

---

## ⚠️ Notas de Seguridad y Producción

*   **Manejo de Secretos:** Las credenciales de Shopify y Meta deben estar almacenadas en las variables de entorno de n8n o en el gestor de credenciales, nunca *hardcodeadas* en los nodos HTTP.
*   **Políticas de Meta:** Asegúrate de que tu plantilla de marketing cumpla con las políticas de comercio de WhatsApp para evitar baneos de número.
*   **Cloud setup:** Revisa la guía del setup de la infraestructura en el root directory. 
*   **Idempotencia:** El flujo está diseñado para ser idempotente; múltiples webhooks del mismo evento no generarán mensajes duplicados gracias a la lógica de base de datos.
