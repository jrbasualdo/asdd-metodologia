# Verificación

Cómo se demuestra que algo funciona en este proyecto. Lo usan las skills `verificar-antes-de-cerrar`, `revisar-contra-especificacion`, `escribir-tarea` y `depurar-causa-raiz`. Las skills no repiten estos datos: los leen de aquí.

## Comandos

| Qué | Comando |
|---|---|
| Tipos o compilación | (completar) |
| Pruebas completas | (completar) |
| Un archivo de pruebas | (completar) |
| Arrancar la aplicación | (completar) |

## Evidencia mínima por área

| Se tocó | Evidencia mínima |
|---|---|
| (ejemplo) Pantallas | Probar en el navegador con datos de prueba, consola sin errores, captura. |
| (ejemplo) Esquema de base de datos | Migración nueva al final; ninguna migración ya aplicada cambió. |
| (ejemplo) Integración externa | Pruebas con un transporte falso; nunca una llamada real para verificar. |

## Para revisar un cambio

Reglas propias que `revisar-contra-especificacion` controla en la etapa 1, además de las "Reglas que no se negocian" del `CLAUDE.md` o `AGENTS.md` (por ejemplo, cómo se toman los números de una secuencia o dónde se permite usar una librería), y casos borde propios para la etapa 2.

- (completar)

## Lo que nunca se hace para verificar

- Llamar a servicios externos reales.
- Usar la base de datos real (se usa una temporal o en memoria).
- Leer o mostrar secretos.

## Fuentes de evidencia

Dónde quedan los registros, respuestas y archivos generados que sirven para depurar (y cómo leerlos en solo lectura).

| Qué | Dónde |
|---|---|

## Pistas de depuración

Síntomas ya vistos y por dónde empezar. Se agrega una fila cada vez que `depurar-causa-raiz` encuentra una causa que puede repetirse.

| Síntoma | Mirar primero |
|---|---|
