---
name: escribir-tarea
description: Usar cuando haya que agregar una tarea nueva a docs/03-tareas/plan.md o desglosar una tarea antes de programarla, en un proyecto que sigue ASDD. Verifica que exista la especificación, define el criterio de cierre y arma los pasos con prueba primero (rojo-verde).
---

# Escribir una tarea

En ASDD no se programa nada que no esté en una especificación. Una tarea es el puente entre el documento y el código: dice qué especificación cubre, qué archivos toca y cuándo está terminada.

## 1. Antes de escribirla

1. Revisar `docs/00-analisis/pendientes.md`: si la tarea depende de una decisión abierta, se cierra primero (con el usuario).
2. Ubicar la especificación (`ES-NN`) y los criterios de aceptación que la tarea cubre. **Si no existen, la tarea no se escribe**: primero se agrega o se ajusta la especificación (skill `escribir-especificacion`) y el diseño si corresponde, y se le muestra al usuario.
3. Si la tarea depende de una fuente oficial o externa: si el proyecto tiene una base de conocimiento (`docs/wiki/`), ubicar ahí el tema y revisar `docs/wiki/discrepancias.md`; si no alcanza, ubicar la sección en `docs/00-analisis/referencias/` con grep.
4. Leer `docs/02-diseno/verificacion.md`: dice cómo se prueba cada área del proyecto y qué no se hace nunca para verificar.

## 2. La fila en plan.md

Agregar la fila en la etapa que corresponda de `docs/03-tareas/plan.md`, con el número siguiente (T01, T02…), en el mismo formato que las demás:

| # | Tarea | Especificación | Terminada cuando |
|---|---|---|---|
| T## | Qué se hace, en pocas palabras | ES-NN (y ADR si aplica) | Criterio verificable: qué prueba pasa, qué se ve en pantalla o qué responde el sistema |

El "Terminada cuando" tiene que poder comprobarse con la skill `verificar-antes-de-cerrar`. "Funciona bien" no sirve; "criterios 1 a 3 de ES-04 con pruebas y probado en el navegador con datos de prueba" sí.

Al cerrarla se cambia por ✅ (o 🟡 si falta algo), con la fecha, los archivos y lo que se probó.

## 3. Desglose para programarla

Si la tarea es más que un cambio chico, desglosarla en pasos cortos antes de escribir código y mostrárselos al usuario. Cada paso lleva:

- **Archivos:** rutas exactas de código y de pruebas.
- **Prueba primero:** qué prueba se escribe y con qué datos. Se corre y tiene que **fallar** por la razón esperada (rojo).
- **Implementación mínima** para que pase (verde). Después, si hace falta, ordenar el código sin cambiar el comportamiento.
- **Comando de verificación:** el de `verificacion.md` para un archivo de pruebas, y después la batería completa.

Ejemplo de paso:

> **Paso 2: rechazar un número inicial que no supera el último usado**
> Archivos: `src/db/secuencias.ts`, `tests/inicio.test.ts`.
> Prueba: con último usado 1005, `fijarNumeroInicial(db, 1003)` devuelve un error que menciona el 1005 y no cambia el parámetro. Correrla: falla porque todavía acepta el valor.
> Implementación: comparar contra el último usado dentro de la transacción.
> Verificación: `npx vitest run tests/inicio.test.ts`, después `npm test`.

## 4. Lo que una tarea nunca incluye

- Un paso automático que llame a un servicio externo real, envíe datos o cobre algo. Si hace falta, es un paso **manual**, marcado como tal, que requiere confirmación del usuario.
- Leer o mostrar secretos (`.env`, certificados, claves).
- Commits automáticos: se hace commit solo cuando el usuario lo pide.
- Lo que la sección "Reglas que no se negocian" del `CLAUDE.md` o `AGENTS.md` del proyecto prohíbe.
