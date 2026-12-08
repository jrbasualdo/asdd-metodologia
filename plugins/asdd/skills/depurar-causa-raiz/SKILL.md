---
name: depurar-causa-raiz
description: Usar ante un error, una prueba que falla, un rechazo de un servicio externo o un comportamiento inesperado, en un proyecto que sigue ASDD. Busca y demuestra la causa raíz con evidencia y una prueba que falla antes de tocar código; el arreglo respeta el orden documento primero.
---

# Depurar buscando la causa raíz

Regla: **primero la causa, después el arreglo.** No se cambia código hasta poder explicar por qué pasó lo que pasó.

## Fase 1: reunir la evidencia (sin cambiar nada)

1. **El error exacto:** mensaje, código, salida completa de la prueba o respuesta del servicio, tal como aparecieron. No resumirlos de memoria.
2. **Lo que realmente se procesó:** la entrada o el archivo que se envió o generó, desde el registro donde quedó guardado. Las fuentes de evidencia del proyecto están en `docs/02-diseno/verificacion.md` ("Fuentes de evidencia"). Las bases y registros reales se leen en **solo lectura**.
3. **Lo que no se lee nunca:** secretos (`.env`, certificados, claves).

## Fase 2: ubicar la causa

1. Revisar la tabla "Pistas de depuración" de `verificacion.md`, si el síntoma ya es conocido.
2. Si el error trae un código o una regla de una fuente oficial, buscarlo primero en la base de conocimiento (`docs/wiki/`, si existe, incluida `discrepancias.md`) y después en `docs/00-analisis/referencias/` con grep, sin leer documentos enteros.
3. Comparar con lo que funciona: un caso aprobado de referencia, datos de verificación conocidos o una versión anterior (`git log`, `git diff`).
4. Formular **una** hipótesis concreta ("falla porque X"), no varias a la vez.

## Fase 3: reproducir sin efectos externos

1. Escribir una prueba que reproduzca la condición con los mismos datos. Tiene que **fallar** antes del arreglo, por la razón de la hipótesis.
2. Si no falla, la hipótesis era incorrecta: volver a la fase 2. No arreglar "por las dudas".
3. Nunca reproducir llamando a un servicio externo real ni usando la base real.

## Fase 4: arreglar

1. Si el arreglo cambia una regla, **actualizar primero la especificación o el diseño** y después el código.
2. Hacer el arreglo mínimo que hace pasar la prueba de la fase 3; correr la batería completa.
3. Si el síntoma puede repetirse, agregarlo a "Pistas de depuración" de `verificacion.md`. Si la fuente oficial dice otra cosa que la práctica y el proyecto tiene `docs/wiki/`, registrarlo en `discrepancias.md` con una entrada en `log.md`.
4. Si hace falta repetir una operación real (un envío, un pago, una publicación), se hace solo después de que el usuario lo confirme, y respetando las reglas del `CLAUDE.md` o `AGENTS.md` sobre reintentos.

## Qué no hacer

- Probar cambios "a ver si pasa" contra el servicio real.
- Encadenar varios arreglos sin saber cuál resolvió el problema.
- Saltear un control propio (validaciones, guardas, verificaciones) para que el error desaparezca.
- Después de tres arreglos fallidos seguidos, intentar un cuarto: parar, contarle al usuario lo que se sabe y revisar si el problema está en el diseño.
