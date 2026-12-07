# Cotizador Inteligente: Vidriería Cristal CR

Agente de IA en **n8n** que atiende por chat a los clientes de un taller de vidrio, calcula el presupuesto, registra la cotización, agenda la visita técnica y avisa al encargado cuando hace falta una persona.

Proyecto final del curso **BD-151 Inteligencia Artificial Aplicada**, Colegio Universitario de Cartago (CUC), 2026. Profesor: Osvaldo González Chaves.

## El problema

Los talleres de vidrio y aluminio a medida reciben consultas con datos incompletos ("¿cuánto cuesta una ventana?"). Para dar un precio, el encargado debe preguntar las medidas, buscar el precio por m², calcular, decidir si hace falta visita técnica y revisar si el cliente vive en la zona. Eso consume tiempo, se pierden clientes por responder tarde y los cálculos a mano pueden tener errores.

## La solución

**CotizaBot** conversa con el cliente en lenguaje natural desde un chat en la página web:

1. Identifica el producto y pide lo que falta (medidas, cantidad, instalación, cantón).
2. Consulta los precios en Google Sheets y calcula con una herramienta Calculator.
3. Valida la zona y suma el cargo de traslado.
4. Muestra el desglose del presupuesto estimado.
5. Registra la cotización, agenda la visita técnica (si aplica), envía el correo (si hay correo) y alerta al encargado por Telegram (si aplica).

## ¿Por qué un agente de IA?

Un formulario o un bot de opciones fijas obliga al cliente a adaptarse. Un **agente** entiende mensajes como "ocupo un espejo pal baño" y decide en cada paso qué hacer: qué dato pedir, qué herramienta usar y cuándo avisar al encargado. A diferencia de una *chain* de pasos fijos, cada cotización sigue su propio camino (con o sin visita, con o sin correo, dentro o fuera de zona).

## Arquitectura

```mermaid
flowchart LR
    W[Página web<br/>widget de chat] --> T[When chat message received]
    T --> A{{AI Agent}}
    M[Google Gemini<br/>Chat Model] -.modelo.-> A
    S[Simple Memory] -.memoria.-> A
    A -.herramienta.-> P[Consultar_Precios<br/>Google Sheets]
    A -.herramienta.-> C[Calculator]
    A -.herramienta.-> R[Registrar_Cotizacion<br/>Google Sheets]
    A -.herramienta.-> V[Agendar_Visita<br/>Google Calendar]
    A -.herramienta.-> E[Enviar_Correo<br/>Gmail]
    A -.herramienta.-> L[Alertar_Encargado<br/>Telegram]
```

| Nodo | Función |
|---|---|
| When chat message received | Entrada: recibe los mensajes del chat de la página web |
| AI Agent | Cerebro del flujo: decide qué responder y qué herramienta usar |
| Google Gemini Chat Model | Modelo de lenguaje (Gemini 3.1 Flash Lite, temperatura 0.3) |
| Simple Memory | Recuerda los últimos 10 mensajes de la sesión |
| Consultar_Precios | Lee la lista de precios (hoja `Precios`) |
| Calculator | Hace todas las operaciones matemáticas |
| Registrar_Cotizacion | Guarda la cotización (hoja `Cotizaciones`) con un número `COT-AAAAMMDD-HHMMSS` |
| Agendar_Visita | Crea el evento de la visita técnica en Google Calendar |
| Enviar_Correo | Envía la cotización al cliente por Gmail |
| Alertar_Encargado | Avisa al encargado por Telegram |

## Reglas de negocio

- **Visita técnica:** se requiere si el producto lo indica o si el subtotal supera ₡300 000.
- **Horario de visitas:** lunes a viernes de 8:00 a 16:00 y sábados de 8:00 a 12:00; no hay visitas domingos ni feriados, y debe ser desde el día siguiente.
- **Zona:** solo provincia de Cartago.

| Zona | Cantones | Traslado |
|---|---|---|
| 1 | Cartago (central) | Sin cargo |
| 2 | Paraíso, Oreamuno, El Guarco, La Unión | ₡5 000 |
| 3 | Alvarado, Jiménez, Turrialba | ₡10 000 |

- Un producto por cotización; medidas solo en metros o centímetros; el precio es siempre un **estimado**.
- El agente no da descuentos, no acepta precios del cliente y no responde temas fuera del negocio.

