# ASDD

Nuestra metodología de desarrollo guiado por especificaciones con agentes de IA, empaquetada como plugin de Claude Code, y como configurar para VSC + GitHub Copilot

**El documento va primero y el código sale de la especificación.** La metodología completa está en [METODOLOGIA.md](METODOLOGIA.md).

## Con Claude Code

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

## Con GitHub Copilot

ASDD no depende de Claude Code: las skills usan el formato `SKILL.md`, que Copilot también lee.

### En VS Code (con la extensión GitHub Copilot)

1. **Copiar las skills** de `plugins/asdd/skills/` a `.github/skills/` del proyecto, una carpeta por skill (`.github/skills/escribir-tarea/SKILL.md`). No renombrar las carpetas: el `name` del `SKILL.md` debe coincidir con la carpeta o VS Code no la carga.
2. **Verificar el ajuste** `chat.useAgentSkills` (activado por defecto desde VS Code 1.109).
3. **Crear la estructura:** en el chat, en modo agente, escribir `/asdd-iniciar` o pedir "aplicá la metodología ASDD a este proyecto" y responder que se usa GitHub Copilot. La skill crea `docs/` y la sección ASDD en `AGENTS.md`, que es el archivo de instrucciones que lee el harness Copilot de VS Code (no lee `CLAUDE.md`).
4. **Usarlas:** escribir `/` en el chat para ver las skills (`/escribir-tarea`, `/verificar-antes-de-cerrar`…), o dejar que el agente las cargue cuando corresponde.

### En otras superficies de Copilot

- **GitHub.com (agente en la nube, revisión de código) y Copilot CLI:** leen `.github/skills/` y también `CLAUDE.md`.
- **JetBrains:** soporte parcial de skills. **Eclipse y Xcode:** sin soporte.
- **Instalar como plugin** (`copilot plugin install`) no está probado; se recomienda la copia manual.

### Si el proyecto usa Claude Code y Copilot a la vez

`asdd-iniciar` deja la sección ASDD en `CLAUDE.md` y en `AGENTS.md`, y las skills en `.github/skills/` (Claude Code las toma del plugin). Son copias: un cambio en una se copia a la otra.

## Licencia

MIT. Ver [LICENSE](LICENSE).
