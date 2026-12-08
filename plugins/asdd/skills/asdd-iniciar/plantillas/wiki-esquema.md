---
titulo: Esquema de la wiki
tipo: esquema
estado: verificado
fuentes: []
actualizado: {{FECHA}}
---

# Esquema de la wiki

`docs/wiki/` es la base de conocimiento de {{PROYECTO}} sobre su dominio ({{DOMINIO}}). Claude la escribe y la mantiene; las personas la leen y la corrigen. El conocimiento de las fuentes oficiales se compila una vez en páginas por tema, con lo que el proyecto comprobó en la práctica, en lugar de redescubrirlo leyendo las fuentes en cada consulta.

## Capas

| Capa | Dónde | Quién escribe |
|---|---|---|
| Fuentes | [`docs/00-analisis/referencias/`](../00-analisis/referencias/README.md) | Nadie: **solo lectura** |
| Evidencia propia | Resultados reales del proyecto, pruebas, [pendientes](../00-analisis/pendientes.md) (ver "Fuentes de evidencia" en [verificacion](../02-diseno/verificacion.md)) | El flujo ASDD |
| Wiki | `docs/wiki/`: síntesis por tema, resúmenes de fuentes, discrepancias | Claude |
| Esquema | Esta página | Claude y el usuario, de común acuerdo |

La wiki es conocimiento del dominio, no especificación: **no reemplaza a las ES-NN ni a los ADR**. Si un tema de la wiki implica cambiar una regla del sistema, primero se actualiza la especificación.

## Tipos de página

| Tipo | Contenido |
|---|---|
| `tema` | Un tema del dominio: qué dice la fuente, qué hace el proyecto y en qué difieren |
| `fuente` | Resumen de un documento de `referencias/`: qué contiene, dónde buscar, qué páginas alimenta (en `fuentes/`) |
| `sintesis` | Análisis transversal o respuesta reutilizable, como [discrepancias](discrepancias.md) |

## Convenciones

- Nombres de archivo en kebab-case. Enlaces Markdown relativos normales (`[texto](pagina.md)`).
- Cada página empieza con frontmatter (salvo [index](index.md) y [log](log.md), que son catálogo e historial):
  ```yaml
  ---
  titulo: Título de la página
  tipo: tema | fuente | sintesis | esquema
  estado: verificado | borrador
  fuentes: [documento y sección]
  actualizado: AAAA-MM-DD
  ---
  ```
- `estado: verificado` = cada afirmación sale de una fuente citada (con sección) o de evidencia propia. `borrador` = hay algo sin respaldar, marcado en línea con `⚠️ verificar`.
- Cada página de tema separa tres cosas: lo que dice la fuente, **"En el proyecto:"** lo que hace el sistema (con enlace al código), y **"Diferencia fuente vs. práctica"** cuando la realidad difiere de lo escrito. Toda diferencia nueva se agrega también a [discrepancias](discrepancias.md).
- Rigen también aquí las reglas que no se negocian del `CLAUDE.md` o `AGENTS.md` (secretos, datos personales, ambientes).

## Operaciones

### Ingerir una fuente
Cuando se agrega un documento a `referencias/`:
1. Leerlo. Si es grande, leer su índice y buscar con grep las secciones; no leerlo entero.
2. Crear `fuentes/<nombre>.md` con su resumen y la lista de páginas que afecta.
3. Actualizar esas páginas: datos nuevos, `fuentes` del frontmatter, `actualizado`. Si contradice algo ya escrito, anotar las dos versiones y cuál vale, y registrarlo en [discrepancias](discrepancias.md).
4. Crear páginas para los temas nuevos.
5. Actualizar [index](index.md) y agregar una entrada a [log](log.md).

### Registrar evidencia
Después de un resultado real o un hallazgo en las pruebas (por ejemplo, con `depurar-causa-raiz`): agregarlo a la página del tema y, si difiere de la fuente, a [discrepancias](discrepancias.md). Entrada en el log.

### Consultar
1. Leer [index](index.md) y las páginas relevantes. Ir a `referencias/` solo si la wiki no alcanza, buscando la sección citada.
2. Responder citando las páginas de la wiki y las secciones de la fuente.
3. Si la respuesta es un análisis reutilizable, guardarla como página `sintesis` y registrarla en index y log.

### Revisar
Cuando se pida revisar la wiki: buscar contradicciones entre páginas, datos obsoletos, páginas sin enlaces entrantes, temas sin página, enlaces rotos y `⚠️ verificar` que ya se pueden resolver. Corregir e informar; entrada en el log. Los pasos están en la skill `revisar-wiki`.

## Archivos especiales

- [index.md](index.md): catálogo de todas las páginas con una línea cada una. Se lee primero.
- [log.md](log.md): registro cronológico, solo se agrega al final. Encabezado de cada entrada: `## [AAAA-MM-DD] <operación> | <título>` (operaciones: `creación`, `ingesta`, `evidencia`, `consulta`, `síntesis`, `revisión`).
