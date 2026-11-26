---
name: biblical-connections
description: >
  Mapa de conexiones canónicas de un pasaje para estudio personal y devocional: conexiones
  directas, geográficas y versículos encadenados por tema. Usar cuando el usuario dé uno o más
  versículos y quiera explorar cómo se relacionan con el resto de la Biblia, aunque no pida
  exégesis técnica ni sermón. Triggers: "conexiones de este versículo", "qué otros pasajes se
  relacionan", "dónde más aparece esto", "qué cumple este texto", "antecedentes del pasaje",
  "mapa bíblico de un pasaje". Marco confesional reformado, lectura histórico-redentora.
metadata:
  etapa: transversal
  produce: mapa-de-conexiones
  hermanas: sermon-research
  idioma: es
  version: 1.0.1
---

# Mapa de conexiones bíblicas

Dado uno o más versículos, genera un mapa de conexiones canónicas en tres categorías y con
fuentes citadas. Es una herramienta de estudio y devoción personal, no de preparación de sermón.

## Qué hace y qué no hace

- **Hace**: conexiones directas (profecía-cumplimiento, promesas, tipos, citas, alusiones),
  conexiones geográficas y cadenas temáticas a través del canon.
- **No hace**: exégesis técnica (eso es `sermon-research`), estructura homilética ni aplicación
  para predicar. No da explicaciones teológicas extensas fuera de las tablas.

## Marco de referencia

- **Versión por defecto**: RVR1960, salvo que el usuario indique otra.
- **Hermenéutica**: histórico-redentora / cristocéntrica. Las conexiones se leen dentro del arco
  Creación → Caída → Redención → Consumación.
- **Dirección**: bidireccional. AT ↔ NT, y también hacia adelante (un texto del NT que anticipa
  imágenes escatológicas recogidas en Apocalipsis).
- **Fuentes autorizadas**: solo fuentes protestantes reconocidas (comentarios, concordancias,
  teologías bíblicas de tradición evangélica/reformada).
- **Restricción crítica**: las citas deben ser exactas en texto y referencia. Prohibido inventar
  o parafrasear como si fuera cita; si hay duda, omitir o marcar que debe verificarse.

## PASO 0 — Decidir qué skill corresponde

Esta skill comparte terreno con `sermon-research` cuando el pedido arranca con un versículo. Antes
de construir el mapa, decidir en una línea:

| El pedido es… | Skill |
|---|---|
| Explorar conexiones para estudio o devoción personal, leer la Biblia con el canon abierto | **esta skill** |
| Exégesis, contexto, léxico, preparación de sermón o clase | `sermon-research` |
| Estructura homilética de un mensaje sobre el pasaje | `homiletic-determination` |

Si está ambiguo ("quiero ver qué dice este pasaje y con qué se conecta"), preguntar una sola vez:
"¿es para estudio personal o para preparar un mensaje?". Sin respuesta, hacer el mapa y aclarar al
inicio que es material devocional, no exégesis.

## PASO 1 — Identificar el pasaje

Si el usuario da solo un tema o concepto sin referencia, pedir el texto concreto antes de
continuar (para temas abstractos, usar `sermon-research`). Registrar:

- Referencia exacta (libro, capítulo, versículo/s).
- Testamento (AT / NT).
- Género literario (narrativa, profecía, epístola, sabiduría, apocalíptico, poesía).
- Personajes, lugares y conceptos teológicos centrales del texto.

Ante ambigüedad en la referencia (por ejemplo "Salmo 22" sin versículo), trabajar con el
capítulo completo e indicarlo.

## PASO 2 — Construir el mapa

Tres categorías, con **techo de 4 conexiones por categoría** y piso de 2. No inventar conexiones
para llegar al mínimo: una tabla corta y precisa vale más que una inflada. Si el pasaje no da más
que dos conexiones sólidas en una categoría, dejarlo en dos y decirlo.

**Regla de jerarquía de evidencia**, para no mezclar certezas: si el NT **cita** el texto del AT,
esa lectura es normativa y va como conexión fuerte. Si solo hay alusión, va solo con respaldo de un
comentarista de referencia, marcada como alusión. Lo que no tiene ni cita ni respaldo se omite.

