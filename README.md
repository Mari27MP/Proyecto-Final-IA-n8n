# Cotizador inteligente para negocios de trabajos a medida

Proyecto final del curso **Inteligencia Artificial Aplicada** – Colegio Universitario de Cartago (CUC).

## Problemática
En talleres de fabricación a medida (vidriería, carpintería, estructuras de aluminio), los clientes suelen escribir con medidas o datos incompletos. Cotizar a mano toma tiempo y, si la respuesta tarda, el negocio puede perder la venta.

## Solución propuesta
Un flujo automatizado en **n8n** con un **agente de IA** que:
1. Conversa con el cliente por un chat web y le pide los datos que faltan (medidas, material, si necesita instalación).
2. Consulta una lista de precios en **Google Sheets** y calcula un presupuesto estimado.
3. Envía el desglose del presupuesto por **correo** al cliente.
4. Si el monto supera un límite o el trabajo requiere visita técnica, envía una alerta por **Telegram** al encargado con el resumen del caso.

## Herramientas
- n8n (Chat Trigger, AI Agent, Google Sheets, Code, Gmail, Telegram)
- Modelo de lenguaje: *(por definir)*
- Google Sheets como lista de precios

## Estructura del repositorio
| Carpeta | Contenido |
|---|---|
| `flujo/` | Archivo JSON exportado de n8n |
| `docs/` | Documentación de los nodos y su configuración |
| `presentacion/` | Diapositivas y diagrama del flujo |
| `datos-prueba/` | Lista de precios de ejemplo y casos de prueba para la demo |

## Integrantes
- Mariana Méndez Pérez
- Luis Diego Montero Vargas
- Nadin Rojas López
- Claret Rodríguez Jiménez
- Valeria Chinchilla Sáenz

## Importante
No subir claves, tokens ni contraseñas (OpenAI, Gemini, Telegram, Gmail, etc.) a este repositorio, porque es público.
