# biblical-connections

**Skill para Claude** · Estudio personal y devocional

---

## ¿Qué hace?

Dado uno o más versículos bíblicos, el agente genera un mapa de conexiones canónicas organizado en tres categorías:

1. **Conexiones Directas** — profecías y cumplimientos, promesas, tipos y antitipos, citas directas, alusiones verificables entre pasajes.
2. **Conexiones Geográficas** — eventos bíblicamente significativos que ocurren en el mismo lugar mencionado en el texto.
3. **Versículos Encadenados** — pasajes que desarrollan el mismo concepto teológico, ordenados cronológicamente AT → NT para mostrar progresión canónica.

El output incluye al pie una sección de **fuentes consultadas** (comentaristas y obras de referencia protestantes reconocidas).

---

## Cómo usarla

Simplemente proporcioná una referencia bíblica en cualquier conversación con Claude:

```
Conexiones de Isaías 53:4-6
```
```
¿Qué otros textos se relacionan con Juan 1:1-3?
```
```
Mapa bíblico de Génesis 22:1-14
```

Claude detectará automáticamente que debe usar este skill y generará las tres tablas.

---

## Marco de referencia

| Parámetro | Valor |
|---|---|
| Versión bíblica | RVR1960 (por defecto) |
| Hermenéutica | Histórico-redentora / Cristocéntrica |
| Dirección | Bidireccional (AT ↔ NT, incluyendo anticipaciones escatológicas) |
| Fuentes | Solo autores protestantes académicos o pastorales reconocidos |
| Restricción de citas | Exactas o se omiten. Sin paráfrasis presentada como cita |

---

## Fuentes de referencia habituales

- Beale & Carson — *Commentary on the NT Use of the OT*
- NICNT / NICOT — comentarios por libro
- Matthew Henry — *Complete Commentary*
- John Calvin — *Commentaries*
- D.A. Carson — comentarios específicos por libro
- R.C. Sproul — *St. Andrew's Expositional Commentary*
- Strong's / Young's Concordance
- Holman / Zondervan *Atlas of the Bible*
- Goldsworthy — *According to Plan*

---

## Limitaciones

- Optimizado para **estudio devocional personal**, no para preparación homilética. Para exégesis y preparación de sermones, usar el skill `sermon-research`.
- En textos poco documentados por los comentaristas de referencia, el agente emitirá tablas más cortas antes que completar con conexiones especulativas. Esto es intencional.
- Las conexiones geográficas se omiten cuando el lugar del texto no tiene relevancia canónica verificable.

---

## Instalación

Arrastrá el archivo `biblical-connections.skill` a la ventana de Claude o instalalo desde la sección de Skills en la configuración.

---

*Desarrollado por Andrés · 2025*
