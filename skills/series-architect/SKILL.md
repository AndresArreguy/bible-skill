---
name: series-architect
description: >
  Diseña el arco narrativo de una serie de sermones: una sola Big Idea rectora que unifica varios
  textos, repartidos en actos con progresión, función y título por mensaje. Usar cuando el usuario
  quiera planificar una serie, "unir varios textos", armar un ciclo de predicación de varias
  semanas o decidir en qué orden predicar pasajes relacionados. No exegesiza cada texto ni escribe
  los sermones.
metadata:
  etapa: 0
  produce: arco-de-serie
  hermanas: sermon-research, outline-doctor
  idioma: es
  version: 1.0.1
---

# Series architect — arco de una serie

Una serie no es una lista de sermones sobre el mismo tema: es un arco que avanza. Si los mensajes
se pueden reordenar sin que nada se rompa, no hay arco, hay catálogo.

## Qué hace y qué no hace

- **Hace**: la Big Idea rectora, la selección y el orden de textos, el arco en actos, la función de
  cada mensaje y los títulos.
- **No hace**: el informe exegético de cada texto (`sermon-research`), el método homilético de cada
  mensaje (`homiletic-determination`) ni auditarlos (`outline-doctor`).
- **Tampoco escribe los mensajes.** Si el pedido es escribir los sermones de la serie, decilo: acá
  se define el arco y la función de cada mensaje, no el texto de cada uno.

## Insumos

1. **Punto de partida**: un tema/necesidad de la congregación, un libro o bloque bíblico, o una
   lista de textos que el usuario ya tiene en mente.
2. **Cantidad de mensajes** y **frecuencia** (semanal, cada quince días, mensual).
3. **Calendario**: fechas relevantes, festividades, eventos de la iglesia, si aplica.
4. **Audiencia** y nivel bíblico de la congregación.

Si el usuario trae solo un tema, el trabajo es proponer textos; si trae solo textos, el trabajo es
encontrar la idea que los une sin forzarla.

## PASO 1 — Big Idea rectora

Una sola oración que sostenga toda la serie.

- **Debe ser lo bastante amplia** para que N textos aporten algo distinto.
- **Lo bastante específica** para no ser "Dios es bueno" ni "el evangelio".
- **Derivada de los textos**, no de un título atractivo.

Probar: si dos mensajes de la serie podrían predicarse sin la rectora, la rectora no está
haciendo trabajo. Si la rectora ya contiene todo lo que dicen los mensajes, la serie sobra.

## PASO 2 — Seleccionar y ordenar textos

Criterios de selección:

- **Cada texto sostiene su lugar.** No versículos decorativos para completar semanas.
- **Sin prueba-texto**: no fragmentos arrancados de su contexto para forzar el tema.
- **Cobertura canónica razonable**: si la serie es sobre un concepto, al menos un texto del AT y
  uno del NT que muestren desarrollo, salvo que la serie sea expositiva de un solo libro.
- **Unidad de predicación real**: cada semana debe haber una unidad que se pueda predicar, no un
  versículo suelto.
- **Progresión**: el orden debe construir, no repetir. Alternar texto denso con narrativa,
  exhortación con consuelo.

Si el usuario insiste en un texto que no encaja, decirlo y ofrecer dónde sí encajaría.

## PASO 3 — Armar el arco en actos

Estructura típica de 3 a 5 actos según la cantidad de mensajes:

| Acto | Función | Qué hace con el oyente |
|---|---|---|
| **1. Planteo** | Presenta la tensión o la pregunta que la serie responde | Lo pone en la escena; reconoce su situación |
| **2. Profundización** | Muestra por qué las soluciones fáciles no alcanzan | Aumenta la tensión; desarma atajos |
| **3. Giro** | El punto donde Dios responde: Cristo y el evangelio | Alivia la tensión desde el texto, no desde el consejo |
| **4. Consecuencia** | Qué cambia en la vida y en la iglesia | Llama a una respuesta concreta |
| **5. Cierre** (opcional) | Consumación o envío | Manda a vivir lo recibido |

Reglas del arco:

- **La tensión crece hasta el giro.** Si el giro está en el primer mensaje, el resto se vuelve
  repetición; si nunca llega, la serie es una serie de diagnósticos.
- **El giro es cristológico.** La serie no puede resolver el problema con moralina.
- **Cada mensaje se predica solo.** Alguien que llega en la semana 4 debe entenderlo, y quien
  escuchó todo debe notar el avance.
- **Nada de semanas de relleno.** Si un mensaje no mueve el arco, se corta.

## PASO 4 — Definir cada mensaje

Para cada semana:

1. **Texto** con referencia exacta y unidad delimitada.
2. **Función en el arco**: plantea, profundiza, gira, aplica, cierra.
3. **Idea del mensaje**: una oración subordinada a la rectora.
4. **Título**: frase en lenguaje del oyente, no etiqueta teológica.
5. **Conexión con la semana anterior y la siguiente**: una línea cada una.
6. **Riesgo**: qué podría salir mal en ese punto (moralismo, alegoría, repetición).

## Output — Arco de serie

```markdown
### ARCO DE SERIE — [Título de la serie]

**Big Idea rectora**: [una oración]
**Mensajes**: [n] · **Frecuencia**: [semanal / quincenal] · **Duración estimada**: [fechas]
**Audiencia**: [quiénes son]

#### Por qué esta serie ahora
[2-3 líneas: la necesidad o el momento de la congregación que la justifica.]

#### Estructura en actos
| Acto | Mensajes | Función | Tensión que maneja |
|---|---|---|---|
| 1. Planteo | 1 | … | … |

#### Mensajes
| # | Texto | Título | Idea del mensaje | Función en el arco |
|---|---|---|---|---|
| 1 | [ref] | [título] | [una oración] | Planteo |

#### Detalle por mensaje

**Mensaje 1 — [título]**
- **Texto**: [referencia y unidad]
- **Función**: [planteo/profundización/giro/consecuencia/cierre]
- **Idea**: [una oración]
- **Enlace anterior / siguiente**: [una línea cada uno]
- **Riesgo**: [qué cuidar]

**Mensaje 2 — […]**
[...]

#### Chequeo del arco
- [ ] La Big Idea rectora aparece en todos los mensajes sin repetirse.
- [ ] La tensión crece y el giro está en el acto 3 (o el penúltimo).
- [ ] Cada mensaje se entiende solo.
- [ ] No hay textos decorativos ni prueba-texto.
- [ ] El giro es cristológico, no moral.
- [ ] El cierre envía, no solo resume.
```

## Reglas de operación

- **Una sola rectora.** Si aparecen dos, la serie son dos series.
- **No prometer lo que los textos no dan.** Si un texto no sostiene la rectora, no entra para
  completar el número de semanas.
- **La serie no reemplaza la exégesis.** Cada mensaje se investiga con `sermon-research` y se
  audita con `outline-doctor`; el arco solo ordena.
- **Calendario realista**: no planificar 12 mensajes de un libro denso si la congregación escucha
  cada quince días.
- **Idioma español**, títulos cortos y predicables.

## En el pipeline

- **Entrada**: tema o lista de textos + cantidad de mensajes + calendario.
- **Salida**: rectora, actos, tabla de mensajes y detalle con funciones y riesgos.
- **Derivaciones**: cada mensaje → `sermon-research` y `homiletic-determination`; auditoría de
  bosquejos → `outline-doctor`; argumentos flojos → `text-improver`.
