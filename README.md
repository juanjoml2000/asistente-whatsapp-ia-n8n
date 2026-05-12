# Asistente de WhatsApp mediante IA y n8n

Este repositorio contiene la configuración necesaria para implementar un sistema de atención al cliente automatizado en WhatsApp. La solución integra n8n como orquestador de flujos, Evolution API para la interfaz con WhatsApp y modelos de lenguaje de Groq (Llama 3) para el procesamiento de respuestas.

## Componentes del Sistema

El proyecto se basa en una arquitectura de microservicios desplegada mediante Docker:

1. **n8n**: Motor de automatización encargado de la lógica del flujo, gestión de memoria y conexión con el modelo de IA.
2. **Evolution API**: Interfaz técnica que permite la comunicación con la API de WhatsApp.
3. **Base de Datos (PostgreSQL)**: Almacenamiento persistente para las instancias de la API.
4. **Modelo de IA**: Integración con Groq para respuestas dinámicas basadas en un mensaje de sistema preconfigurado.

## Requisitos del Entorno

- Docker y Docker Compose instalados en el sistema.
- Clave de API de Groq (u otro proveedor compatible con LangChain en n8n).
- Instancia de WhatsApp operativa para la vinculación.

## Procedimiento de Instalación

1. **Despliegue de infraestructura**:
   Ejecute el siguiente comando en la raíz del proyecto para iniciar los servicios:
   ```bash
   docker compose up -d
   ```

2. **Configuración de n8n**:
   - Acceda a la interfaz de n8n (puerto 5679 por defecto).
   - Importe el archivo `n8n_workflow_final.json`.
   - Configure las credenciales de la API de Groq en el nodo correspondiente.

3. **Vinculación de WhatsApp**:
   - Utilice la Evolution API para generar una instancia.
   - Vincule el dispositivo mediante el escaneo del código QR.

## Notas Técnicas

- **Memoria de Conversación**: El flujo incluye un nodo de memoria de ventana (Buffer Window Memory) para mantener el contexto de los últimos mensajes.
- **Validación de Mensajes**: El sistema filtra mensajes que no sean de texto (audios, imágenes, documentos), enviando una respuesta informativa automática en dichos casos.
- **Personalización**: Las directrices de respuesta se gestionan desde el nodo "AI Agent" mediante el "System Message". Es imperativo modificar los marcadores de posición entre corchetes con la información real del negocio.

## Estructura de Archivos

- `docker-compose.yml`: Definición de servicios y redes.
- `n8n_workflow_final.json`: Definición del flujo de trabajo de n8n.
- `Guia_Migracion_Oracle_Cloud.md`: Documentación complementaria para despliegue en entornos cloud gratuitos.
- `LICENSE`: Licencia de uso MIT.
