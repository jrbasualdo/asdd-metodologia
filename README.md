# ASDD

Nuestra metodología de desarrollo guiado por especificaciones con agentes de IA, empaquetada como plugin de Claude Code.

**El documento va primero y el código sale de la especificación.** La metodología completa está en [METODOLOGIA.md](METODOLOGIA.md).

## Qué trae el plugin

| Skill | Cuándo se usa |
|---|---|
| `asdd-iniciar` | Aplicar ASDD a un proyecto nuevo o existente: crea `docs/` por fases, las plantillas y la sección ASDD del `CLAUDE.md`, sin pisar nada |
| `escribir-especificacion` | Escribir o cambiar una especificación `ES-NN` con criterios de aceptación verificables, o registrar un ADR |
| `escribir-tarea` | Agregar o desglosar una tarea en `plan.md`: especificación primero, criterio de cierre, prueba en rojo antes del código |
| `revisar-contra-especificacion` | Revisar un cambio en dos etapas: cumplimiento de la especificación (bloquea) y después calidad |
| `verificar-antes-de-cerrar` | Antes de dar algo por terminado o marcar ✅: evidencia ejecutada |
| `depurar-causa-raiz` | Ante un error: evidencia, hipótesis, prueba que falla, arreglo con el documento primero |
| `revisar-wiki` | Revisar y corregir la wiki del dominio (`docs/wiki/`), si el proyecto la tiene |

Claude las usa solo cuando corresponde, o se piden por nombre (`/asdd:escribir-tarea`).

## Instalación

### Desde GitHub

En una terminal:

```powershell
claude plugin marketplace add jrbasualdo/asdd-metodologia
```

```powershell
claude plugin install asdd@asdd
```

### Desde una copia local

Clonar el repositorio y apuntar a su carpeta:

```powershell
claude plugin marketplace add "<carpeta-del-clon>"
```

```powershell
claude plugin install asdd@asdd
```

### Que cada proyecto lo pida solo

En el `.claude/settings.json` del proyecto (que sí va en git), así quien abra el proyecto recibe la propuesta de instalar el plugin:

```json
{
  "extraKnownMarketplaces": {
    "asdd": {
      "source": { "source": "github", "repo": "jrbasualdo/asdd-metodologia" }
    }
  },
  "enabledPlugins": {
    "asdd@asdd": true
  }
}
```

## Uso

**Proyecto nuevo o sin la estructura:** abrir Claude Code en el proyecto y pedir "aplicá la metodología ASDD a este proyecto". La skill `asdd-iniciar` pregunta lo mínimo (objetivo, stack, comandos, restricciones) y crea:

```
CLAUDE.md                      (sección ASDD y reglas que no se negocian)
docs/
  README.md, indice.md
  00-analisis/   objetivos, pendientes, glosario, referencias/
  01-especificaciones/
  02-diseno/     arquitectura, verificacion, decisiones/
  03-tareas/     plan.md
```

**Después:** completar objetivos y pendientes, escribir la primera especificación y seguir el ciclo de [METODOLOGIA.md](METODOLOGIA.md#el-ciclo-de-una-funcionalidad).

**Proyecto con código existente:** no se documenta todo de una vez. Cada funcionalidad que se toque y no tenga especificación se especifica primero.

## Lo que cada proyecto completa

El plugin trae el método; lo propio del proyecto vive en el proyecto:

- `CLAUDE.md` → "Reglas que no se negocian".
- `docs/02-diseno/verificacion.md` → comandos, evidencia por área, lo que nunca se hace para verificar y pistas de depuración.

## Versiones

Ver [CHANGELOG.md](CHANGELOG.md). Al publicar una versión nueva, subir el número en `plugins/asdd/.claude-plugin/plugin.json` y en `.claude-plugin/marketplace.json`.

## Licencia

MIT. Ver [LICENSE](LICENSE).
