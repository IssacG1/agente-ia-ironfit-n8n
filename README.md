# Agente Conversacional de Atención, CRM y Agendado 24/7 — IronFit Gym

**Proyecto 1 — Módulo 2**

Asistente de inteligencia artificial desarrollado en **n8n** para automatizar la atención al cliente de un gimnasio (*IronFit Gym*), capaz de consultar precios y horarios en tiempo real, verificar disponibilidad sin empalmar citas, agendar clases de prueba en Google Calendar y registrar prospectos automáticamente en un CRM en Google Sheets.

## Arquitectura y herramientas

- **Orquestación:** n8n Community Edition desplegado localmente en Docker Desktop sobre WSL 2 (`workflow-ironfit-gym.json`).
- **Agente de IA y memoria:** Nodo `AI Agent` conectado a **Groq Chat Model** con **Simple Memory** para mantener contexto conversacional y un *System Message* dinámico con fecha y hora actual en español (`America/Mexico_City`).
- **Base de conocimiento y CRM (Google Sheets vía OAuth 2.0):**
  - `Consultar_Planes` (*Get Row(s)*): lectura en tiempo real de planes, precios y horarios.
  - `Guardar_Lead` (*Append Row*): registro automático de nombre, teléfono, interés, fecha y estatus `Agendado`.
- **Gestión de citas (Google Calendar):**
  - `Ver_Disponibilidad` (*Get Many*): consulta de eventos existentes para evitar choques de horario y proponer alternativas libres.
  - `Agendar_Cita` (*Create*): creación automática de eventos de 1 hora con los datos del interesado.
- **Canal de pruebas:** Interfaz pública **Hosted Chat** de n8n personalizada en español.

## Nota sobre la integración con WhatsApp

No fue posible completar la conexión directa con **WhatsApp Business Cloud API** como se solicitaba originalmente debido a una restricción en mi cuenta personal de Facebook/Meta que impidió crear la aplicación en *Meta for Developers* y vincular el número telefónico.

Para cumplir con el 100% de la lógica y funcionalidad del agente, el flujo completo se implementó y validó de extremo a extremo mediante el canal **Hosted Chat** de n8n. La arquitectura es modular y queda lista para conectarse a WhatsApp únicamente sustituyendo el disparador y la salida por los nodos `WhatsApp Trigger` y `WhatsApp Business Cloud` al contar con un *Meta Business Portfolio* habilitado.

## Cómo importar este flujo en n8n

1. Descarga `workflow-ironfit-gym.json` de este repositorio.
2. En tu instancia de n8n, crea un nuevo flujo y selecciona **Menú (`...`) → Import from File**.
3. Configura tus credenciales de **Groq**, **Google Sheets (OAuth 2.0)** y **Google Calendar (OAuth 2.0)** y asigna tu propia hoja de cálculo y calendario.
