<p align="center">
  <img src="assets/social-preview.png" alt="Bible Skill — seis skills que investigan, auditan y afilan un sermón, sin escribirlo" width="100%">
</p>

<h1 align="center">Bible Skill</h1>

<p align="center">
  <a href="https://bible-skill.com"><img alt="sitio" src="https://img.shields.io/badge/sitio-bible--skill.com-f5c84c?style=flat-square&labelColor=0a0a0a"></a>
  <a href="#cat%C3%A1logo"><img alt="seis skills" src="https://img.shields.io/badge/skills-6-ededed?style=flat-square&labelColor=0a0a0a"></a>
  <a href="https://agentskills.io/specification"><img alt="contrato Agent Skills" src="https://img.shields.io/badge/contrato-Agent%20Skills-ededed?style=flat-square&labelColor=0a0a0a"></a>
  <a href="https://github.com/AndresArreguy/bible-skill/releases"><img alt="versión" src="https://img.shields.io/github/v/tag/AndresArreguy/bible-skill?style=flat-square&labelColor=0a0a0a&color=f5c84c&label=versi%C3%B3n"></a>
  <a href="LICENSE"><img alt="licencia MIT" src="https://img.shields.io/github/license/AndresArreguy/bible-skill?style=flat-square&labelColor=0a0a0a&color=f5c84c&label=licencia"></a>
  <img alt="cero sermones escritos por una máquina" src="https://img.shields.io/badge/sermones%20escritos%20por%20IA-0-f5c84c?style=flat-square&labelColor=0a0a0a">
</p>

<p align="center"><a href="README.en.md">Read this in English →</a></p>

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

## Lo que la suite no hace

**No escribe el sermón.** Ninguna skill redacta el manuscrito: `sermon-research` produce el
informe exegético, `homiletic-determination` recomienda el método, `outline-doctor` audita,
`text-improver` aporta argumentos y `series-architect` ordena la serie. El sermón lo escribe el
predicador, y si le pedís el manuscrito a una skill te lo va a decir (o debería) en vez de
inventarte una prédica sin voz.

Tampoco elige por vos doctrina, posiciones escatológicas ni aplicación personal: marca debates,
señala riesgos y devuelve preguntas para que decidas.

## Instalación

**Cualquier agente**, con el CLI de skills (Cursor, Codex, Gemini CLI, Copilot, OpenCode,
Windsurf, Cline, Roo, Kiro, Qwen, Trae y ~70 más, Pi y Claude Code incluidos):

```bash
# todos los agentes detectados
npx skills add AndresArreguy/bible-skill -g -y --all

# o elegir cuáles
npx skills add AndresArreguy/bible-skill -g -y -a pi -a claude-code

# ver la lista sin instalar nada y salir
npx skills add AndresArreguy/bible-skill --json -y
```

`--all` equivale a `--skill '*' --agent '*' -y`. Por defecto enlaza (symlink); agregá `--copy` si tu
sistema o agente no sigue enlaces.

**Claude Code**

```bash
/plugin marketplace add AndresArreguy/bible-skill
/plugin install bible-skill@bible-skill
```

**Pi**

```bash
pi install git:github.com/AndresArreguy/bible-skill
# versión fija (recomendado en producción)
pi install git:github.com/AndresArreguy/bible-skill@v2.0.0
```

> Los tags `v1.0.0` y anteriores son de antes del rename: instalan un paquete que se
> reporta como `biblicos`. Para la marca nueva hay que pinear `v2.0.0` o posterior.

**Manual**: copiar o enlazar `skills/<nombre>/` dentro de `~/.agents/skills/` (global) o
`.agents/skills/` del proyecto.

## Contrato

Cada skill cumple el contrato [Agent Skills](https://agentskills.io/specification): frontmatter
válido, `name` igual al directorio, `description` dentro de los límites y referencias internas que
existen. Antes de mergear, revisar el checklist de [`CONTRIBUTING.md`](CONTRIBUTING.md).

Para confirmar que un agente las cargó, no lo asumas: forzá la carga con `/skill:<nombre>` (Pi y
Claude Code) y, en Pi, `pi list` muestra el paquete instalado.

## Estructura

```
bible-skill/
├── skills/<nombre>/SKILL.md     # instrucciones + frontmatter
│   └── references/              # detalle que se lee a demanda
└── package.json                 # paquete de Pi
```

## Marco

Las skills asumen marco confesional reformado/calvinista e interpretación histórico-redentora
cristocéntrica. Ese marco es explícito en cada skill y no es neutral: si necesitás otra tradición,
los archivos son texto plano y editables, pero el output cambiará.

## Créditos

- **Andres Arreguy** — autor y mantenedor · [@AndresArreguy](https://github.com/AndresArreguy)
- **Jonatan Jaime** — autor y mantenedor · [@jony-jaime](https://github.com/jony-jaime)

Sitio: <https://bible-skill.com>

## Licencia

[MIT](LICENSE) © 2026 Andres Arreguy. Las conexiones bíblicas y las fuentes citadas pertenecen a sus
autores; el texto de las skills se puede reusar y adaptar con atribución.
