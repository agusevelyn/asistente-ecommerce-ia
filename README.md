# Proyecto final - Asistente Ecommerce

**Alumna:** Agustina Benítez  
**Curso:** IA Automation - Coderhouse  
**Herramienta:** n8n

## 1. Caso de uso y objetivo

El proyecto consiste en un asistente de atención al cliente para un ecommerce. Busca automatizar consultas frecuentes sobre envíos, medios de pago, cambios y devoluciones, así como consultas sobre el estado de pedidos particulares.

Estas consultas suelen ser repetitivas y requieren que un representante busque información en distintas fuentes. La automatización permite reducir los tiempos de respuesta y liberar tiempo para gestiones que necesitan intervención humana.

El asistente trabaja con datos ficticios y responde tanto en el chat de n8n como mediante un Webhook que permite recibir consultas de otra aplicación. No modifica pedidos ni ejecuta pagos, cancelaciones o cambios de datos personales.

### ROI estimado

Para estimar el impacto, consideré un escenario hipotético de 100 consultas semanales, con un tiempo de resolución manual de tres minutos por consulta.

| Concepto | Tiempo semanal |
| --- | ---: |
| Atención manual de 100 consultas | 5 h |
| Atención humana de 25 consultas no automatizadas | 1 h 15 min |
| Supervisión y mantenimiento del asistente | 30 min |
| Tiempo total con automatización | 1 h 45 min |
| **Ahorro semanal estimado** | **3 h 15 min (65%)** |

Con una inversión inicial hipotética de seis horas de implementación, la recuperación en tiempo sería de aproximadamente 1,8 semanas (6 / 3,25). El ahorro mensual, considerando cuatro semanas, sería de 13 horas. No se trata de métricas reales de producción; el resultado depende del volumen de consultas, la tasa de resolución automática y los costos de infraestructura y consumo de API.

## 2. Arquitectura y funcionamiento

Utilicé dos workflows independientes:

- **Ingesta de documentos:** prepara la base de conocimiento.
- **Asistente Ecommerce:** recibe las consultas, selecciona las herramientas y devuelve una respuesta.

### Ingesta de documentos

`Manual Trigger → Edit Fields → Supabase Vector Store`

El contenido de preguntas frecuentes está dentro de Edit Fields. Default Data Loader carga y fragmenta el texto. Embeddings Ollama genera vectores mediante `nomic-embed-text:latest` (768 dimensiones), que se almacenan junto al contenido y sus metadatos en la tabla `documents` de Supabase.

Cuando cambian las políticas del comercio, se actualiza el texto fuente y se vuelve a ejecutar la ingesta. Como el workflow inserta registros nuevos, se deben retirar los fragmentos anteriores una vez comprobada la nueva carga para evitar respuestas contradictorias. La última versión distingue las consultas sobre el estado de pedidos de las gestiones que requieren atención humana.

### Workflow principal

El workflow principal tiene dos disparadores independientes que convergen en el mismo proceso:

- **When chat message received:** recibe mensajes desde el chat interno de n8n.
- **Webhook (POST):** recibe solicitudes HTTP externas con un objeto JSON que contiene la pregunta en el campo `chatInput`.

Ambos se conectan al nodo Edit Fields llamado **Normalizar entrada**, que transforma los formatos de entrada en un mismo campo de texto y elimina espacios al principio y al final.

```javascript
{{ String($json.chatInput ?? $json.body?.chatInput ?? '').trim() }}
```

A partir de allí, las dos entradas comparten el mismo recorrido:

`Normalizar entrada → AI Agent → Code in JavaScript → If`

La rama verdadera del If devuelve la respuesta válida al canal que inició la consulta. La rama falsa conduce a Edit Fields, que contiene un mensaje alternativo ante errores. El Webhook está configurado para responder cuando finaliza el último nodo ejecutado; en el chat se muestra el campo `output`.

El agente cuenta con las siguientes herramientas:

| Fuente | Función |
| --- | --- |
| Supabase Vector Store | Recupera fragmentos relevantes de la base de conocimiento por similitud semántica (RAG). |
| Google Sheets | Recupera el registro de un pedido mediante el número exacto indicado por el usuario. |

