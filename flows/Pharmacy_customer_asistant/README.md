# 💊 AI Pharmaceutical Assistant with Semantic ETL & RAG

Este proyecto implementa un agente de inteligencia artificial avanzado para la atención al cliente en el sector farmacéutico. A diferencia de los chatbots tradicionales, este sistema no alucina inventario ni expone datos sensibles; utiliza un motor de **ETL Semántico en tiempo real** para consultar una base de datos de +8.000 productos con precisión quirúrgica, optimizando el uso de *tokens* y garantizando respuestas factuales.

El agente es capaz de interpretar texto, audio e imágenes (fotos de cajas de medicamentos) para consultar stock, precios y principios activos, además de responder dudas normativas (Términos y Condiciones, Devoluciones) mediante técnicas de RAG (*Retrieval-Augmented Generation*).

---

## 🚀 Características Clave

- **ETL Semántico en Tiempo Real:** Estrategia personalizada de búsqueda en dos fases (`Include Tool` -> `Get Matching Rows`) que permite consultar grandes volúmenes de datos (8k+ filas) sin desbordar la ventana de contexto del LLM.
- **Multimodalidad:** Procesamiento de **Imágenes** (OCR/Visión para identificar medicamentos en fotos) y **Audio** (Transcripción de voz a texto).
- **RAG (Retrieval-Augmented Generation):** Base de conocimientos vectorial para responder preguntas sobre políticas internas sin alucinaciones.
- **Rate Limiting & Anti-Abuse:** Sistema de control de cuotas diario por usuario, gestionado en base de datos para prevenir sobrecostos de API.
- **Normalización Inteligente:** El agente corrige errores ortográficos del usuario ("iboprofeno" -> "ibuprofeno") antes de realizar consultas SQL.

---

## 🛠️ Arquitectura y Tech Stack

El sistema está orquestado en **n8n** como *backend low-code*, integrando servicios de alto rendimiento:

| Componente | Tecnología | Función |
| :--- | :--- | :--- |
| **Orquestador** | ⚡ **n8n** (Self-Hosted) | Lógica de negocio, enrutamiento de mensajes y gestión de herramientas. |
| **Cerebro (LLM)** | 🧠 **OpenAI (GPT-4o mini)** | Razonamiento del agente y llamadas a funciones (Function Calling). |
| **Base de Datos** | 🐘 **Supabase (PostgreSQL)** | Persistencia de inventario, logs de chat y límites de usuarios. |
| **Vector DB** | 🌲 **Pinecone** | Almacenamiento de embeddings para RAG (Políticas y preguntas frecuentes). |
| **Frontend/Canal** | 📱 **Telegram / WhatsApp** | Interfaz de usuario final. |
| **Lenguaje** | 🟨 **JavaScript** | Lógica de pre-procesamiento y manipulación de datos en nodos Code. |

---

## 🧠 Lógica del Agente (Deep Dive)

El corazón del sistema es un nodo **AI Agent** en n8n equipado con un *System Prompt* robusto y herramientas personalizadas.

### 1. Estrategia de Búsqueda de Medicamentos (ETL Semántico)
Para evitar pasar 8.000 filas al contexto del LLM (lo cual sería lento y costoso), se diseñó un flujo de dos pasos:

1.  **Fase 1: `include_tool` (Broad Search):**
    *   El agente extrae el término clave (ej: "paracetamol").
    *   Ejecuta una búsqueda difusa (*fuzzy search*) en la base de datos sobre las columnas `nombre_normalizado` y `principio_activo`.
    *   **Retorno:** Devuelve solo los *matches* encontrados (ej: "paracetamol", "paracetamol compuesto") sin los detalles de stock ni precio.

2.  **Fase 2: `get_matching_rows` (Precise Retrieval):**
    *   Con los términos validados en la fase 1, el agente solicita los datos completos.
    *   Realiza una consulta SQL específica (`SELECT * FROM inventario WHERE ...`).
    *   **Resultado:** El LLM recibe solo las 5-10 filas relevantes con precio y stock, permitiéndole responder: *"Sí, tenemos Paracetamol de 500mg a $1.990"*.