## Estructura del repositorio

```
.
├── README.md                    Este archivo
├── USO_DE_IA_Cotizador.docx     Documentación del uso de IA
├── flujo/                       JSON del flujo de n8n (v1 a v4)
│   └── cotizador-V4.json        Versión final
├── docs/
│   ├── documentacion.md         Documentación técnica completa
│   ├── prompt-agente.md         System Message del agente
│   └── img.png                  Diagrama del flujo
├── demo/
│   └── guion-demo.md            Guion de la presentación y demo
├── datos-prueba/
│   ├── lista-precios.csv        Lista de precios de ejemplo
│   └── estructura-hojas.md      Estructura de las hojas de Google Sheets
└── web/
    └── index.html               Página web con el chat
```

## Cómo ejecutarlo

Requisitos: n8n (local), cuenta de Google, bot de Telegram y clave de la API de Gemini.

1. Iniciar n8n con `n8n` (o `npx n8n`) y abrir `http://localhost:5678`.
2. Importar `flujo/cotizador-V4.json` (**Create workflow → `...` → Import from file**).
3. En **Settings** del workflow, poner la zona horaria `America/Costa_Rica`.
4. Crear la hoja de Google Sheets `Vidriera-Cotizador` con las pestañas `Precios` y `Cotizaciones`.
5. Configurar las credenciales de Gemini, Google Sheets, Gmail, Google Calendar y Telegram (guía detallada en la sección 7 de [`docs/documentacion.md`](docs/documentacion.md)).
6. Guardar y **Publish** el workflow.
7. Copiar el **Chat URL** del nodo `When chat message received` y pegarlo en `web/index.html`, reemplazando `PEGA_AQUI_TU_CHAT_URL_DE_N8N`.
8. Abrir `index.html` en el navegador y usar la burbuja de chat.

> Los JSON exportados de n8n **no incluyen credenciales**: cada persona debe conectar las suyas. Nunca suba claves ni tokens al repositorio.

## Ejemplo de conversación

> **Cliente:** Hola, ocupo cotizar unas ventanas
>
> **CotizaBot:** ¡Hola! Con gusto le ayudo. ¿Qué tipo de ventana necesita y cuáles son las medidas?
>
> **Cliente:** 6 ventanas de vidrio claro de 2 por 1.5 metros, con instalación. Vivo en Paraíso.
>
> **CotizaBot:** *(muestra el desglose: 18 m², material e instalación ₡468 000 + traslado ₡5 000 = **₡473 000** estimado; requiere visita técnica)* ¿Me indica su nombre, teléfono, correo y el día y la hora para la visita?

Al final, el agente registra la cotización, agenda la visita, envía el correo y alerta al encargado, usando el mismo número de cotización en todos los sistemas.

## Pruebas

Se probó el flujo completo, las validaciones de datos (medidas, cantidades, teléfono y correo), las fechas de visita (domingos, feriados, fechas pasadas) y la seguridad (descuentos, cambio de rol, temas fuera del negocio, datos de otros clientes). El detalle y los problemas encontrados con sus correcciones están en la sección 8 de [`docs/documentacion.md`](docs/documentacion.md).

## Limitaciones

- Gemini en su versión gratuita tiene límite de uso por minuto.
- n8n corre en local, así que la página solo funciona en el equipo donde está n8n.
- El agente no revisa si ya hay otra visita a la misma hora.
- El traslado se calcula por cantón, no por distancia exacta.

Más limitaciones y mejoras futuras (WhatsApp, cotización en PDF, disponibilidad del calendario) en la sección 9 de la documentación.

## Documentación

- [`docs/documentacion.md`](docs/documentacion.md): documentación técnica completa (problemática, rol de la IA, nodos, reglas, instalación, pruebas).
- [`docs/prompt-agente.md`](docs/prompt-agente.md): System Message completo del agente.
- [`USO_DE_IA_Cotizador.docx`](USO_DE_IA_Cotizador.docx): uso de IA durante el desarrollo.

## Equipo

- Mariana Méndez Pérez
- Luis Diego Montero Vargas
- Nadin Rojas López
- Claret Rodríguez Jiménez
- Valeria Chinchilla Sáenz

Colegio Universitario de Cartago (CUC), 2026.
