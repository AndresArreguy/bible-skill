# biblicOS

Skills para agentes de IA dedicadas al estudio bíblico y a la preparación de sermones, con marco
confesional reformado y hermenéutica histórico-redentora.

Cada skill es un directorio con `SKILL.md` y sigue el contrato [Agent Skills](https://agentskills.io/specification),
así que funciona en Pi, Claude Code y cualquier harness compatible.


## Catálogo

| Skill | Qué hace | Cuándo se dispara |
|---|---|---|
| [`sermon-research`](skills/sermon-research/SKILL.md) | Informe exegético: contexto, léxico, historia de la redención, afirmaciones teológicas, dificultades | El usuario pide exégesis, estudio de una palabra o concepto, o investigación previa a predicar |
| [`homiletic-determination`](skills/homiletic-determination/SKILL.md) | Diagnostica el texto y recomienda método homilético primario y secundario | Ya hay texto y/o Big Idea y falta decidir la estructura |
| [`outline-doctor`](skills/outline-doctor/SKILL.md) | Audita un bosquejo: contradicciones, inconsistencias teológicas, saltos lógicos, puntos sin texto | Hay un bosquejo o sermón escrito y se quiere revisar antes de predicar |
| [`text-improver`](skills/text-improver/SKILL.md) | Propone argumentos que robustecen la idea: premisas faltantes, objeciones, evidencia | El sermón se cae cuando lo escuchan y hay que fortalecer el argumento |
| [`series-architect`](skills/series-architect/SKILL.md) | Arco narrativo de una serie: una Big Idea rectora, actos y función de cada mensaje | Se quiere planificar un ciclo de varios mensajes o unir varios textos |
| [`biblical-connections`](skills/biblical-connections/SKILL.md) | Mapa de conexiones canónicas para estudio personal y devocional | Se comparte un versículo y se quieren ver sus conexiones (transversal, no homilética) |

## Flujo típico

```
sermon-research ──► homiletic-determination ──► (bosquejo del predicador)
                                                        │
                                        ┌───────────────┼───────────────┐
                                        ▼               ▼               ▼
                                  outline-doctor   text-improver   series-architect
                                  (consistencia)   (argumento)     (varios mensajes)

biblical-connections  ← transversal, estudio devocional
```

`series-architect` puede ir primero cuando el punto de partida es una serie y no un texto.

## Instalación

**Pi**

```bash
pi install git:github.com/AndresArreguy/biblicOS
```

**Claude Code**

```bash
/plugin marketplace add AndresArreguy/biblicOS
/plugin install biblicos@biblicos
```

**Cualquier harness con el CLI de skills**

```bash
npx skills add AndresArreguy/biblicOS -g -y
```

**Manual**: copiar o enlazar `skills/<nombre>/` dentro de `~/.agents/skills/` (global) o
`.agents/skills/` del proyecto.

## Contrato y validación

Las skills se validan contra el contrato vigente antes de mergear:

```bash
python scripts/validate-skills.py
# o
npm run validate
```

Comprueba frontmatter, límites de `name` y `description`, coincidencia con el directorio,
referencias internas que existan y tamaño del cuerpo. Ver [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Estructura

```
biblicOS/
├── skills/<nombre>/SKILL.md     # instrucciones + frontmatter
│   └── references/              # detalle que se lee a demanda
├── scripts/validate-skills.py   # gate de contrato
└── package.json                 # paquete de Pi
```

## Marco

Las skills asumen marco confesional reformado/calvinista e interpretación histórico-redentora
cristocéntrica. Ese marco es explícito en cada skill y no es neutral: si necesitás otra tradición,
los archivos son texto plano y editables, pero el output cambiará.