### 2. Búsqueda por Categorías (`Consult categoria`)
Si el usuario pregunta algo genérico (ej: *"Tengo dolor de cabeza"*), el agente:
1.  Consulta una tabla auxiliar `categorias_normalizadas`.
2.  Identifica la categoría correcta (ej: "Analgesicos y Antiinflamatorios").
3.  Verifica si la categoría tiene demasiados productos (>50). Si es así, pide al usuario ser más específico para no saturar la respuesta.

### 3. Base de Conocimiento (RAG)
Para preguntas como *"¿Cómo devuelvo un producto?"*:
*   El agente utiliza la herramienta de **Knowledge Base**.
*   Convierte la pregunta en *embeddings* (`text-embedding-3-small`).
*   Busca similitud semántica en **Pinecone**.
*   Recupera el fragmento de texto de las políticas y genera la respuesta.

---

## 🗄️ Esquema de Base de Datos (Supabase)

El sistema utiliza tres tablas principales para operar.

### Tabla 1: `inventario_farmacia` (Productos)
Consiste en la tabla general de stock. 
| Columna | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `int4` | PK. Identificador único. |
| `nombre` | `text` | Nombre comercial del producto. |
| `nombre_normalizado` | `text` | Nombre en minúsculas y sin tildes para búsqueda. |
| `principio_activo` | `text` | Componente activo (ej: Ibuprofeno). |
| `categoria` | `text` | Categoría terapéutica. |
| `precio_mercado` | `numeric` | Precio de lista. |
| `precio_farmacia` | `numeric` | Precio oferta. |
| `requiere_receta` | `bool` | Si exige receta retenida. |
| `stock` | `int4` | Cantidad disponible. |

### Tabla 2: `categorias_stats` (Optimización)
Tabla resumen para consultas rápidas de categorías.
| Columna | Tipo | Descripción |
| :--- | :--- | :--- |
| `categoria_normalizada` | `text` | Nombre de la categoría limpio. |
| `cantidad_productos` | `int4` | Conteo de SKUs en esa categoría. |

### Tabla 3: `user_limits` (Rate Limiting)
Tabla de registro para rate limit. 
| Columna | Tipo | Descripción |
| :--- | :--- | :--- |
| `user_phone` | `text` | PK. Identificador del usuario (Teléfono). |
| `message_count` | `int4` | Contador de mensajes enviados hoy. |
| `last_reset` | `date` | Fecha del último reinicio de contador. |

---

## 🛡️ Seguridad y Control de Flujo (Rate Limiting)

Para proteger la infraestructura de abusos y costos excesivos de OpenAI:

1.  **Middleware de Verificación:** Antes de invocar al Agente IA, cada mensaje pasa por un nodo lógico.
2.  **Chequeo de Cuota:** Consulta la tabla `user_limits`.
    *   Si `message_count < LIMITE_DIARIO`: Pasa al agente -> Incrementa contador -> Responde.
    *   Si `message_count >= LIMITE_DIARIO`: **Corta el flujo**. Envía un mensaje estático (gratis) vía Telegram/WhatsApp informando que se alcanzó el límite diario.
3.  **Reset Automático:** Un Cron Job en n8n ejecuta un script SQL a las 00:00 hrs para reiniciar los contadores.

---

## 📸 Flujo de Visión (Análisis de Imágenes)
Cuando el usuario envía una foto:
1.  El router detecta que el mensaje contiene una imagen.
2.  Envía la imagen a **GPT-4o Vision**.
3.  Prompt de Visión: *"Extrae el nombre del medicamento y principio activo de esta caja. Responde solo en formato JSON"*.
4.  El JSON resultante se inyecta en el flujo de texto como si el usuario hubiera escrito el nombre, activando el **ETL Semántico** automáticamente.

---

## 📂 Estructura del Proyecto en n8n
El sistema se compone de un flujo "Padre" y varios flujos "Herramienta":

*   `Main_Agent_Flow`: Maneja el input de Telegram, Rate Limiting, Router de Imagen/Texto y el Nodo AI Agent.
*   `Tool_Include_Search`: Sub-flujo que ejecuta la búsqueda difusa en SQL.
*   `Tool_Get_Rows`: Sub-flujo que recupera la data dura de las filas seleccionadas.
*   `Tool_Consult_Category`: Sub-flujo para recomendación por categorías.

---

*Este proyecto demuestra la capacidad de crear arquitecturas de IA complejas, eficientes y económicamente viables, solucionando el problema del "Context Window" mediante ingeniería de datos inteligente.*
