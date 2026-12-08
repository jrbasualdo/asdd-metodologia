---
name: revisar-contra-especificacion
description: Usar al terminar de implementar una tarea de docs/03-tareas/plan.md, o cuando se pida revisar un cambio, en un proyecto que sigue ASDD. Revisión en dos etapas, en este orden - primero si el código cumple la especificación (ES-NN) y el diseño, después la calidad del código. Un incumplimiento de la especificación bloquea.
---

# Revisar contra la especificación

En ASDD la pregunta más importante no es "¿el código es bueno?" sino "¿hace lo que dice el documento, y nada más?". Por eso la revisión tiene dos etapas y la primera va antes.

## Preparación

1. Identificar la tarea (T##) y su especificación en `docs/03-tareas/plan.md`.
2. Leer la especificación (`docs/01-especificaciones/ES-NN-*.md`), sus criterios de aceptación y la parte del diseño que corresponda (`docs/02-diseno/`, incluidos los ADR de `docs/02-diseno/decisiones/`).
3. Leer la sección "Reglas que no se negocian" del `CLAUDE.md` o `AGENTS.md` del proyecto y `docs/02-diseno/verificacion.md`.
4. Obtener el cambio: `git diff` (y `git status` para archivos nuevos), o el rango de commits de la tarea.

## Etapa 1: cumplimiento (bloquea)

Armar una tabla con **cada criterio de aceptación** de la especificación:

| Criterio | Dónde se cumple (archivo:línea) | Prueba que lo demuestra | Estado |
|---|---|---|---|

Estado: ✅ cumplido y probado, 🟡 cumplido sin prueba, ❌ no cumplido.

Revisar además:

- **Lo que sobra:** comportamiento que el código agrega y ningún documento pide. En ASDD eso es un hallazgo: o se saca, o primero se documenta.
- **Lo que contradice:** una regla del código distinta de la del documento. Se corrige el que esté mal; si es el documento, se actualiza antes que el código. Si el proyecto tiene `docs/wiki/`, revisar también `discrepancias.md`: si el cambio toca un tema con una diferencia conocida entre la fuente y la práctica, debe seguir lo que vale según la evidencia. La wiki informa, pero no es especificación: manda la ES-NN.
- **Reglas que no se negocian** del `CLAUDE.md` o `AGENTS.md`, y las de la sección "Para revisar un cambio" de `verificacion.md` si existe: cada una se revisa contra el diff. Romper una es un ❌ aunque todos los criterios pasen.

Si hay algún ❌ o una regla rota, se informa y **no se pasa a la etapa 2** hasta resolverlo.

## Etapa 2: calidad

Con la etapa 1 limpia:

- Errores de lógica y casos borde: valores en cero o vacíos, límites de rangos y fechas, textos con caracteres especiales, concurrencia si aplica, y los casos borde propios que liste `verificacion.md`.
- Pruebas: ¿cubren el caso que falla y no solo el feliz? ¿Están aisladas (sin red, sin la base real, sin secretos reales), como pide `verificacion.md`?
- Duplicación con código existente: lógica que ya resuelve otro módulo del proyecto.
- Seguridad básica: entradas del usuario sin validar o sin escapar, secretos en el código o en los registros.
- Nombres y mensajes coherentes con el resto del proyecto.

## Cómo informar

1. La tabla de la etapa 1.
2. Los hallazgos de la etapa 2 ordenados por gravedad, con `archivo:línea` y qué falla en concreto.
3. Una conclusión de una línea: "lista para cerrar", "cerrar después de corregir X" o "no cumple ES-NN, criterio N".

Esta revisión no modifica archivos; los arreglos se hacen después, si el usuario los pide.
