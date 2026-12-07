# Flujo n8n

Archivos JSON exportados de n8n con cada versión del flujo del **Cotizador Inteligente**. La versión que se usa en la demo es la **v5**.

## Versiones

| Versión | Archivo | Nodos | Qué se agregó |
|---|---|---|---|
| v1 | `cotizador-v1.json` | 6 | Primera versión del agente: **Chat Trigger**, **AI Agent**, modelo **Google Gemini**, **Simple Memory**, **Consultar_Precios** (Google Sheets) y **Calculator**. El agente conversa, pide los datos que faltan y calcula el presupuesto. |
| v2 | `cotizador-V2.json` | 8 | **Registrar_Cotizacion** (guarda cada cotización en la pestaña `Cotizaciones`) y **Enviar_Correo** (Gmail). El modelo cambia a **Gemini 3.1 Flash Lite**. |
| v3 | `cotizador-V3.json` | 9 | **Alertar_Encargado** (Telegram) para avisar al encargado cuando hay visita técnica. Chat público para usarlo desde la página web. |
| v4 | `cotizador-V4.json` | 10 | **Agendar_Visita** (Google Calendar), zonas por cantón con cargo de traslado, lista de feriados, validación de datos del cliente, un producto por cotización, manejo de cliente sin correo, reenvío de correo y regla de no confirmar acciones que no se hicieron. Zona horaria `America/Costa_Rica`. |
| v5 | `cotizador-V5.json` | 10 | **Versión final.** Igual a la v4, con 5 notas explicativas (sticky notes) dentro del flujo: entrada, agente, herramientas de datos y herramientas de acción. |

## Cómo importar un flujo
1. En n8n: **Create workflow → `...` → Import from file**.
2. Escoger el archivo `.json`.
3. Configurar las credenciales en cada nodo (ver [`docs/documentacion.md`](../docs/documentacion.md), sección 7).

## Importante
- Los JSON **no incluyen credenciales** (claves, secretos ni tokens), solo el nombre de cada credencial. Cada persona conecta las suyas.
- Antes de subir una versión nueva, revisar que no tenga claves (`GOCSPX`, `AIza` ni tokens de Telegram).
- El prompt completo del agente de la v4 está en [`docs/prompt-agente.md`](../docs/prompt-agente.md).
