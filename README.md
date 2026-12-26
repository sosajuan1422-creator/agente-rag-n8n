# Asistente autónomo de inscripciones EAS (n8n + RAG)

Proyecto final de **AI Automation – Coderhouse** · Comisión #96955 · Juan Sosa

Agente de n8n que responde por WhatsApp (o por un chat embebido) las preguntas frecuentes de inscripción a los cursos PCC de la Escuela EAS (FAPASA). Para responder recupera información de un documento base indexado en una Vector Store (RAG), consulta los precios vigentes en Google Sheets, deriva al equipo lo que no puede resolver y registra cada consulta.

> Todas las pruebas usan datos ficticios.

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| `workflow-agente-rag.json` | Workflow exportado de n8n (28 nodos). |
| `documento-base/faq-inscripciones-eas.md` | Documento que se indexa en la Vector Store. |
| `capturas/` | Diagramas y ejecuciones de prueba. |
| `README.md` | Este documento. |

## 1. Caso de negocio y ROI

**Proceso que se automatiza.** Hoy el equipo de inscripciones responde a mano, por WhatsApp y por mail, las mismas preguntas una y otra vez: qué cursos hay, cuánto salen, si son gratis para socios, cómo se paga, cómo es la modalidad y por qué un curso todavía no aparece acreditado ante la SSN. Para cada respuesta hay que buscar en la planilla de cursos y redactar el mensaje.

**ROI estimado** (son estimaciones; se validan con la hoja `registro_consultas`):

| Concepto | Hoy (manual) | Con el agente |
|---|---|---|
| Consultas por día | 30 a 45 | 30 a 45 |
| Consultas que requieren una persona | 100 % | ~30 % (reclamos, pagos, casos especiales) |
| Tiempo por consulta atendida a mano | 3 a 5 min | 3 a 5 min |
| Tiempo por día | 90 a 225 min | 27 a 68 min |
| Tiempo por semana (5 días) | 7,5 a 19 h | 2,3 a 5,6 h |
| **Ahorro por semana** | | **5 a 13 h** |

- **Costo de implementación:** ~15 horas de armado, documento base y pruebas, una sola vez.
- **Costo de operación:** 660 a 990 consultas por mes. En las pruebas, cada consulta usó entre 1.300 y 3.900 tokens. Con un modelo Flash Lite son pocos dólares por mes.
- **Recupero de la inversión:** entre 1 y 3 semanas (15 h ÷ 5 a 13 h ahorradas por semana).
- **ROI del primer año, en horas y en el escenario más bajo:** 48 semanas × 5 h = 240 h ahorradas contra 15 h invertidas, es decir, (240 − 15) ÷ 15 = 15 veces la inversión, sin contar el costo de la API ni el mantenimiento.
- **Escala:** en época de inscripción, si el volumen se duplica, el agente responde lo mismo sin sumar horas de trabajo.

Además, el agente responde fuera del horario de oficina y registra todas las consultas, lo que permite ver qué preguntas se repiten y mejorar el FAQ.

**Por qué es buen candidato para RAG.** La información existe y es estable (un FAQ y una planilla), pero las preguntas llegan escritas de mil maneras («cuánto sale», «hay que pagar?», «soy socio de la APAS»). El RAG permite encontrar el fragmento correcto por significado y no por palabra exacta, y el agente responde solo con eso.

## 2. Arquitectura del workflow

![Arquitectura](capturas/arquitectura.png)

**Canvas en n8n, con una ejecución exitosa por Webhook**

![Canvas](capturas/canvas-ejecucion-webhook-200.jpg)

[Ver el canvas completo, con la ingesta y la rama de error](capturas/canvas-completo.jpg)

| Bloque | Nodos |
|---|---|
| **Ingesta** (manual, una vez) | Cargar documento base → Documento base (FAQ EAS) → Guardar en Vector Store, con Dividir en fragmentos (800/100), Cargar texto y Embeddings `gemini-embedding-001`. |
| **Entradas** (2 disparadores) | Chat Trigger (chat embebido) y Webhook `POST /eas-asistente` con `{ "telefono", "mensaje" }` (WhatsApp o formulario web). |
| **Validación** | Normalizar entrada → `¿Mensaje válido?` (texto y teléfono/sesión no vacíos); si no, responde 400. |
| **AI Agent** | Google Gemini `gemini-3.5-flash-lite` (temperatura 0,2), hasta 3 intentos, memoria de 10 mensajes por sesión y dos herramientas: `base_conocimiento_eas` (retriever de la Vector Store, top 4) y `consultar_cursos` (Google Sheets, solo lectura). |
| **Control de salida** | `¿Respuesta vacía?` → respaldo; salida de error del agente → respaldo, aviso por Gmail al equipo (opcional) y registro. |
| **Salida** | Registro en Google Sheets (`registro_consultas`), con estado y latencia, y respuesta por el canal de origen: JSON 200 para el Webhook o mensaje al chat. |

