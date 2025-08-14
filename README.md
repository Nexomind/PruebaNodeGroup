# PruebaNodeGroup

📋 Resumen del Proyecto
Sistema automatizado que recopila, clasifica y procesa información operativa de nuevos clientes sin necesidad de reuniones, utilizando inteligencia artificial para clasificar por perfiles empresariales y generar follow-ups automáticos.

🔄 Explicación Detallada del Flujo
Paso 1: Recepción de Datos (Webhook)

Función: Recibe datos desde chatbots externos (WhatsApp, Telegram, etc.)
Entrada: JSON con información del cliente y su respuesta inicial
Salida: Datos estructurados listos para procesamiento
Configuración:

Método: POST
Path: /onboarding-cliente
No autenticación (para simplicidad inicial)



Paso 2: Clasificación por IA (OpenAI Chat Model)

Función: Analiza la respuesta del cliente usando GPT-3.5-turbo
Proceso:

Identifica perfiles empresariales mencionados (CEO, Marketing, Ventas, Atención, Operaciones, Finanzas)
Extrae información clave por cada perfil
Determina qué información crítica falta


Configuración:

Modelo: gpt-3.5-turbo
Temperature: 0.1 (consistencia)
Prompt especializado en clasificación empresarial



Paso 3: Procesamiento y Estructuración (Code Node)

Función: Procesa la respuesta de IA y estructura datos para los siguientes pasos
Lógica:

Combina datos originales del cliente con análisis de IA
Evalúa si requiere follow-up basado en información faltante
Genera estructura compatible con Notion y Gmail


Salida: Objeto JSON completo con toda la información necesaria

Paso 4: Almacenamiento (Notion Database)

Función: Guarda información estructurada en database de Notion
Campos almacenados:

Empresa (Title)
Contacto y Email
Perfiles identificados
Estado de follow-up requerido
Fecha de procesamiento


Beneficio: Base de datos centralizada para el equipo

Paso 5: Evaluación Condicional (IF Node)

Función: Determina el flujo según completitud de información
Condición: requiere_followup === true
Dos ramas:

TRUE: Falta información → Proceso de follow-up
FALSE: Información completa → Notificación directa



Paso 6A: Follow-up Automático (Rama TRUE)
Sub-paso 6A.1: Generación de Preguntas (OpenAI)

Función: Genera preguntas específicas basadas en información faltante
Prompt especializado: Crea exactamente 3 preguntas sobre:

Herramientas/sistemas actuales
Procesos problemáticos específicos
Métricas/volumen de operaciones



Sub-paso 6A.2: Estructuración del Follow-up (Code Node)

Función: Crea mensaje personalizado con las preguntas generadas
Salida: Email profesional listo para envío

Sub-paso 6A.3: Envío al Cliente (Gmail)

Función: Envía email de follow-up al cliente
Características:

Formato HTML profesional
Preguntas específicas integradas
Mensaje personalizado con nombre y empresa



Sub-paso 6A.4: Notificación al Equipo (Gmail)

Función: Informa al equipo interno sobre follow-up enviado
Contenido:

Resumen del análisis realizado
Estado: "Follow-up enviado"
Link a datos en Notion



Paso 6B: Proceso Completo (Rama FALSE)
Sub-paso 6B.1: Notificación de Completitud (Gmail)

Función: Notifica al equipo que el onboarding está completo
Contenido:

Información completa del cliente
Estado: "Listo para revisión"
Próximos pasos sugeridos
Acceso a datos en Notion
