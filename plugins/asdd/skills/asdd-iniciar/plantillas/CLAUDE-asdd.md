## Metodología ASDD

Este proyecto sigue **ASDD** (desarrollo guiado por especificaciones, asistido por agentes), con el plugin `asdd`.

`docs/00-analisis` → `docs/01-especificaciones` → `docs/02-diseno` → `docs/03-tareas` → código y pruebas.

- No se programa nada que no esté en una especificación. Si el código requiere cambiar una regla, primero se actualiza el documento.
- Antes de codificar, revisar [docs/00-analisis/pendientes.md](docs/00-analisis/pendientes.md).
- `docs/00-analisis/referencias/` tiene las fuentes oficiales y es de solo lectura.
- Índice de la documentación: [docs/indice.md](docs/indice.md).
- Cómo se verifica en este proyecto (comandos, evidencia por área, pistas de depuración): [docs/02-diseno/verificacion.md](docs/02-diseno/verificacion.md).
- Commits solo cuando el usuario los pide.

Skills del plugin: `escribir-especificacion`, `escribir-tarea`, `revisar-contra-especificacion`, `verificar-antes-de-cerrar`, `depurar-causa-raiz` y, si hay wiki, `revisar-wiki`.

## Reglas que no se negocian

Restricciones que ningún cambio puede romper. Las revisan `revisar-contra-especificacion` y `verificar-antes-de-cerrar`.

- Las pruebas automáticas nunca llaman a servicios externos reales.
- Secretos (`.env`, certificados, claves) fuera de git; nunca leer ni mostrar su contenido.
- (completar con las reglas propias del proyecto)

## Wiki del dominio (`docs/wiki/`)

Conocimiento del dominio compilado por tema, que Claude mantiene. Antes de responder una duda del dominio o de tocar el código que lo implementa, leer [docs/wiki/index.md](docs/wiki/index.md). Reglas en [docs/wiki/esquema.md](docs/wiki/esquema.md); lo esencial:

- Las referencias son la fuente y no se editan; la wiki es la síntesis. La wiki **no** es especificación: si un hallazgo cambia una regla, primero se actualiza la ES-NN o el ADR.
- Al agregar una fuente a `referencias/`: resumen en `docs/wiki/fuentes/`, actualizar las páginas afectadas, `index.md` y una entrada en `log.md`.
- Tras un resultado real que difiere de la fuente: registrarlo en `discrepancias.md` y en `log.md`.