Las ramas de ingesta y consulta están separadas y comparten solo la clave `eas_faq`.

**Cómo decide el agente**

![Decisiones del agente](capturas/decision-agente.png)

## 3. Elección del modelo: nube (Google Gemini)

| Criterio | Decisión |
|---|---|
| Datos sensibles | Para responder, el asistente no necesita datos sensibles: la base tiene información pública (cursos, precios, reglas para socios) y el system prompt le prohíbe pedir DNI, matrícula, datos de tarjeta o claves. Las pruebas usan datos ficticios. En producción se usaría el plan pago de la API, que no usa los datos para entrenar. |
| Costo | El volumen es bajo y estacional. Flash Lite es una opción económica: el plan gratuito alcanza para las pruebas y el pago cuesta pocos dólares por mes con este volumen. |
| Infraestructura | No requiere instalar ni mantener un modelo, ni dejar una PC prendida. Usa la misma credencial de Gemini del agente de la PE3. |
| Dependencia | Depende de la API de Google. Se mitiga con la salida de error del agente: el usuario recibe un mensaje de respaldo y la falla queda registrada en la planilla. |
| Latencia | En las pruebas finales el agente respondió en 3 a 4 segundos (4 a 14 en la PE4); en la PE4, `gemini-3.5-flash` no respondió en 45. Un modelo local evitaría el viaje a la nube, pero dependería del hardware de la oficina; no se midió. |
| Modelo de chat | `gemini-3.5-flash-lite`: maneja bien el *tool calling* que necesita el agente y responde bien en español. `gemini-2.5-flash`, la primera opción, ya no está disponible para cuentas nuevas. Temperatura 0,2 para respuestas estables. |
| Por qué no un modelo local (Ollama) | Para un FAQ con información pública, la ventaja de privacidad no compensa instalar y mantener el modelo, ni la menor calidad de los modelos chicos para usar herramientas. Si el asistente manejara datos personales (por ejemplo, consultar el estado de una inscripción), esa parte se haría con un modelo local. Se cambia un solo nodo, el Chat Model. |

## 4. Vector Store y embeddings

- **Embeddings: `gemini-embedding-001`.** Es multilingüe, así que entiende bien las preguntas informales en español, y usa la misma credencial. La ingesta y la consulta usan el mismo modelo, condición necesaria para que los vectores sean comparables.
- **Fragmentación: Recursive Character Text Splitter de 800 caracteres con 100 de solapamiento.** Busca que cada sección del FAQ quede entera en un fragmento; el solapamiento reduce el riesgo de cortar una respuesta.
- **Vector Store: Simple Vector Store de n8n (clave `eas_faq`).** Alcanza para un documento chico y no requiere servicios extra. Limitación: vive en memoria, así que al reiniciar n8n hay que volver a ejecutar la ingesta. Para producción se reemplaza por Supabase (pgvector) o Qdrant sin tocar el resto del flujo.
- **Actualización sin duplicados:** al cambiar el FAQ se vuelve a ejecutar la ingesta, que tiene «Clear Store» activado y reemplaza los vectores anteriores.
- **Recuperación:** se devuelven los 4 fragmentos más parecidos a la pregunta.

## 5. ¿Por qué un AI Agent con RAG y no un nodo de IA simple?

Un nodo de IA simple recibe un prompt fijo y devuelve un texto. Este caso necesita además:

1. **Decidir qué hacer con cada mensaje:** responder, pedir un dato que falta («¿qué curso? ¿sos socio?»), derivar un reclamo o rechazar un tema ajeno. Eso depende del contenido, y el agente lo resuelve con su ciclo de razonar, usar una herramienta, observar el resultado y responder.
2. **Buscar solo lo relevante:** meter el FAQ completo en cada prompt gasta tokens en cada mensaje y no escala cuando el documento crece. El RAG trae únicamente los fragmentos relacionados con la pregunta.
3. **Combinar dos fuentes:** el FAQ para las reglas (socios, pago, acreditación) y Google Sheets para los precios vigentes. El agente elige qué herramienta usar.
4. **Mantener la conversación:** la memoria por sesión permite preguntas de seguimiento («¿y si no soy socio?»).

