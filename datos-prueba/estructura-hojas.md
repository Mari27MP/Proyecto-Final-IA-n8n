# Estructura de la hoja de Google Sheets

El flujo usa una hoja de cálculo llamada **`Vidriera-Cotizador`** con dos pestañas. Para montar el proyecto desde cero hay que crear la hoja con estas pestañas y columnas, **con los nombres exactos** (en minúscula y con guion bajo), porque los nodos de n8n las buscan por nombre.

## Pestaña `Precios`

Catálogo de productos. La lee el nodo **Consultar_Precios**. Los datos de ejemplo están en [`lista-precios.csv`](lista-precios.csv).

| Columna | Tipo | Descripción | Ejemplo |
|---|---|---|---|
| `codigo` | texto | Código del producto | `V01` |
| `producto` | texto | Nombre del producto | `Vidrio claro para ventana` |
| `espesor_mm` | número | Grosor del vidrio en milímetros | `4` |
| `precio_m2_crc` | número | Precio del material por metro cuadrado, en colones | `18000` |
| `instalacion_m2_crc` | número | Precio de la instalación por metro cuadrado, en colones | `8000` |
| `requiere_visita` | `si` / `no` | Si el producto siempre necesita visita técnica | `no` |
| `notas` | texto | Información extra para el agente | `Uso general en ventanas` |

## Pestaña `Cotizaciones`

Registro de las cotizaciones. El nodo **Registrar_Cotizacion** agrega una fila por cada cotización.

| Columna | Quién la llena | Descripción | Ejemplo |
|---|---|---|---|
| `id_cotizacion` | n8n (fecha y hora) | Número único `COT-AAAAMMDD-HHMMSS` | `COT-20261206-172906` |
| `fecha` | n8n (fecha y hora) | Fecha y hora del registro | `2026-12-06 17:29` |
| `nombre_cliente` | IA | Nombre y apellido | `Claret Rodríguez` |
| `correo` | IA | Correo del cliente, o `sin correo` | `cliente@gmail.com` |
| `telefono` | IA | Teléfono de 8 dígitos | `8888-8888` |
| `producto` | IA | Nombre del producto como aparece en `Precios` | `Puerta de baño en vidrio templado` |
| `ancho_m` | IA | Ancho en metros | `0.8` |
| `alto_m` | IA | Alto en metros | `1.9` |
| `cantidad` | IA | Cantidad de piezas | `1` |
| `area_m2` | IA | Área total | `1.52` |
| `incluye_instalacion` | IA | `si` / `no` | `si` |
| `total_crc` | IA | Total estimado en colones (sin símbolo) | `174800` |
| `requiere_visita` | IA | `si` / `no`, según las reglas de negocio | `si` |
| `estado` | IA | `visita agendada` o `enviada` | `visita agendada` |

> El `id_cotizacion` y la `fecha` los genera n8n con la fecha y hora, no la IA. Así el número siempre es único y no se puede inventar.

## Recomendaciones
- No dejar filas vacías entre los datos.
- Antes de la demo, borrar las filas de prueba de `Cotizaciones` y dejar solo la fila de títulos.
- Compartir la hoja como **Editor** con la cuenta de Google que se conecta en n8n.
