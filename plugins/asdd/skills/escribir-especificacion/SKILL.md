---
name: escribir-especificacion
description: Usar cuando haya que escribir o cambiar una especificación funcional (docs/01-especificaciones/ES-NN-*.md) o registrar una decisión de diseño (ADR), en un proyecto que sigue ASDD. También antes de programar algo que ninguna especificación cubre. Define datos, reglas y criterios de aceptación verificables.
---

# Escribir una especificación

La especificación es la fuente de verdad: el código la cumple, las pruebas la demuestran y la revisión la usa como vara. Una por funcionalidad.

## 1. Antes de escribirla

1. Leer `docs/00-analisis/objetivos.md` y `pendientes.md`. Si la funcionalidad está fuera del alcance o depende de un pendiente abierto, se resuelve con el usuario primero.
2. Buscar en `docs/00-analisis/referencias/` las fuentes oficiales que aplican y citarlas por sección. **No inventar reglas**: lo que no está en una fuente ni lo decidió el usuario se anota como pendiente en `pendientes.md` y se pregunta.
3. Ver las especificaciones existentes para no duplicar ni contradecir.

## 2. El archivo

Nombre: `docs/01-especificaciones/ES-NN-tema.md`, con el número siguiente. Estructura:

```markdown
# ES-NN Título

Una o dos frases: qué es y para qué sirve. Fuente principal (documento y sección).

## Datos

| Campo | Obligatorio | Origen / destino | Regla |
|---|---|---|---|

## Reglas

Reglas de negocio numeradas o en viñetas, cada una con su fuente si viene de una norma.

## Operaciones

Qué puede hacer el usuario o el sistema (alta, consulta, envío…).

## Fuera de alcance

Lo que explícitamente no se hace en esta especificación.

## Criterios de aceptación

1. Afirmación verificable con una prueba o una observación concreta.
2. …
```

Un buen criterio se puede comprobar con un sí o un no: "No se puede guardar un artículo gravado sin tasa 5 o 10" sirve; "la carga de artículos es cómoda" no.

## 3. Decisiones de diseño (ADR)

Si escribir la especificación obliga a elegir entre alternativas con consecuencias (tecnología, librería, forma de integrar), se registra un ADR en `docs/02-diseno/decisiones/ADR-NNN-tema.md`: Estado, Contexto, Opciones (tabla con a favor y en contra), Propuesta, Consecuencias. El ADR queda **propuesto** hasta que el usuario lo aprueba; se anota la fecha.

## 4. Al terminar

1. Agregar la página a `docs/indice.md`.
2. Si cierra un pendiente, anotar la decisión y la fecha en `pendientes.md`.
3. Mostrarle la especificación al usuario. Las tareas (`escribir-tarea`) se escriben después de que la apruebe.

Si se cambia una especificación existente por un pedido o por un hallazgo en el código, se actualiza primero el documento y se revisan las tareas y pruebas que dependen de los criterios cambiados.
