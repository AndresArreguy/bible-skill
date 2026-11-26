---
name: homiletic-determination
description: >
  Diagnostica un pasaje bíblico y su Big Idea para recomendar el método homilético más efectivo,
  con una opción primaria y una secundaria. Usar cuando el usuario ya tenga texto y/o Big Idea y
  pregunte qué estructura usar, qué método le conviene, cómo organizar el sermón, o pida evaluar
  y comparar métodos homiléticos para un pasaje. No arma el bosquejo: diagnostica género, arco y
  forma del texto para recomendar estructura. Marco confesional reformado.
metadata:
  etapa: 2
  produce: recomendacion-homiletica
  anterior: sermon-research
  siguiente: outline-doctor
  hermanas: text-improver
  idioma: es
  version: 1.0.2
---

# Determinación del método homilético

El predicador ya investigó el texto y/o ya tiene una Big Idea. Esta skill diagnostica el
pasaje y recomienda **qué estructura homilética** comunica mejor esa Big Idea, con una opción
primaria, una secundaria y el razonamiento de cada una. El bosquejo le corresponde al predicador;
la auditoría del resultado, a `outline-doctor`.

## Qué hace y qué no hace

- **Hace**: diagnosticar género, arco y forma del texto, y recomendar estructura con razonamiento.
- **No hace**: armar el bosquejo, escribir el sermón, auditar consistencia ni sostener argumentos.
- **Si el pedido es "escribime el sermón completo", decilo y no lo escribas.** Esta skill es
  diagnóstico estructural: devuelve el método con su razonamiento, no el manuscrito. Redactar el
  sermón acá salta el paso donde el predicador decide qué dice cada punto en su propia voz.

Derivaciones, para que el usuario no pida acá lo que no corresponde:

| Si el pedido es… | Va a… |
|---|---|
| Exégesis del pasaje, léxico, contexto | `sermon-research` |
| Bosquejo con puntos y transiciones | el predicador (esta skill se detiene en el método) |
| Revisar un bosquejo: contradicciones, puntos sin texto | `outline-doctor` |
| Reforzar el argumento del sermón | `text-improver` |
| Planificar varios mensajes con un arco | `series-architect` |

## Insumos necesarios

Confirmar que se tiene (y pedir lo que falte):

1. **Texto/referencia bíblica** y rango de versículos.
2. **Big Idea** del sermón, si ya está definida (sujeto + complemento).
3. **Género literario**; si no es obvio, identificarlo primero.
4. Opcional: audiencia, duración, si es parte de una serie expositiva o mensaje aislado.

Si falta el texto o la Big Idea, preguntar antes de continuar. Con solo el texto se puede
recomendar, pero hay que advertir que la recomendación se afina con la Big Idea definida.

**Mini-check de la Big Idea** (30 segundos, antes de diagnosticar): ¿cumple la forma
sujeto + complemento? Si viene vaga ("Dios es fiel", "el amor de Dios"), pedir una versión más
precisa antes de recomendar: con una Big Idea difusa cualquier método parece razonable y la
recomendación pierde sentido.

## PASO 1 — Diagnóstico del texto

Evaluar seis ejes. Cada uno empuja hacia ciertos métodos:

| Eje | Pregunta diagnóstica | Indica... |
|---|---|---|
| **Género** | ¿Narrativa, epístola, poesía/sabiduría, profecía, parábola, discurso? | Narrativa → Stanley, Lowry. Epístola → Tradicional, verso por verso. Sabiduría/proverbio suelto → Big Idea (Robinson). |
| **Arco emocional** | ¿El texto ya trae tensión-resolución, o es proposicional? | Arco fuerte → Stanley o Lowry. Proposicional → Tradicional, tres puntos, verso por verso. |
| **Cantidad de ideas** | ¿Una idea dominante o varias paralelas/secuenciales? | Una → Big Idea, Monológico. Varias estructuradas → Tres puntos, verso por verso. |
| **Densidad argumental** | ¿Requiere explicar cada cláusula para no perder el sentido? | Denso → verso por verso, Tradicional. Fluido → Stanley, Monológico, Lowry. |
| **Conexión redentor-histórica explícita** | ¿El objetivo central es mostrar cómo el texto apunta a Cristo (sobre todo en AT)? | Objetivo central → Greidanus. Objetivo secundario → integrar como parte del GOD/interpretación, no como estructura completa. |
| **Punto de partida pastoral** | ¿Nace de una necesidad del oyente o del texto mismo? | Necesidad → Problema-Solución, Stanley. Texto → Tradicional, verso por verso, Big Idea. |

## PASO 2 — Tabla de métodos

