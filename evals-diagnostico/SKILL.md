---
name: evals-diagnostico
description: "Diagnosticar por dónde empezar a evaluar una aplicación con LLM. Usar ante objetivos difusos, fallas sin causa localizada o dudas sobre qué medir antes de cambiar el modelo."
---

# Definir qué decisión tiene que sostener la evaluación

Empezá por una acción de producto. ¿Qué cambiaría el equipo mañana si la respuesta fuera mala? Si hay varias decisiones, tratá primero la que expone al usuario al daño más difícil de detectar o revertir.

## Ubicar dónde se pierde la intención

1. Reconstruí una tarea concreta. Registrá quién la pide, qué sabe al empezar, qué delega, qué resultado puede verificar y qué daño podría pasar inadvertido. Delimitá el agente dentro de la aplicación, incluyendo pasos posteriores que puedan alterar la respuesta.
2. Compará una ejecución aceptable y una fallida de la misma tarea. Buscá el primer punto de diferencia observable entre pedido, información disponible, instrucciones, acción y resultado. Si faltan trazas, especificá qué capturar y qué hipótesis queda abierta.
3. Probá las tres explicaciones en orden. Pueden coexistir. Dejá evidencia a favor, un dato que la refutaría y la prueba más barata que las distinga.

| Brecha | Señal observable | Prueba que cambia el diagnóstico |
|---|---|---|
| Comprensión | La entrada real o el uso del resultado sorprenden al equipo | Leer casos normales y extremos con quien usa el producto. Buscar el mismo patrón en éxitos |
| Especificación | Dos personas razonables harían cosas distintas siguiendo la instrucción vigente | Escribir una regla para el caso límite y contrastarla con el texto y las herramientas que recibió el agente |
| Generalización | La regla es clara, los datos llegaron y aun así se incumple | Repetir en un entorno aislado con paráfrasis, casos inéditos y versiones fijas. Contar también los aciertos |

Si el dato se perdió al serializar, registrá ese defecto de integración. Atribuirlo al modelo desviaría la corrección.

## Elegir el próximo ciclo

- **Analizar.** Nombrá el comportamiento que perjudica al usuario y la evidencia necesaria para reconocerlo. Cuando sea ambiguo, explicitá qué decisión le corresponde al responsable de producto.
- **Medir.** Definí unidad, casos elegibles, evento de fallo, excepciones, período y línea de base. Sumá una métrica que proteja contra la solución trivial, como responder siempre «no sé».
- **Mejorar.** Proponé un cambio acotado, cómo aislarlo y qué resultado lo descartaría. Volvé a leer casos nuevos después de cada cambio.

Separá cuatro usos del control. Un diagnóstico guía cambios, una regresión compara versiones, una alerta detecta degradación y un control en línea puede frenar una respuesta. Para este último explicitá costo de bloquear por error, latencia y salida segura.

Entregá una ficha por decisión con prioridades y pendientes. Usá la [ficha y los ejemplos](references/decision.md) si hay que definir la primera evaluación desde cero. Un resultado de un benchmark del modelo por sí solo no establece la calidad de la aplicación.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 1, «Introduction», pp. 16–28 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