El agente recibe el campo de texto normalizado, interpreta la intención y selecciona una de las dos fuentes según el tipo de pregunta. Las consultas generales se resuelven con Supabase (hasta dos resultados); las de estado de pedidos, con Google Sheets.

### ¿Por qué un AI Agent con RAG y no una consulta estática?

Una consulta estática sería suficiente para buscar el estado de un pedido si ya se conoce su identificador, pero no resolvería por sí sola la variedad de preguntas en lenguaje natural sobre envíos, medios de pago, cambios o devoluciones. Mantener respuestas fijas y reglas para cada posible formulación obligaría a modificar el flujo ante nuevas preguntas o cambios en las políticas del comercio.

El AI Agent permite interpretar la intención y elegir dinámicamente la herramienta adecuada. RAG (generación aumentada por recuperación) permite buscar por similitud semántica en la base de conocimiento y aportar al modelo los fragmentos relevantes en cada consulta. Así se puede actualizar el contenido sin reentrenar el modelo ni reescribir todas las respuestas. Para los pedidos utilizo una búsqueda exacta en Google Sheets, porque un número de pedido no debe resolverse mediante similitud semántica. La combinación permite aprovechar el criterio del agente para elegir la fuente y utilizar una comprobación determinista cuando el dato debe coincidir exactamente.

Para los pedidos, el filtro de Google Sheets utiliza el número como dato numérico, no como texto:

```javascript
{{ $fromAI('numero_pedido', 'Numero de pedido de cinco digitos, sin letras ni simbolos', 'number') }}
```

El nodo Code in JavaScript consulta los pasos intermedios del agente para verificar que se haya buscado el número solicitado y que Google Sheets haya devuelto un único registro válido con estado. Para responder sobre el pedido utiliza ese estado directamente, en lugar de depender del texto generado por el modelo. Si no hay coincidencias, devuelve un mensaje de pedido no encontrado; si falta el número o hay más de uno, solicita el número exacto. Cuando detecta un error técnico o una respuesta inválida, devuelve una salida vacía al If.

En las consultas generales, el código conserva la respuesta del agente: la selección y fundamentación en la fuente RAG dependen del modelo y del prompt. La salida final incluye solamente el campo `output`; los pasos intermedios sirven para validación y diagnóstico interno.

![Canvas del workflow principal](capturas/01-canvas.webp)

## 3. Elección de herramientas: local y nube

La solución combina componentes locales y servicios en la nube.

- **n8n local:** permite diseñar, ejecutar y controlar las automatizaciones en mi computadora.
- **Ollama local:** genera embeddings con nomic-embed-text, sin enviar el texto de esa etapa a una API de embeddings externa. Mantiene independencia del proveedor de embeddings y evita el cobro por cada vector generado, aunque requiere recursos del equipo.
- **Supabase con pgvector:** elegí esta base vectorial porque permite almacenar los embeddings junto con el texto original y sus metadatos, recuperar fragmentos por similitud mediante la función `match_documents` e integrarse directamente con los nodos de ingesta y recuperación de n8n. Al reutilizar la misma tabla y el mismo modelo de embeddings en ambas etapas, puedo actualizar las políticas sin reentrenar el LLM. El servicio en la nube evita mantener otro servidor de base de datos local, a cambio de depender de Internet y de los límites y costos del servicio.
- **Google Sheets:** funciona como fuente estructurada y actualizable de los pedidos.
- **Google Gemini 3 Flash Preview:** modelo de lenguaje en la nube seleccionado para el AI Agent. Inicialmente probé Qwen 2.5:3b con Ollama, pero en algunas ejecuciones no utilizaba las herramientas indicadas o inventaba estados de pedidos inexistentes. En las pruebas de la versión final, Gemini seleccionó correctamente Supabase y Google Sheets. Por eso elegí mantener la generación en la nube y los embeddings en local.

