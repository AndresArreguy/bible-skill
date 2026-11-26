---
name: text-improver
description: >
  Propone argumentos que hacen más robusta la idea de un sermón: premisas que faltan, objeciones sin
  responder, evidencia exegética y canónica para sostener cada afirmación. Usar cuando el usuario
  tenga el sermón o el bosquejo y pida "cómo lo hago más fuerte", "qué le falta al argumento",
  "responder objeciones" o reforzar una idea que se cae cuando la escuchan. No reescribe el sermón
  ni audita contradicciones; agrega estructura argumental.
metadata:
  etapa: 4
  produce: propuestas-de-argumento
  hermanas: outline-doctor, sermon-research
  idioma: es
  version: 1.0.1
---

# Text improver — robustecer el argumento

Un sermón débil no siempre falla por exégesis: falla porque afirma sin sostener, promete sin
fundamento o deja la objeción más obvia sin respuesta. Esta skill agrega los argumentos que
faltan, en el lugar exacto donde faltan.

## Qué hace y qué no hace

- **Hace**: diagnosticar la solidez argumental y proponer argumentos concretos —exegéticos,
  canónicos, teológicos, pastorales y apologéticos— con su ubicación en el bosquejo.
- **No hace**: detectar contradicciones (`outline-doctor`), rehacer la exégesis
  (`sermon-research`) ni escribir el sermón en la voz del predicador.
- **Si el pedido es "escribime el sermón completo", decilo y no lo escribas.** Devuelve argumentos
  ubicados y listos para que el predicador los diga con su voz, no párrafos para leer.

## Insumos

1. **Bosquejo o sermón** con sus puntos y la Big Idea declarada.
2. **Texto(s) base** y versión usada.
3. **Audiencia**, para calibrar qué objeción es real y cuál es imaginaria.
4. Opcional: el informe exegético, para no proponer evidencia que el texto no tiene.

## PASO 1 — Diagnosticar la solidez

Para cada afirmación central del sermón, preguntar:

| Chequeo | Pregunta | Síntoma de debilidad |
|---|---|---|
| **Necesidad** | ¿El sermón muestra por qué esto importa, o lo asume? | El oyente asiente y no cambia nada. |
| **Base** | ¿La afirmación se apoya en el texto o en la experiencia del predicador? | "Todos sabemos que…" como premisa. |
| **Premisa faltante** | ¿Qué habría que creer para que la conclusión se siga? | El paso no se explica. |
| **Objeción** | ¿Cuál es la primera réplica del oyente? ¿Está respondida? | La objeción aparece y el sermón sigue de largo. |
| **Alternativa** | ¿Se muestra por qué otras lecturas no alcanzan? | La propuesta compite sin defensa. |
| **Prueba** | ¿Hay un ejemplo, un contraste o una consecuencia que lo haga visible? | Todo queda en abstracción. |

Marcar cada afirmación como **sólida**, **débil** o **sin base**. Solo se trabaja sobre las dos
últimas: agregar argumentos a lo que ya está bien es inflar.

## PASO 2 — Elegir el tipo de argumento

No todo se arregla con más versículos cruzados. Elegir según el hueco:

| Tipo | Cuándo | Cómo se construye |
|---|---|---|
| **Exegético** | Falta base en el texto mismo | Precisar la cláusula, el conector o el término que sostiene la afirmación (remitir a `sermon-research` si hace falta el estudio). |
| **Canónico** | La afirmación necesita respaldo en el resto de la Escritura | Un texto paralelo que dice lo mismo, o el desarrollo del concepto AT → NT. |
| **Teológico** | Falta la premisa doctrinal | Nombrar la doctrina con precisión (por ejemplo, unión con Cristo, adopción, pacto) en vez de un lugar común. |
| **Pastoral** | La verdad no aterriza | Un caso concreto, una consecuencia para esta congregación, un costo real de creerlo. |
| **Apologético** | Hay una objeción viva | Estructura objeción → por qué es razonable → respuesta desde el texto. |
| **Narrativo/ilustrativo** | Falta que se vea | Una imagen breve que ilumine, no que reemplace el argumento. |

Regla: cada afirmación débil recibe **un** argumento nuevo como máximo. Dos o tres argumentos por
punto convierten el sermón en clase.

## PASO 3 — Estructurar la objeción

Cuando el hueco es una objeción, trabajarla en cuatro movimientos:

1. **Formularla en su versión más fuerte**, como la diría alguien que no es creyente o que sufre.
2. **Reconocer lo que tiene de cierto** (sin concesiones falsas ni caricatura).
3. **Responder desde el texto**, no desde la experiencia.
4. **Mostrar qué cambia** si la respuesta es verdadera.

Una objeción respondida con "eso es falta de fe" no está respondida: está esquivada.

## PASO 4 — Ubicar la propuesta

Indicar dónde entra: qué punto, después de qué frase, y qué se reemplaza o se agrega. Una
propuesta sin ubicación no es accionable.

## Output — Propuestas de argumento

```markdown
### PROPUESTAS DE ARGUMENTO — [Título / Referencia]

**Big Idea declarada**: [una oración]
**Diagnóstico general**: [3-4 líneas: dónde el sermón se sostiene y dónde se cae]

#### Afirmaciones evaluadas
| # | Afirmación (cita) | Estado | Qué falta |
|---|---|---|---|
| 1 | "…" (punto 2) | Débil | Premisa que conecte el v. 3 con la conclusión |

#### Propuestas

**Propuesta 1 — [tipo: exegético/canónico/teológico/pastoral/apologético/narrativo]**
- **Dónde**: [punto y frase del bosquejo]
- **Hueco que cubre**: [1-2 líneas]
- **Argumento propuesto**: [3-5 líneas, listo para que el predicador lo diga con su voz]
- **Evidencia**: [referencia textual exacta; si depende del informe exegético, remitir a la sección]
- **Riesgo**: [qué lo debilitaría o qué no conviene afirmar de más]

**Propuesta 2 — […]**
[...]

#### Objeciones a incorporar
| Objeción (versión fuerte) | Qué tiene de cierto | Respuesta desde el texto |
|---|---|---|

#### Lo que no hay que agregar
[2-3 líneas: argumentos tentadores que no conviene usar —datos dudosos, estadísticas sin fuente,
ilustraciones que desplazan el texto.]
```

## Reglas de operación

- **Más argumento no es más texto.** Distinguir explícitamente "esto lo hace más sólido" de "esto
  lo hace más largo".
- **Nada de datos sin fuente.** Ni estadísticas, ni citas de autores, ni estudios: si no hay fuente
  verificable, no entra.
- **Evidencia con referencia exacta.** Un argumento sin versículo o sin doctrina nombrada es una
  opinión mejor escrita.
- **Respetar la voz del predicador.** Proponer el argumento, no la redacción final del párrafo.
- **No tocar la Big Idea.** Si el diagnóstico revela que la idea central no se sostiene, derivar a
  `outline-doctor` o al informe exegético.
- **Idioma español**, concreto, sin jerga académica innecesaria.

## En el pipeline

- **Entrada**: bosquejo o sermón + texto base + audiencia.
- **Salida**: propuestas de argumento ubicadas, con evidencia y riesgos.
- **Derivaciones**: contradicciones o inconsistencias teológicas → `outline-doctor`; falta de base
  exegética → `sermon-research`; varios mensajes → `series-architect`.
