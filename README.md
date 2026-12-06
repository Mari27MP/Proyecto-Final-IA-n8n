# Cotizador Inteligente — Vidriería Cristal CR

Proyecto final del curso **Inteligencia Artificial Aplicada (CUC)**.  
Agente de IA construido en **n8n** que atiende clientes mediante un chatbot embebido en una página web, calcula presupuestos de vidrio y espejos a la medida, registra cada cotización en Google Sheets, envía el desglose por correo electrónico y notifica al encargado del taller por Telegram cuando el proyecto requiere visita técnica.

---

## ¿Qué hace el agente?

1. **Atiende al cliente** desde la página web (`web/index.html`) o el chat de n8n y solicita los datos necesarios (producto, medidas, cantidad e instalación).
2. **Consulta el catálogo vigente** en Google Sheets (`Vidriera-Cotizador`, pestaña `Precios`).
3. **Calcula el presupuesto** con la herramienta `Calculator` (convierte centímetros a metros, calcula el área y suma instalación si aplica).
4. **Registra la cotización** en Google Sheets (pestaña `Cotizaciones`) con un número único.
5. **Envía el desglose oficial** al correo del cliente mediante Gmail.
6. **Valida la zona de cobertura** (solo provincia de Cartago) y suma el **cargo de traslado** según el cantón cuando hay instalación o visita técnica.
7. **Alerta al encargado del taller** por Telegram (`Alertar_Encargado`) cuando el trabajo requiere visita técnica (`requiere_visita = si` o subtotal mayor a ₡300 000) o cuando el cliente no tiene correo.
8. **Agenda la visita técnica** en Google Calendar (`Agendar_Visita`) cuando aplica, con el día, la hora y la dirección que da el cliente, dentro del horario de visitas del taller.

La documentación completa (reglas de negocio, configuración y pruebas) está en [`docs/documentacion.md`](docs/documentacion.md).

---

## Estructura del repositorio

| Carpeta / Archivo | Contenido |
| :--- | :--- |
| `README.md` | Descripción general, arquitectura y guía de uso del proyecto. |
| `flujo/` | Versiones exportadas del flujo en n8n (`cotizador-v1.json`, `cotizador-V2.json`, `cotizador-V3.json`, `cotizador-V4.json`). |
| `web/` | Página web de demostración de **Vidriería Cristal CR** (`index.html`) con el widget oficial de chat de n8n integrado. |
| `docs/` | Documentación detallada del flujo, reglas de negocio, configuración y pruebas (`documentacion.md`). |
| `demo/` | Guion para la presentación y demostración en vivo (cero PPT). |
| `datos-prueba/` | Casos de prueba funcionales y de seguridad del agente. |

---

## Arquitectura del flujo en n8n

| Nodo | Tipo | Función |
| :--- | :--- | :--- |
| `When chat message received` | Chat Trigger | Recibe los mensajes del cliente desde la web o el chat de n8n. |
| `AI Agent` | Agente | Orquesta la conversación y decide qué herramienta ejecutar en cada etapa. |
| `Google Gemini Chat Model` | Modelo LLM | **Gemini 3.1 Flash Lite** (temperatura `0.3`). |
| `Simple Memory` | Memoria | Recuerda los últimos 10 mensajes de la sesión. |
| `Consultar_Precios` | Google Sheets Tool | Lee la pestaña `Precios` de la hoja `Vidriera-Cotizador`. |
| `Calculator` | Tool | Realiza los cálculos de área, costos y total en colones. |
| `Registrar_Cotizacion` | Google Sheets Tool | Guarda cada cotización en la pestaña `Cotizaciones`. |
| `Enviar_Correo` | Gmail Tool | Envía el detalle completo de la cotización al cliente. |
| `Alertar_Encargado` | Telegram Tool | Envía una alerta inmediata al encargado cuando aplica visita técnica. |
| `Agendar_Visita` | Google Calendar Tool | Crea el evento de la visita técnica en el calendario del taller. |

---

## Cómo ejecutar el proyecto en local

### 1. Levantar n8n e importar el flujo
1. Iniciar n8n en local (`npx n8n` o Docker).
2. Importar `flujo/cotizador-V4.json` desde **Create Workflow → `...` → Import from file**.
3. Configurar las credenciales propias en cada nodo: **Google Gemini**, **Google Sheets**, **Gmail**, **Telegram** y **Google Calendar** (en `Agendar_Visita`, elegir el calendario del taller).
4. En el nodo `When chat message received`, activar **Make Chat Publicly Available**, elegir modo **Embedded Chat** y colocar `*` en **Allowed Origins (CORS)**.
5. En **`...` → Settings** del workflow, poner **Timezone: America/Costa_Rica**.
6. Guardar (`Ctrl + S`) y hacer clic en **Publish** (arriba a la derecha).

### 2. Conectar y abrir la página web (`web/index.html`)
1. Copiar el **Chat URL** generado en el nodo `When chat message received`.
2. Abrir `web/index.html`, buscar la línea `webhookUrl:` y pegar el enlace.
3. Abrir `web/index.html` con **Live Server** en VS Code (o ejecutando `python -m http.server 8000` dentro de la carpeta `web/` y entrando a `http://localhost:8000`).

> **Nota de seguridad:** Este repositorio es público. Antes de subir cualquier versión del flujo `.json`, verificar que no contenga credenciales ni tokens (`GOCSPX`, `AIza` o tokens de Telegram).
