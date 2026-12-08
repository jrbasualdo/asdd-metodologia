---
name: asdd-iniciar
description: Usar cuando el usuario pida aplicar, iniciar o adoptar la metodología ASDD en un proyecto (nuevo o con código existente) que todavía no tiene la estructura docs/00-analisis, 01-especificaciones, 02-diseno y 03-tareas. Crea carpetas, plantillas y la sección ASDD del CLAUDE.md (o del AGENTS.md, con GitHub Copilot) sin pisar nada existente.
---

# Iniciar ASDD en un proyecto

Deja el proyecto listo para trabajar con la metodología: la estructura de `docs/`, las plantillas y las reglas en el archivo de instrucciones del agente (`CLAUDE.md`, `AGENTS.md` o los dos). No escribe especificaciones ni código.

Las plantillas están en la carpeta `plantillas/`, junto a este archivo.

## 1. Mirar antes de crear

1. Revisar la raíz del proyecto: `CLAUDE.md`, `AGENTS.md`, `.claude/skills/`, `.github/skills/`, `docs/`, código, `git status`.
2. Si ya existe un `docs/` con otra organización, **no mover ni renombrar nada**: proponerle al usuario cómo encaja con las fases de ASDD y esperar su respuesta.
3. Si hay cambios sin commit, avisar antes de crear archivos.

## 2. Preguntar lo mínimo

En un solo mensaje, preguntar lo que no se pueda deducir del proyecto:

- Nombre del proyecto y objetivo en una o dos frases.
- Stack, si ya está decidido.
- Comandos de compilación o tipos y de pruebas, si existen.
- Restricciones que ningún cambio puede romper (ambientes, datos sensibles, servicios externos).
- Qué agente se usa: **Claude Code**, **GitHub Copilot** (VS Code u otra superficie) o los dos. Si ya existe `CLAUDE.md` o `AGENTS.md`, deducirlo de ahí y confirmarlo.
- Si el proyecto trabaja sobre un dominio con fuentes oficiales extensas (una norma, un manual técnico, una API externa), si quiere una **wiki de conocimiento del dominio** (`docs/wiki/`). Es opcional; se recomienda cuando las fuentes son grandes o la práctica difiere de lo escrito.

Lo que el usuario no sepa todavía no se inventa: queda como pendiente en `pendientes.md`.

## 3. Crear los archivos

Copiar cada plantilla a su destino, reemplazando `{{PROYECTO}}`, `{{FECHA}}` (hoy, AAAA-MM-DD), `{{OBJETIVO}}` y, si hay wiki, `{{DOMINIO}}`. Lo que no se sepa queda como `(completar)`.

| Plantilla | Destino |
|---|---|
| `docs-README.md` | `docs/README.md` |
| `indice.md` | `docs/indice.md` |
| `objetivos.md` | `docs/00-analisis/objetivos.md` |
| `pendientes.md` | `docs/00-analisis/pendientes.md` |
| `glosario.md` | `docs/00-analisis/glosario.md` |
| `referencias-README.md` | `docs/00-analisis/referencias/README.md` |
| `especificaciones-README.md` | `docs/01-especificaciones/README.md` |
| `arquitectura.md` | `docs/02-diseno/arquitectura.md` |
| `verificacion.md` | `docs/02-diseno/verificacion.md` |
| `decisiones-README.md` | `docs/02-diseno/decisiones/README.md` |
| `plan.md` | `docs/03-tareas/plan.md` |
| `gitattributes` | `.gitattributes` (fines de línea LF; evita archivos marcados como modificados sin cambios en Windows) |

Si el usuario quiere wiki, además:

| Plantilla | Destino |
|---|---|
| `wiki-esquema.md` | `docs/wiki/esquema.md` |
| `wiki-index.md` | `docs/wiki/index.md` |
| `wiki-log.md` | `docs/wiki/log.md` |
| `wiki-discrepancias.md` | `docs/wiki/discrepancias.md` |

Y se agrega `docs/wiki/index.md` a `docs/indice.md`.

**Nunca sobrescribir:** si el destino ya existe, se saltea y se informa.

Completar `verificacion.md` con los comandos que dio el usuario o que se ven en el proyecto (`package.json`, `Makefile`, `pyproject.toml`…), y solo con esos.

## 4. Instrucciones del agente

El archivo depende del agente: `CLAUDE.md` para Claude Code, `AGENTS.md` para GitHub Copilot (el harness Copilot de VS Code no lee `CLAUDE.md`). Con los dos agentes, ambos archivos llevan la misma sección ASDD. Lo que sigue vale para cada uno; en `AGENTS.md` el título es `# AGENTS.md`.


- Si no existe: crearlo con su título (`# CLAUDE.md` o `# AGENTS.md`), una línea que describa el proyecto y el contenido de `CLAUDE-asdd.md`.
- Si existe: agregar el contenido de `CLAUDE-asdd.md` después del primer título, sin borrar ni reescribir nada. Si ya tiene una sección de metodología o de reglas, mostrarle la diferencia al usuario y preguntar cómo combinarlas.
- Cargar en "Reglas que no se negocian" las restricciones que dio el usuario.
- Si hay wiki, agregar la sección "Wiki del dominio" que está al final de `CLAUDE-asdd.md`; si no, omitirla.

## 5. Skills para GitHub Copilot

Si se usa GitHub Copilot, copiar las skills de este plugin (las carpetas hermanas de esta, incluida `asdd-iniciar`) a `.github/skills/` del proyecto, una carpeta por skill, sin renombrarlas: VS Code no carga una skill cuyo `name` no coincide con su carpeta. Si una carpeta ya existe, se saltea y se informa. Con Claude Code no hace falta: las skills vienen del plugin.

## 6. Proyecto con código existente

No escribir especificaciones retroactivas de todo el sistema de una vez. Agregar en `pendientes.md` el pendiente "Documentar lo existente" y, desde ahí, cada vez que se toque una funcionalidad sin especificación, se escribe primero su especificación con lo que el código hace hoy (y lo que debería hacer) usando `escribir-especificacion`.

## 7. Informar

- Lista de archivos creados y de los salteados porque ya existían.
- Si hay dos copias (`CLAUDE.md` y `AGENTS.md`, o skills en dos lugares): avisar que un cambio en una se copia a la otra.
- Lo que quedó como `(completar)`.
- Si hay wiki: el próximo paso es ingerir las fuentes de `referencias/` (operación "Ingerir" de `docs/wiki/esquema.md`).
- Próximos pasos: completar objetivos y pendientes, después la primera especificación.
- No hacer commit: se hace solo si el usuario lo pide.