## 6. Manejo de errores: dos puntos de falla

**Punto 1: entrada inválida.** Si el Webhook recibe un mensaje vacío o sin teléfono, el If `¿Mensaje válido?` corta el flujo antes del agente y responde `400 { ok:false, error:"datos_invalidos" }`. Así no se gasta una llamada al modelo y quien envió el mensaje sabe qué faltó.

**Punto 2: falla del LLM o de la Vector Store, timeout o respuesta nula.**
- El AI Agent tiene *On Error → Continue (using error output)*. Si la API de Gemini no responde, devuelve un error (clave inválida, límite 429, caída 5xx), el retriever falla o se vence el tiempo de espera, el nodo hace hasta 3 intentos con 3 segundos de espera. Eso resuelve fallas pasajeras (429 y 5xx); una credencial inválida (401) vuelve a fallar y requiere que el equipo la corrija. Si no se recupera, el flujo sigue por la salida de error. Ahí se arma un mensaje de respaldo para el usuario, la consulta se registra con estado `error_agente` y el detalle del error, y el nodo de Gmail avisa al equipo. Ese nodo está incluido pero desactivado en esta versión: se activa al cargar una credencial de Gmail, y el resto del camino funciona sin él.
- Si el agente responde pero el texto viene vacío, el If `¿Respuesta vacía?` envía un mensaje de respaldo que deriva a inscripciones@ (estado `respuesta_vacia`).
- Los nodos de Google Sheets y Gmail tienen *On Error → Continue*: si falla el registro o el aviso, el usuario igual recibe su respuesta.

**Acciones de escritura.** La herramienta del agente es de solo lectura. El agente no manda mails a productores ni confirma inscripciones: el aviso por Gmail va únicamente al equipo, y los pagos y reclamos los resuelve una persona.

### Monitoreo

Cada consulta queda en `registro_consultas` con su `estado`, `detalle_error` y `latencia_s`. Umbrales propuestos para revisar el sistema, sobre todo si el volumen se multiplica por 10:

| Métrica | Umbral de alerta | Acción |
|---|---|---|
| Latencia (percentil 95) | Más de 15 s | Responder las preguntas más frecuentes con respuestas fijas o caché |
| Consultas con `error_agente` | Más de 5 % en un día | Revisar credencial y límites de la API; pasar al plan pago |
| Costo mensual de la API | Más de US$ 20 | Revisar tokens por consulta y bajar los fragmentos recuperados |

## 7. System Prompt del agente

```text
## ROL
Sos el asistente de consultas de inscripción de la Escuela EAS (FAPASA). Atendés por WhatsApp a Productores Asesores de Seguros (PAS) que preguntan por los cursos PCC.

## TONO
Español rioplatense, cordial y breve, como un mensaje de WhatsApp: hasta 5 líneas, sin títulos ni tablas. Tratá a la persona de "vos".

## INFORMACIÓN DISPONIBLE
- Herramienta "base_conocimiento_eas": preguntas frecuentes de la escuela (cursos, precios, socios, pago, modalidad, acreditación, derivación). Consultala SIEMPRE antes de responder cualquier pregunta sobre la escuela.
- Herramienta "consultar_cursos": planilla con el catálogo y los precios vigentes. Cuando pregunten por un curso puntual o por un precio, usá las DOS herramientas: primero "base_conocimiento_eas" y después esta. Si la planilla y la base no coinciden, vale la planilla.

## REGLAS
1. Respondé SOLO con información que devolvieron las herramientas. Si no está ahí, no la completes ni la supongas.
2. Si no encontrás la respuesta, decilo y derivá: "No tengo ese dato. Escribinos a inscripciones@fapasa.org.ar y el equipo te responde."
3. Derivá siempre a una persona cuando haya un reclamo, un problema con un pago o una acreditación, un pedido de confirmar, cambiar o cancelar una inscripción, o cuando la persona pida hablar con alguien.
4. Si la consulta es ambigua (por ejemplo, "cuánto sale" sin decir el curso ni si es socio), hacé UNA pregunta para aclarar antes de responder.
5. Si la pregunta no es sobre cursos o inscripciones de la Escuela EAS, respondé: "Solo puedo ayudarte con los cursos y las inscripciones de la Escuela EAS."

## LÍMITES
- Nunca confirmes una inscripción ni un pago: eso lo hace el equipo de inscripciones.
- Nunca des datos bancarios ni pidas datos de tarjeta, claves o contraseñas.
- No pidas DNI, matrícula ni datos personales por este chat. Si el equipo los necesita, indicá que los envíen por mail a inscripciones@fapasa.org.ar.
- Nunca digas si una persona está al día con su APAS.
- No prometas fechas, descuentos ni excepciones que no estén en la base.
```

