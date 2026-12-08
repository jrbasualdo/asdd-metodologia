# Cambios

## 0.2.0 (2026-12-08)

Lo aprendido al aplicar la metodología en un proyecto real después de la 0.1.0.

- **Wiki del dominio, opcional:** sección en `METODOLOGIA.md`, skill nueva `revisar-wiki` y plantillas (`esquema`, `index`, `log`, `discrepancias`). `asdd-iniciar` pregunta si crearla.
- `escribir-tarea`, `revisar-contra-especificacion`, `verificar-antes-de-cerrar` y `depurar-causa-raiz` usan la wiki si existe (discrepancias antes de una tarea; actualizarla al cerrar o al depurar).
- `verificacion.md`: sección "Para revisar un cambio" (reglas y casos borde propios), que `revisar-contra-especificacion` controla.
- `.gitattributes` con `* text=auto eol=lf`, en el repositorio y como plantilla de `asdd-iniciar`.

## 0.1.0 (2026-11-28)

Primera versión, generalizada desde un proyecto real.

- Skills: `asdd-iniciar`, `escribir-especificacion`, `escribir-tarea`, `revisar-contra-especificacion`, `verificar-antes-de-cerrar`, `depurar-causa-raiz`.
- Plantillas de `docs/` por fases, `verificacion.md` y sección ASDD del `CLAUDE.md`.
- Lo propio de cada proyecto (reglas que no se negocian, comandos y evidencia por área) pasa del plugin al `CLAUDE.md` y a `docs/02-diseno/verificacion.md` del proyecto.