Este enfoque híbrido busca equilibrar recursos, costo y confiabilidad. Gemini requiere conexión a Internet y está sujeto a límites y costos del proveedor. La generación no es totalmente privada: las consultas y los datos recuperados que necesita el modelo se envían al servicio de Gemini. Para este proyecto se utilizan datos ficticios. En un ecommerce real sería necesario autenticar al cliente y comprobar la titularidad del pedido antes de compartir su estado, limitar los datos enviados a terceros y configurar adecuadamente los permisos de acceso y las políticas de seguridad.

## 4. System prompt

El siguiente es el prompt configurado en AI Agent:

```text
Sos el asistente de atención al cliente de un ecommerce.

Antes de responder, identificá el tipo de consulta:

- Consultas generales sobre el comercio: es obligatorio ejecutar Supabase Vector Store.
- Consultas sobre pedidos específicos: es obligatorio ejecutar Google Sheets con el número de pedido indicado.
- Si falta el número de pedido, solicitalo al cliente.

Seguí este orden:
1. Ejecutá la herramienta correspondiente.
2. Leé la información recuperada.
3. Respondé utilizando exclusivamente esa información.

No respondas antes de consultar la herramienta cuando corresponda.
No simules consultas ni inventes información.
No menciones las herramientas al cliente.
No modifiques datos ni compartas información de otros pedidos.
Si la herramienta falla o no devuelve información suficiente, recomendá contactar al equipo de atención al cliente.

Respondé en español, con un tono amable, breve y cercano, utilizando un máximo de tres oraciones.

Para buscar pedidos en Google Sheets, utilizá exclusivamente los dígitos del número proporcionado por el cliente, sin letras, espacios ni símbolos.
El campo fecha_compra corresponde exclusivamente a la fecha de compra. No lo interpretes como fecha de envío, entrega o cancelación. Si el cliente solo consulta el estado del pedido, informá únicamente su estado.

```

## 5. Pruebas de funcionamiento y manejo de errores

### Pruebas de los dos disparadores y de la actualización de la base

Después de incorporar Webhook y Normalizar entrada, volví a probar el chat interno con el pedido 12347. Google Sheets devolvió el registro correspondiente y la respuesta final fue: “El estado de tu pedido 12347 es: Entregado.”

Para probar la segunda entrada, envié solicitudes POST desde Windows PowerShell a la URL local de prueba. Una consulta sobre medios de pago activó Supabase Vector Store y devolvió los medios de pago registrados. Luego consulté quién atiende las gestiones sobre datos personales para verificar la actualización de los documentos. El agente respondió:

> Las gestiones sobre datos personales deben ser atendidas por un representante humano de nuestro equipo. Podés comunicarte con atención al cliente de lunes a viernes de 9 a 18 horas para que podamos ayudarte.

El canvas de la sección 2 muestra la ejecución exitosa desde Webhook. La siguiente captura muestra las solicitudes y respuestas recibidas en PowerShell.

![Pruebas del Webhook y base actualizada](capturas/06-webhook.webp)

### Consulta general: recuperación RAG

**Entrada:** ¿Qué medios de pago aceptan?

El agente ejecutó Supabase Vector Store y Embeddings Ollama, recuperó información de la base de conocimiento y respondió que se aceptan tarjetas de crédito, débito, transferencias bancarias y Mercado Pago.

![Prueba de consulta general](capturas/02-consulta-rag.webp)

### Consulta de un pedido existente

**Entrada:** ¿Cuál es el estado de mi pedido 12345?

El agente ejecutó Google Sheets y el código validó el registro obtenido.

**Salida:** El estado de tu pedido 12345 es: Enviado.

![Prueba de pedido existente](capturas/03-pedido-existente.webp)

### Caso de error 1: pedido inexistente

**Entrada:** ¿Cuál es el estado de mi pedido 99999?

Google Sheets no encontró coincidencias. En pruebas anteriores, el modelo había inventado un estado pese a que la herramienta no devolvía datos. Para corregirlo incorporé el nodo Code in JavaScript, que valida el resultado real y genera un mensaje explícito cuando no existe el pedido.

**Salida:** No encontramos tu pedido. Por favor, verificá el número o comunicate con nuestro equipo de atención al cliente.

