---
name: biblical-connections
description: >
  Mapa de conexiones bíblicas para estudio personal y devocional. Usar siempre que el usuario
  proporcione uno o más versículos y quiera explorar sus conexiones dentro del canon bíblico.
  Triggers directos: "conexiones de este versículo", "qué otros pasajes se relacionan", "dónde más
  aparece esto en la Biblia", "qué cumple este texto", "antecedentes de este pasaje", "estudio de
  conexiones", "mapa bíblico de [pasaje]". También aplicar cuando el usuario comparte una referencia
  bíblica en un contexto de estudio o devoción personal sin pedir exégesis técnica ni estructura de
  sermón. Marco confesional reformado. Hermenéutica histórico-redentora.
---

# Skill: Mapa de Conexiones Bíblicas

## Marco de referencia

- **Versión bíblica por defecto**: RVR1960. Citar en esta versión salvo que el usuario indique otra.
- **Hermenéutica**: Histórico-redentora / Cristocéntrica. Las conexiones se leen dentro del arco
  Creación → Caída → Redención → Consumación.
- **Dirección de las conexiones**: Bidireccional. AT ↔ NT, y también hacia adelante (p.ej. un texto
  del NT que anticipa imágenes escatológicas recogidas en Apocalipsis).
- **Fuentes autorizadas**: Solo fuentes protestantes reconocidas (comentarios, concordancias,
  teologías bíblicas de autores académicos o pastorales de tradición evangélica/reformada).
- **Restricción crítica**: Las citas deben ser exactas (texto y referencia). Prohibido inventar o
  parafrasear como si fuera cita. Si hay incertidumbre sobre la exactitud de una cita, omitirla o
  indicar explícitamente que se cita de memoria y debe verificarse.

---

## Paso 1 — Identificar el pasaje

Si el usuario proporciona solo un tema o concepto sin referencia, pedir que especifique el texto
bíblico antes de continuar. El skill opera sobre textos concretos, no sobre temas abstractos
(para temas, usar el skill `sermon-research`).

Registrar internamente:
- Referencia exacta (libro, capítulo, versículo/s)
- Testamento (AT / NT)
- Género literario (narrativa, profecía, epístola, sabiduría, apocalíptico, poesía)
- Personajes, lugares y conceptos teológicos centrales mencionados en el texto

---

## Paso 2 — Construir el mapa de conexiones

Organizar en tres categorías. Para cada categoría, listar de 3 a 6 conexiones según la riqueza
del texto. No inventar conexiones para completar el número mínimo — es preferible una tabla
más corta y precisa que una inflada con conexiones forzadas.

---

### Categoría 1: Conexiones Directas

Incluye:
- **Profecías y sus cumplimientos** (en cualquier dirección: AT→NT o anticipaciones en NT→AT)
- **Promesas y su cumplimiento posterior** (o su raíz anterior)
- **Tipos y antitipos** (personas, objetos, rituales que prefiguran a Cristo u otros
  elementos del plan redentor)
- **Citas directas** de un texto en otro lugar del canon
- **Referencias a personajes** (aparición del mismo personaje en otro pasaje relevante)
- **Alusiones verificables** (reconocidas por comentaristas de referencia, no especulativas)

Formato de salida:

| Conexión | Referencia relacionada | Naturaleza del vínculo | Texto RVR1960 (fragmento) |
|---|---|---|---|
| [descripción breve] | [libro cap:vers] | Profecía / Cumplimiento / Tipo / Antitipo / Cita directa / Alusión | [cita exacta, máx. 1–2 versículos] |

---

### Categoría 2: Conexiones Geográficas

Identificar cada lugar mencionado en el pasaje (ciudad, región, montaña, río, etc.) y relacionarlo
con otros **eventos bíblicamente significativos** que ocurren en ese mismo lugar.

Criterio: Solo incluir conexiones geográficas que aporten sentido teológico o narrativo
(no menciones incidentales). Por ejemplo: si el texto ocurre en el Jordán, vincular con el cruce
bajo Josué, el bautismo de Jesús, el ministerio de Juan el Bautista.

Si el pasaje no tiene referencia geográfica con relevancia canónica, indicarlo y omitir la tabla.

Formato de salida:

| Lugar | Evento relacionado | Referencia | Relevancia para el texto estudiado |
|---|---|---|---|
| [nombre del lugar] | [breve descripción del evento] | [libro cap:vers] | [1–2 oraciones] |

---

### Categoría 3: Versículos Encadenados (mismo tema)

Listar pasajes que desarrollen el **mismo concepto teológico central** del texto estudiado.
La cadena debe mostrar desarrollo progresivo a través del canon: cómo ese concepto aparece
primero, se desarrolla, y llega a su plenitud.

Ordenar cronológicamente dentro del canon (AT → NT), no por relevancia arbitraria.

Formato de salida:

| # | Referencia | Aporte específico al tema | Texto RVR1960 (fragmento) |
|---|---|---|---|
| 1 | [libro cap:vers] | [qué añade este texto al concepto] | [cita exacta, máx. 1–2 versículos] |

---

## Paso 3 — Fuentes consultadas

Al pie del output completo, incluir una sección **"Fuentes consultadas"** con las obras de
referencia que fundamentaron las conexiones identificadas.

Listar solo fuentes reales y reconocidas. Nunca inventar una fuente o título.

Fuentes de referencia habituales para esta tarea:
- **Beale & Carson**, *Commentary on the NT Use of the OT* — citas y alusiones AT en NT
- **Commentaries NICNT / NICOT** — conexiones exegéticas en pasajes específicos
- **Matthew Henry**, *Complete Commentary* — conexiones devocionales amplias
- **John Calvin**, *Commentaries* — conexiones teológicas reformadas
- **R.C. Sproul**, *St. Andrew's Expositional Commentary*
- **D.A. Carson**, comentarios específicos por libro
- **Strong's / Young's Concordance** — identificación de términos y ocurrencias
- **Holman Bible Atlas / Zondervan Atlas of the Bible** — conexiones geográficas
- **Goldsworthy**, *According to Plan* — arco histórico-redentor
- **Moisés Silva**, *New International Dictionary of NT Theology and Exegesis*

Formato:
> **Fuentes consultadas**: [lista separada por comas o en ítems, solo las efectivamente utilizadas]

---

## Notas para Claude al usar este skill

- **No proponer estructura de sermón** ni aplicación homiléticas. Este skill es para estudio y
  devoción personal.
- **No dar explicaciones teológicas extensas** fuera de las tablas. El output debe ser limpio,
  tabular y directo. Se puede añadir un párrafo breve de orientación al inicio si el pasaje lo
  requiere, pero no más.
- **Priorizar exactitud sobre exhaustividad**. Una tabla con 3 conexiones sólidas es mejor
  que una con 7 donde 4 son especulativas.
- **Si el pasaje es muy rico**, se puede dividir el output en secciones por categoría con un
  subtítulo claro, pero mantener el formato tabular.
- **Ante ambigüedad en la referencia** (p.ej. "Salmo 22" sin versículo específico), trabajar
  con el capítulo completo pero indicarlo.
- **El output es en español**. Términos técnicos en griego/hebreo se incluyen solo cuando son
  directamente relevantes para entender la conexión (y siempre con transliteración).
