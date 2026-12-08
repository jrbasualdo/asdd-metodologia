---
name: verificar-antes-de-cerrar
description: Usar antes de decir que una tarea, un arreglo o un cambio está terminado, antes de marcar una tarea con ✅ en docs/03-tareas/plan.md y antes de proponer un commit, en un proyecto que sigue ASDD. Exige evidencia ejecutada (tipos, pruebas, navegador, archivos generados), no suposiciones.
---

# Verificar antes de cerrar

Nada se da por terminado sin evidencia que se haya ejecutado en este turno. "Debería andar" no es evidencia.

## Cuándo aplica

- Antes de escribir "listo", "terminado", "arreglado" o equivalentes.
- Antes de marcar una tarea con ✅ (o 🟡) en `docs/03-tareas/plan.md`.
- Antes de ofrecer un commit.

Para una pregunta o una lectura sin cambios no aplica.

## De dónde salen los comandos

De `docs/02-diseno/verificacion.md` del proyecto: comandos de tipos y pruebas, evidencia mínima por área y lo que nunca se hace para verificar. Si ese archivo no existe o está incompleto, usar los comandos del `CLAUDE.md` o del gestor de paquetes, **decir que falta** y proponer completarlo; no inventar comandos.

## Pasos

1. **Releer el criterio de cierre.** Buscar en `plan.md` la columna "Terminada cuando" de la tarea y los criterios de aceptación de la especificación que cubre (ES-NN). Lo que se verifica es eso, no otra cosa.
2. **Tipos o compilación:** el comando de `verificacion.md`. Tiene que terminar sin errores.
3. **Pruebas:** la batería completa, no solo el archivo tocado. Anotar cuántas pasaron y si alguna se saltó.
4. **Evidencia según lo que se tocó:** la tabla "Evidencia mínima por área" de `verificacion.md`. Por ejemplo, una pantalla se prueba en el navegador con datos de prueba y una captura; un archivo generado (PDF, XML) se genera a una carpeta temporal y se lee.
5. **Reglas que no se negocian:** confirmar con `git diff` que el cambio no rompe ninguna de las del `CLAUDE.md` o `AGENTS.md`.
6. **Documentación al día:** si el código cambió una regla, la especificación o el diseño tienen que decir lo mismo (el documento va primero). Si el proyecto tiene `docs/wiki/` y cambió lo que se sabe del dominio (un código nuevo, un comportamiento distinto de la fuente), actualizar la página que corresponda, `discrepancias.md` si aplica, y agregar una entrada en `docs/wiki/log.md`. Actualizar la fila de la tarea en `plan.md` con fecha, archivos y lo que se probó.

## Cómo informar

- Decir qué se ejecutó y su resultado concreto ("`npm test`: 212 pasaron, 0 fallaron").
- Si algo no se pudo verificar (falta un servicio externo, un certificado o datos reales), decirlo explícitamente y dejar la tarea en 🟡, no en ✅.
- Si una prueba falla, mostrar la salida y no presentar el trabajo como terminado.
