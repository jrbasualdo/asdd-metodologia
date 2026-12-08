# ASDD: la metodología

ASDD es nuestra forma de desarrollar software con agentes de IA (Claude Code): **el documento va primero y el código sale de la especificación**. Nació en un proyecto real y se generalizó para cualquier proyecto.

## Principios

1. **Nada sin especificación.** No se programa nada que no esté en una especificación aprobada. Si el código necesita cambiar una regla, primero se actualiza el documento.
2. **Las fuentes mandan.** Las reglas salen de fuentes oficiales (manuales, normas, esquemas) o de decisiones del usuario. Lo que no tiene fuente se anota como pendiente y se pregunta; no se inventa.
3. **Fases en orden.** Análisis → especificación → diseño → tareas → código. No se pasa a la fase siguiente con pendientes abiertos que la bloqueen.
4. **Criterios verificables.** Cada especificación termina en criterios de aceptación que se comprueban con un sí o un no, y cada tarea dice cuándo está terminada.
5. **Prueba primero.** Cada paso de una tarea empieza con una prueba que falla (rojo) y sigue con el código mínimo que la hace pasar (verde).
6. **Revisión contra la especificación.** Primero se revisa si el cambio cumple el documento, y nada más; después, la calidad del código. Un incumplimiento bloquea.
7. **Evidencia, no suposiciones.** Nada se da por terminado sin haber ejecutado la verificación en el momento: tipos, pruebas, navegador, archivos generados.
8. **Causa raíz antes del arreglo.** Ante un error, primero se explica y se reproduce con una prueba; después se arregla.
9. **El humano decide.** Las decisiones de diseño (ADR) las aprueba el usuario. Las operaciones reales hacia afuera (envíos, pagos, publicaciones) y los commits se hacen solo cuando el usuario lo confirma.

## Fases y carpetas

| Carpeta | Fase | Qué produce | Se cierra cuando |
|---|---|---|---|
| `docs/00-analisis/` | Análisis | Objetivos, alcance, proceso, glosario, pendientes; fuentes oficiales en `referencias/` (solo lectura) | Los pendientes que bloquean la especificación están resueltos |
| `docs/01-especificaciones/` | Especificación | `ES-NN-tema.md`: datos, reglas, operaciones, fuera de alcance, criterios de aceptación | El usuario aprueba la especificación |
| `docs/02-diseno/` | Diseño | Arquitectura, `verificacion.md` y ADR en `decisiones/` | Los ADR que la tarea necesita están aprobados |
| `docs/03-tareas/` | Planificación | `plan.md`: tareas T## con especificación y criterio de cierre | — |
| código y pruebas | Implementación | Código y pruebas de cada tarea | La tarea pasa `verificar-antes-de-cerrar` y queda ✅ |

`docs/indice.md` lista todas las páginas con una línea cada una.

## El ciclo de una funcionalidad

```
pendientes resueltos
   → escribir-especificacion  (ES-NN aprobada; ADR si hay que elegir)
   → escribir-tarea            (fila T## en plan.md y pasos con prueba primero)
   → implementar               (rojo → verde → ordenar, paso por paso)
   → revisar-contra-especificacion  (cumplimiento, después calidad)
   → verificar-antes-de-cerrar      (evidencia ejecutada; T## ✅ o 🟡)
   → commit, si el usuario lo pide
```

Ante un error en cualquier punto: `depurar-causa-raiz`.

## Wiki del dominio (opcional)

Cuando el proyecto depende de fuentes oficiales extensas (una norma, un manual técnico de cientos de páginas, una API externa) conviene una **base de conocimiento** en `docs/wiki/`: el agente compila las fuentes una vez en páginas por tema y les agrega lo que el proyecto comprobó en la práctica, en lugar de releer las fuentes en cada consulta.

- **Capas:** fuentes (solo lectura) → evidencia propia (resultados reales, pruebas) → wiki (síntesis que escribe el agente) → esquema (reglas de la wiki, de común acuerdo).
- **No es especificación.** Informa a las ES-NN pero no las reemplaza: si un hallazgo cambia una regla, primero se actualiza la especificación.
- **Discrepancias.** Lo que la fuente dice distinto de la práctica va a `discrepancias.md`, con la evidencia. Es lo más valioso de la wiki.
- **Operaciones:** ingerir una fuente, registrar evidencia, consultar, revisar (skill `revisar-wiki`). Cada una deja una entrada en `log.md`.

Las skills `escribir-tarea`, `revisar-contra-especificacion`, `verificar-antes-de-cerrar` y `depurar-causa-raiz` usan la wiki solo si existe. `asdd-iniciar` pregunta si crearla. Nació en un proyecto cuya documentación oficial tiene casi 10.000 líneas y donde la práctica difiere en varios puntos.

## Qué es propio de cada proyecto

El método es el mismo en todos los proyectos; lo que cambia vive en el proyecto, no en el plugin:

| Archivo del proyecto | Qué tiene |
|---|---|
| `CLAUDE.md` / `AGENTS.md`, sección "Metodología ASDD" | Las fases y reglas generales (la agrega `asdd-iniciar`) |
| `CLAUDE.md` / `AGENTS.md`, sección "Reglas que no se negocian" | Restricciones propias que ningún cambio puede romper |
| `docs/02-diseno/verificacion.md` | Comandos, evidencia mínima por área, reglas y casos borde para revisar, lo que nunca se hace para verificar, fuentes de evidencia y pistas de depuración |
| `docs/wiki/` (opcional) | Conocimiento del dominio: temas, fuentes, discrepancias y log |

Ejemplo de reglas que no se negocian, de un proyecto que se integra con un servicio externo: solo el ambiente de homologación (el cliente aborta si el host es otro), nunca reenviar un mismo documento sin respuesta definitiva, las pruebas automáticas nunca llaman al servicio real.

Ejemplo de evidencia por área, del mismo proyecto:

| Se tocó | Evidencia mínima |
|---|---|
| Generación de XML, firma, QR | Prueba que valida contra el XSD oficial y verifica la firma; datos de verificación conocidos siguen pasando |
| Pantallas | Navegador con una base temporal, consola sin errores, captura |
| PDF | Generarlo a una carpeta temporal y leerlo |
| Envío al servicio externo | Pruebas con transporte falso; el envío real es manual y con confirmación |

## Origen

Las skills de revisión en dos etapas, verificación con evidencia, prueba primero y depuración por causa raíz toman ideas del proyecto [obra/superpowers](https://github.com/obra/superpowers) (licencia MIT), adaptadas a este flujo por fases. No se copió código ni se instala ese plugin: superpowers impone su propio flujo y sus propias carpetas, que no coinciden con ASDD.

El desarrollo guiado por especificaciones (SDD) tiene otras herramientas conocidas, como GitHub Spec Kit, OpenSpec, BMAD-METHOD y Kiro. ASDD se parece más a Spec Kit (especificación por funcionalidad → diseño → tareas) y le agrega una fase de análisis con fuentes oficiales, el registro de decisiones y la verificación por área propia de cada proyecto.
