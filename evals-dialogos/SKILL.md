---
name: evals-dialogos
description: "Evaluar conversaciones de varios turnos, memoria entre sesiones y pérdida de contexto en asistentes. Usar para aislar un turno fallido, medir éxito de sesión y probar correcciones, ambigüedad y cambios de objetivo."
---

# Encontrar cuándo se desvió una conversación

## Empezar por el resultado

Para cada sesión registrá objetivo inicial, cambios explícitos, restricciones vigentes al cierre y evidencia de resolución. Definí qué significa un turno y cómo termina la sesión. Si la regla depende de un evento posterior, mantené el caso pendiente hasta completar la ventana. Un silencio por sí solo deja el resultado incierto.

Revisá sesiones que pasan y que fallan. Evaluá primero el objetivo final y por separado cualquier acción irreversible o infracción que una buena respuesta posterior no pueda deshacer. Usá el detalle por turno para localizar la primera desviación o un riesgo bien definido.

## Aislar la causa

1. En la primera respuesta problemática reconstruí lo que el agente realmente veía en ese momento. Separá historial visible al usuario, contexto enviado y memoria recuperada. Evitá dar al evaluador información futura al juzgar el turno.
2. Condensá el pedido y la evidencia vigente en una entrada única. Conservá modelo, herramientas simuladas y estado inicial comparables. Repetí el contraste si hay variabilidad.
3. Si falla también en un turno, investigá el dato, la búsqueda o la instrucción local. Si falla sólo con historia, diferenciá hipótesis con el registro.

| Evidencia | Hipótesis | Prueba focalizada |
|---|---|---|
| La corrección llegó pero persiste el valor anterior | Anclaje | Retirar el valor sustituido y mantener la última indicación |
| La restricción desapareció del mensaje efectivo | Recorte o resumen defectuoso | Reponer sólo esa restricción y revisar la política de contexto |
| La instrucción sigue visible y pierde efecto al avanzar | Deriva de instrucciones | Variar longitud y posición de la misma regla manteniendo la tarea |

## Medir robustez

Probá cambios mínimos en sesiones buenas. Definí con anticipación qué debe mantenerse y qué debe cambiar. Para memoria persistente, separá escritura, lectura pertinente, actualización y vencimiento. Usá identidades ficticias aisladas.

Informá éxito por sesión, recuperación tras un error, casos pendientes y tasas por longitud y origen. Un simulador permite variar perfiles y metas, pero suele producir usuarios más cooperativos que los reales. Usá la [batería de conversación y memoria](references/sesiones.md) para diseñar las variantes y el informe de fragilidad.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 6, «Evaluating Multi-Turn Conversations», pp. 117–127 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
