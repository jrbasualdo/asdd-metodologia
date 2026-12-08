---
name: revisar-wiki
description: Usar cuando se pida revisar, auditar o corregir la base de conocimiento del dominio (docs/wiki/) de un proyecto que sigue ASDD. Busca contradicciones, datos obsoletos, páginas huérfanas, temas sin página, enlaces rotos (también al código), frontmatter inválido y "⚠️ verificar" que ya se pueden resolver; corrige, informa y registra la revisión en el log. Acepta un alcance opcional (una página o un tipo de chequeo).
---

# Revisar la wiki

Operación "Revisar" de `docs/wiki/esquema.md`. Si el proyecto no tiene `docs/wiki/`, decirlo y no crear nada (la wiki se agrega con `asdd-iniciar`).

La wiki es síntesis: las fuentes de `docs/00-analisis/referencias/` son de solo lectura y **no se editan**; tampoco las especificaciones (ES-NN) ni el código desde esta skill.

## Alcance

Si el pedido trae argumentos (una página o un chequeo, como "enlaces"), revisar solo eso. Sin argumentos, toda la wiki.

## Pasos

1. **Leer el contexto.** `docs/wiki/esquema.md`, `index.md` y las últimas entradas de `log.md` (para no repetir una revisión reciente ni deshacer una decisión registrada).
2. **Inventario.** Listar `docs/wiki/**/*.md` y compararlo con `index.md`: toda página tiene su línea en el índice y toda línea del índice apunta a una página que existe.
3. **Frontmatter.** Cada página (salvo `index.md` y `log.md`) tiene YAML válido con `titulo`, `tipo` (`tema | fuente | sintesis | esquema`), `estado` (`verificado | borrador`), `fuentes` y `actualizado` (AAAA-MM-DD). Una página con `⚠️ verificar` no puede estar en `verificado`, y una en `borrador` debe tener al menos un `⚠️ verificar`.
4. **Enlaces.** Resolver cada enlace markdown relativo desde la carpeta de la página:
   - a otra página de la wiki o de `docs/`: el archivo existe y, si lleva `#ancla`, el encabezado existe (anclas al estilo GitHub: minúsculas, espacios a guiones, se conservan tildes);
   - al código o a las pruebas: el archivo existe y el nombre de función o constante citado sigue estando ahí (grep).
5. **Páginas huérfanas y temas sin página.** Una página sin enlaces entrantes (fuera de `index.md`) es huérfana: enlazarla desde las páginas que tratan su tema. Un tema que se menciona en varias páginas sin tener una propia se anota como candidato; no crear la página sin preguntar.
6. **Contradicciones.** Comparar los datos que aparecen en más de una página (códigos, plazos, URLs, versiones, reglas de formato). Si dos páginas difieren, decidir con la fuente citada o la evidencia propia más nueva; si no alcanza, no elegir: dejar `⚠️ verificar` en las dos y anotarlo.
7. **Coherencia con el proyecto.** Lo que dicen las secciones "En el proyecto:" tiene que coincidir con el código actual, el `CLAUDE.md` o `AGENTS.md`, las ES-NN y `pendientes.md`. Si la wiki contradice una especificación, manda la especificación: corregir la wiki. Si la evidencia de la wiki indica que la especificación está mal, **no** tocarla: informarlo para que se actualice primero el documento.
8. **Datos obsoletos.** Afirmaciones que una fuente más nueva, la evidencia propia (ver "Fuentes de evidencia" en `docs/02-diseno/verificacion.md`) o `discrepancias.md` ya dejaron atrás.
9. **`⚠️ verificar` pendientes.** Para cada uno, buscar la respuesta en las fuentes (grep sobre la sección citada, sin leer documentos enteros) o en la evidencia propia. Si se resuelve, quitar la marca y citar la fuente; si la página queda sin marcas, pasarla a `verificado`.
10. **Corregir.** Arreglar lo que tenga respuesta clara: enlaces, índice, frontmatter, `actualizado` de cada página tocada, contradicciones resueltas. Toda diferencia nueva entre la fuente y la práctica va también a `discrepancias.md`. Respetar las reglas que no se negocian del `CLAUDE.md` o `AGENTS.md` (secretos, datos personales, ambientes).
11. **Registrar.** Agregar al final de `log.md` una entrada `## [AAAA-MM-DD] revisión | <título corto>` con lo corregido y lo que quedó abierto.

## Cómo informar

- Una lista corta por categoría: qué se encontró, qué se corrigió y en qué archivo.
- Aparte, lo que **no** se corrigió y por qué: necesita una decisión del usuario, una especificación a actualizar primero, una página nueva a crear, o una fuente que no alcanza.
- Si no se encontró nada en una categoría, decirlo en una línea. No hacer commit sin que se pida.
