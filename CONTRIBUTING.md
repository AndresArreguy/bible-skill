# Contribuir a biblicOS

Cada skill es un directorio con `SKILL.md`. El contrato es el de
[Agent Skills](https://agentskills.io/specification): si una skill no lo cumple, el harness puede
no descubrirla o no cargarla, aunque el contenido sea bueno.

## Estructura

```
skills/<nombre>/
├── SKILL.md          # obligatorio: frontmatter + instrucciones
├── references/       # detalle que el modelo lee sólo cuando lo necesita
└── assets/           # plantillas u otros archivos de salida
```

El nombre del directorio **debe** coincidir con el `name` del frontmatter. Sin `description` o con
frontmatter inválido, la skill no se carga.

## Frontmatter

```yaml
---
name: kebab-case-hasta-64-chars
description: >
  Qué hace y cuándo aplica. Incluir frases de disparo ("Usar cuando..."), sin < ni >, máximo 1024
  caracteres. Es el único mecanismo de routing: si no dice cuándo, no se activa.
metadata:            # convención del repo (ver tabla de etapas abajo)
  etapa: 1
  produce: informe-exegetico
  siguiente: homiletic-determination
  idioma: es
  version: 1.0.0
---
```

Campos permitidos: `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`,
`disable-model-invocation`.

### Etapas (`metadata.etapa`)

Un solo esquema para todas: número del pipeline, o `transversal` si no pertenece a un paso.

| `etapa` | Skill | Rol |
|---|---|---|
| `0` | `series-architect` | Planificación previa: arco de varios mensajes |
| `1` | `sermon-research` | Exégesis |
| `2` | `homiletic-determination` | Método homilético |
| `3` | `outline-doctor` | Auditoría de consistencia |
| `4` | `text-improver` | Fortalecimiento del argumento |
| `transversal` | `biblical-connections` | Estudio devocional, no pertenece al pipeline |

Reglas de contenido:

- **Idioma español.** Términos originales con transliteración.
- **Versión bíblica por defecto**: RVR1960; citar siempre la usada.
- **Citas exactas.** Prohibido inventar o parafrasear versículos, comentarios o autores. Si no hay
  cita verificable, decirlo ("según el enfoque general de [autor]").
- **Incertidumbre visible.** Misma convención en todas las skills: `[verificar]` para cita o
  referencia no confirmada, `[cita no disponible]` cuando se parafrasea, `certeza: alta / media /
  baja` en afirmaciones teológicas discutidas, `[debate abierto]` cuando hay posiciones legítimas.
  Un hueco marcado es aceptable; un dato inventado sin marcar no lo es nunca.
- **Una skill, una responsabilidad.** Si la descripción necesita un "y también", son dos skills.
- **Cuerpo corto.** Menos de 500 líneas; el detalle va a `references/` y se referencia desde
  `SKILL.md`.

## Checklist antes del PR

- [ ] `name` y `description` presentes y dentro de los límites, sin `<>`.
- [ ] `name` == nombre del directorio.
- [ ] `description` dice qué hace **y** cuándo aplica, con las palabras del usuario.
- [ ] Rutas internas relativas al directorio de la skill.
- [ ] Toda referencia a `references/`, `scripts/` o `assets/` apunta a un archivo que existe.
- [ ] "Qué hace / qué no hace" explícito, y derivación a la skill que corresponda.
- [ ] `python scripts/validate-skills.py` pasa en verde.
- [ ] Si tocaste el pipeline, actualizaste las secciones "En el pipeline" de las skills vecinas.

## Agregar una skill

1. `skills/<nombre>/SKILL.md` con el frontmatter de arriba.
2. Sumarla al catálogo del `README.md`.
3. Correr el validador y pegar la salida en el PR.
4. Si reemplaza a otra, decir en el PR cuál queda obsoleta y por qué.

## Commits

Conventional commits: `feat:`, `fix:`, `docs:`, `chore:`. Un PR por skill nueva o por migración de
contrato.