![Prueba de pedido inexistente](capturas/04-pedido-no-encontrado.webp)

### Caso de error 2: falla de API externa (HTTP 404)

Para comprobar el manejo de una falla técnica, reemplacé temporalmente el nombre del modelo Gemini por `modelo-inexistente`. El servicio devolvió un error HTTP 404.

El AI Agent tiene configurado On Error: Continue y Always Output Data. En esta prueba, Code in JavaScript detectó la falta de una respuesta válida, el If tomó la rama falsa y Edit Fields devolvió el mensaje alternativo, sin exponer detalles técnicos ni inventar información.

**Salida:** No pudimos procesar tu consulta en este momento. Por favor, intentá nuevamente más tarde o comunicate con nuestro equipo de atención al cliente.

![Prueba de error de API](capturas/05-error-api.webp)

Luego restauré el modelo Gemini y verifiqué nuevamente la consulta sobre medios de pago, con ejecución de Supabase y respuesta correcta. Las capturas 02 a 05 corresponden a las pruebas realizadas antes de agregar el segundo disparador y actualizar el texto de ingesta; las pruebas del inicio de esta sección documentan la versión actual del flujo. Los dos escenarios de error se probaron antes de agregar el Webhook: se conserva el mismo manejo de errores, con el único cambio en el código de la referencia al nodo que contiene la consulta original. El mensaje alternativo orienta al cliente a comunicarse con atención humana; no realiza una derivación automática.

## 6. Configuración para reproducir el proyecto

Los archivos JSON son copias de los workflows exportados de n8n, sin referencias a credenciales ni identificadores privados.

1. Importar [workflow-ingesta.json](workflow-ingesta.json) y [workflow-asistente.json](workflow-asistente.json) en n8n.
2. Configurar las credenciales de Supabase, Ollama, Google Sheets y Google Gemini en los nodos correspondientes.
3. Tener Ollama disponible para n8n con el modelo `nomic-embed-text:latest` instalado.
4. Configurar Supabase con la extensión pgvector, la tabla `documents` (campos `id`, `content`, `metadata`, `embedding` de 768 dimensiones) y la función de búsqueda `match_documents` compatible con el retriever de n8n. Ejecutar la ingesta una sola vez sobre la tabla vacía.
5. Crear una hoja de Google Sheets llamada `Pedidos`, con la siguiente estructura. Mantener la columna `numero_pedido` con formato numérico.

| numero_pedido | estado | fecha_compra |
| ---: | --- | --- |
| 12345 | Enviado | 26/12/2026 |
| 12346 | En preparación | 27/12/2026 |
| 12347 | Entregado | 23/12/2026 |
| 12348 | Cancelado | 28/12/2026 |

6. Seleccionar esa planilla en el nodo Google Sheets, reemplazando la URL de ejemplo, y seleccionar Gemini 3 Flash Preview en el nodo de modelo. Si esta versión preliminar no está disponible, seleccionar un modelo compatible con herramientas y volver a realizar las pruebas.
7. Abrir el chat del workflow principal y probar las consultas indicadas. Mantener activada la opción Return Intermediate Steps del AI Agent para que el nodo Code pueda validar los pedidos.
8. Para probar la segunda entrada, utilizar Execute en el canvas y seleccionar el disparador Webhook si aparece la selección. Copiar su Test URL. Desde Windows PowerShell, enviar una solicitud POST (ajustar la URL si la instalación local utiliza otro puerto o dirección):

```powershell
(Invoke-RestMethod -Method Post -Uri 'http://localhost:5678/webhook-test/asistente-ecommerce' -ContentType 'application/json' -Body '{"chatInput":"Quien debe atender las gestiones sobre datos personales?"}').output
```

Los workflows no requieren publicar ni exponer el chat o el Webhook a Internet para realizar las pruebas. El Webhook se probó únicamente de forma local, sin autenticación, con datos ficticios. Antes de habilitarlo en producción es necesario autenticar las solicitudes, validar los datos de entrada y verificar la titularidad de cada pedido.