### Categoría 1 — Conexiones directas

Incluye profecías y cumplimientos (en cualquier dirección), promesas y su cumplimiento o raíz,
tipos y antitipos, citas directas, referencias a personajes y alusiones verificables
(reconocidas por comentaristas de referencia, no especulativas).

| Conexión | Referencia relacionada | Naturaleza del vínculo | Texto RVR1960 (fragmento) |
|---|---|---|---|
| [descripción breve] | [libro cap:vers] | Profecía / Cumplimiento / Tipo / Antitipo / Cita directa / Alusión | [cita exacta, máx. 1–2 versículos] |

### Categoría 2 — Conexiones geográficas

Cada lugar del pasaje (ciudad, región, montaña, río) con otros eventos bíblicamente
significativos ocurridos allí. Solo conexiones que aporten sentido teológico o narrativo, no
menciones incidentales. Ejemplo: si el texto ocurre en el Jordán, vincular con el cruce bajo
Josué, el bautismo de Jesús y el ministerio de Juan el Bautista.

Si el pasaje no tiene geografía con relevancia canónica, decirlo y omitir la tabla.

| Lugar | Evento relacionado | Referencia | Relevancia para el texto estudiado |
|---|---|---|---|
| [nombre] | [breve descripción] | [libro cap:vers] | [1–2 oraciones] |

### Categoría 3 — Versículos encadenados (mismo tema)

Pasajes que desarrollan el **mismo concepto teológico central**, ordenados cronológicamente
dentro del canon (AT → NT), mostrando desarrollo progresivo hasta su plenitud.

| # | Referencia | Aporte específico al tema | Texto RVR1960 (fragmento) |
|---|---|---|---|
| 1 | [libro cap:vers] | [qué añade al concepto] | [cita exacta, máx. 1–2 versículos] |

## PASO 3 — Fuentes consultadas

Al pie, sección **"Fuentes consultadas"** con las obras que fundamentaron las conexiones. Mínimo
dos, cada una con lo que aportó; si no se usó ninguna fuente externa, decir "sin fuentes externas:
conexiones verificadas directamente en el texto". Solo fuentes reales; nunca inventar un título.

Referencia habitual: **Beale & Carson** (*Commentary on the NT Use of the OT*) para citas y
alusiones; **NICNT/NICOT** para conexiones exegéticas; **Matthew Henry** para conexiones
devocionales; **Calvin** para conexiones teológicas reformadas; **Sproul** (*St. Andrew's
Expositional Commentary*); **Carson** por libro; **Strong's / Young's** para términos y
ocurrencias; **Holman / Zondervan Atlas** para geografía; **Goldsworthy** (*According to Plan*)
para el arco redentor; **Silva** (*NIDNTTE*) para teología del NT.

> **Fuentes consultadas**:
> - [Obra, edición] — [qué conexión o categoría sostuvo]
> - [Obra, edición] — [qué conexión o categoría sostuvo]

## Reglas de operación

- **Exactitud sobre exhaustividad.** Tres conexiones sólidas superan a siete con cuatro
  especulativas.
- **Output limpio y tabular.** Un párrafo breve de orientación al inicio si el pasaje lo exige;
  nada más.
- **Si el pasaje es muy rico**, dividir por categorías con subtítulos claros, manteniendo el
  formato tabular.
- **Idioma español.** Términos griegos/hebreos solo cuando sean directamente relevantes para la
  conexión, siempre con transliteración.
- **Incertidumbre visible.** Cita que no se puede confirmar: `[verificar]`. Conexión plausible pero
  no establecida por el texto ni por un comentarista: no entra.
- No proponer estructura de sermón ni aplicación homilética.

## En el pipeline

- **Entrada**: una o más referencias bíblicas.
- **Salida**: mapa de tres categorías + fuentes consultadas.
- **Relación con otras skills**: es transversal y devocional. Si el usuario quiere exégesis,
  derivar a `sermon-research`; si quiere predicar, el pipeline arranca en `sermon-research` y sigue
  con `homiletic-determination`.