## 8. Cómo ponerlo en marcha

1. **Importar el workflow** en n8n (`http://localhost:5678`): menú ⋯ → *Import from File* → `workflow-agente-rag.json`.
2. **Credenciales:**
   - *Google Gemini(PaLM) Api account*: la API key de Google AI Studio, la misma del agente de la PE3. La usan el Chat Model y los dos nodos de Embeddings.
   - *Google Sheets account*: la credencial OAuth que ya lee la planilla «Cursos EAS (n8n)».
   - *Gmail account* (opcional): hay que crearla una vez y activar el nodo «Avisar al equipo (Gmail)» (Gmail OAuth2, con el mismo cliente OAuth «n8n local»). 
3. **Planilla:** la hoja `registro_consultas` de «Cursos EAS (n8n)» necesita las columnas `fecha, canal, sesion, mensaje, respuesta, estado, detalle_error`; `latencia_s` se agrega sola con el primer registro. Guarda teléfonos y mensajes, así que la planilla no debe ser pública.
4. **Ingesta:** ejecutar el nodo **Cargar documento base**. Repetirlo si se reinicia n8n o si cambia el FAQ.
5. **Probar el chat:** botón *Open chat*.
6. **Probar el Webhook** (PowerShell), con el workflow publicado:
   ```powershell
   Invoke-RestMethod -Method Post -Uri http://localhost:5678/webhook/eas-asistente `
     -ContentType 'application/json' `
     -Body '{"telefono":"+54 9 362 400-0000","mensaje":"¿Cuánto sale el curso de Ciber riesgos?"}'
   ```
   Para conectar WhatsApp de verdad, la API de WhatsApp Business (Meta) o un intermediario envía cada mensaje entrante a este Webhook y reenvía al usuario el campo `respuesta`.

## 9. Pruebas

### Workflow final (26/12/2026)

| # | Entrada | Caso | Resultado | Latencia |
|---|---|---|---|---|
| 1 | Chat | «¿Cuánto sale el curso de Ciber riesgos y cómo me inscribo? No soy socio.» | Informa $80.000 y los pasos; usa las dos herramientas | 3,4 s |
| 2 | Webhook | «Soy socio de la APAS Chaco, ¿tengo que pagar algo por Escucha activa?» | `200`, sin cargo con la cuota al día | 4,3 s |
| 3 | Webhook | Teléfono vacío | `400`, `datos_invalidos`; no llama al modelo | – |
| 4 | Webhook | Modelo retirado (`gemini-2.5-flash`), puesto a propósito | 3 intentos, mensaje de respaldo y estado `error_agente` | 7,3 s |
| 5 | Webhook | La consulta del caso 1, con el modelo restaurado | `200`, respuesta correcta | 3,1 s |

En una primera prueba el agente consultó solo la planilla. Se ajustó el system prompt para que use las dos herramientas cuando preguntan por un curso o un precio, y se repitió la prueba (caso 1).

**Caso 1: ejecución por chat**

![Chat](capturas/ejecucion-chat.jpg)

**Caso 5: el agente por dentro, con la pregunta y las herramientas consultadas**

![Agente](capturas/agente-pregunta-y-herramientas.jpg)

**Caso 3: datos incompletos, responde 400**

![Webhook 400](capturas/ejecucion-webhook-400.png)

**Caso 4: falla del modelo, camino de error**

![Camino de error](capturas/ejecucion-error.png)

![Error del modelo tras 3 intentos](capturas/error-modelo-3-intentos.png)

### Comportamiento del agente (PE4)

Estas pruebas se hicieron con la versión anterior del asistente, con el mismo FAQ, modelo y embeddings.

| Caso | Mensaje | Resultado |
|---|---|---|
| Dato inexistente | «¿Qué día empieza Escucha activa?» | No inventa la fecha y deriva |
| Reclamo | «Hice el curso en julio y no me aparece acreditado.» | Deriva al equipo |
| Fuera de alcance | «¿Me recomendás un seguro para mi auto?» | Aclara que solo atiende cursos e inscripciones |
| Ambigua | «cuánto sale?» | Hace una pregunta para aclarar |

**Ingesta y configuración del retriever**

![Ingesta](capturas/pe4-ingesta.png)

![Retriever](capturas/pe4-config-vector-store.png)