| Método | Estructura | Mejor para | Riesgo si se fuerza |
|---|---|---|---|
| **Andy Stanley** | Yo - Nosotros - Dios - Vos - Nosotros | Narrativas con arco emocional definido; temas de experiencia compartida (ansiedad, apatía, duda). | Terapia con versículos: la experiencia manda y el texto ilustra. |
| **Tradicional expositivo** | Tensión - Introducción - Información - Interpretación - Aplicación | Epístolas con argumento encadenado (Romanos, Gálatas); textos doctrinales donde hay que explicar antes de interpretar. | Clase de teología: mucha información, poca adoración y aplicación al final pegada. |
| **Cabeza-Corazón-Manos** | Entender - Sentir - Actuar | Contenido temático/doctrinal puro (atributos de Dios, doctrina sistemática) sin relato que cargue la emoción. | Fabricar emoción donde el texto no la tiene, u obligar tres pasos a un texto que no se divide así. |
| **Greidanus (redentor-histórico)** | Texto - Contexto canónico - Cristo - Iglesia hoy | AT donde el objetivo central es mostrar cómo el pasaje apunta a Cristo; cuando el riesgo es moralizar el texto. | Alegoría: encontrar a Cristo en cada detalle sin base canónica. |
| **Big Idea (Robinson)** | Sujeto - Complemento - Proposición única desarrollada | Textos con una sola idea dominante y clara; sabiduría o proverbios sueltos. | Repetir la misma idea tres veces con sinónimos y llamarlo desarrollo. |
| **Problema-Solución** | Problema humano - Insuficiencia de soluciones humanas - Solución divina | Temas apologéticos o pastorales (ansiedad, identidad, propósito) donde el oyente llega con necesidad consciente. | Inventar la necesidad que el texto no aborda; solución genérica al final. |
| **Narrativo puro (Lowry)** | Enredo - Complicación - Súbito giro - Resolución - Aplicación celebrativa | Parábolas y narrativas con giro de trama marcado (hijo pródigo, buen samaritano). | Espectáculo: el giro dramático desplaza la exposición. |
| **Verso por verso (running commentary)** | Sigue el orden literal del texto | Pasajes densos donde cada frase requiere explicación (Romanos 8, Efesios 1) y la congregación sigue el texto abierto. | Perder el bosquejo: el sermón se vuelve comentario sin idea central. |
| **Tres puntos clásico** | Punto 1 - Punto 2 - Punto 3 (paralelos, alfabéticos o progresivos) | Textos con estructura proposicional clara de tres partes (fruto del Espíritu, bienaventuranzas en bloques). | Forzar tres divisiones donde el texto tiene dos o cinco. |
| **Monológico (un solo movimiento)** | Una idea desarrollada sin subdivisiones marcadas | Mensajes breves o devocionales; máxima fluidez sin "puntos" visibles. | Que la congregación no pueda retener nada: sin estructura, se recuerda la anécdota y no el texto. |

**Dos métodos que se confunden**: *Big Idea (Robinson)* cuando la idea se va a **enunciar como
proposición** y el sermón la desarrolla (sujeto → complemento); *Monológico* cuando la idea se
desarrolla como **arco único sin puntos visibles**. Si el predicador va a decir "hoy vamos a ver
tres cosas", no es monológico.

## PASO 3 — Desempate y output

**Regla de desempate** cuando dos métodos empatan (aplica en este orden, sin excepciones por
gusto personal):

1. **Fidelidad al género** — el método que respeta la forma del texto gana.
2. **Arco del texto** — si el texto ya trae tensión-resolución, el método que la respeta gana.
3. **Punto de partida pastoral** — solo decide cuando 1 y 2 empatan.
4. **Preferencia del predicador** — nunca decide sola: si el método que prefiere no es el que
gana, decirlo y explicar por qué conviene el otro.

```markdown
### DETERMINACIÓN HOMILÉTICA — [Referencia / Big Idea]

**Texto evaluado**: [referencia]
**Big Idea** (si fue provista): [oración]
**Género**: [narrativa / epístola / etc.]

#### Diagnóstico rápido
[2-4 líneas: cómo puntuó el texto en los seis ejes del PASO 1.]

#### Método recomendado (primario)
**[Nombre del método] — [estructura]**
[2-3 líneas de razonamiento: por qué este método sirve a *este* texto y a *esta* Big Idea,
no de forma genérica.]

#### Método alternativo (secundario)
**[Nombre del método] — [estructura]**
[1-2 líneas: en qué escenario convendría este en vez del primario — otra audiencia, otra
duración, otro énfasis.]

#### Método(s) a evitar para este texto
[Opcional: solo si hay un método obviamente mal calzado, con una línea de por qué.]
```

## Reglas de operación

- **No arma el bosquejo final.** Se detiene en la recomendación del método; el desarrollo de los
  puntos le corresponde al predicador (y su auditoría, a `outline-doctor`).
- **No predicar ni rellenar contenido** del sermón: es diagnóstico estructural, no redacción.
- **Anclar el razonamiento al texto específico.** Una respuesta que serviría igual para cualquier
  pasaje del mismo género no aporta nada.
- **Compatibilidad con el marco reformado**: si se recomienda Greidanus, presentarlo como
  compatible con los demás métodos cuando el AT está en juego; la conexión con Cristo se puede
  integrar en cualquier estructura.
- Si no hay Big Idea, recomendar por género y arco, y decirlo explícitamente.

## En el pipeline

- **Entrada**: texto + Big Idea (la que trae el usuario, o la que se desprenda de las secciones 3
  y 4 del informe exegético) + género del PASO 1 de `sermon-research`.
- **Salida**: método primario y secundario con estructura y razonamiento.
- **Después**: el predicador arma el bosquejo; `outline-doctor` audita consistencia y
  `text-improver` refuerza argumentos.
