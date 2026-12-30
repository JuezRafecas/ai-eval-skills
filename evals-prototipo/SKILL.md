---
name: evals-prototipo
description: "Preparar un prototipo evaluable de una aplicación con LLM. Usar para diseñar el prompt inicial, la captura de trazas, una línea de base o una comparación absoluta, por pares o con referencia."
---

# Construir una primera versión que se pueda evaluar

Partí del camino más simple que resuelva la tarea. Si ya existe un agente, reconstruí su comportamiento actual antes de proponer otra arquitectura.

## Hacer observable el recorrido

1. Inventariá qué decide el código y qué decide el modelo. Identificá la entrada, las salidas intermedias, los cambios de estado y el consumidor final. Si una secuencia siempre es obligatoria, considerá fijarla en el flujo.
2. Armá una plantilla versionada con rol, objetivo, reglas, datos delimitados, salida y ejemplos. Indicá qué hacer ante datos faltantes o incompatibles. Separá las instrucciones de los textos recuperados. Inspeccioná también el mensaje renderizado.
3. Elegí los componentes que realmente se usan. Guardá referencias depuradas y versiones suficientes para reconstruir cada decisión observable.

| Componente | Qué registrar | Qué variar en una prueba |
|---|---|---|
| Llamada única | Modelo, parámetros, plantilla, entrada efectiva, respuesta y resultado del parser | Paráfrasis y repeticiones del mismo caso |
| Conversación | Roles en orden, historia efectivamente enviada, resúmenes y recortes | Corrección de un dato en un turno anterior |
| Búsqueda | Consulta, índice, candidatos ordenados y fragmentos que llegaron al modelo | Identificador exacto frente a sinónimo. Usar búsqueda léxica como base simple |
| Herramientas | Catálogo y esquema disponibles en esa ejecución, argumentos, resultado y error | Llamada innecesaria, dato ausente o herramienta que cambió |
| Bucle o delegación | Paso, actor, estado entregado, costo acumulado, fin o límite alcanzado | Sin progreso, devolución incompleta y salida anticipada |

En pruebas con efectos externos, usá respuestas grabadas o dobles locales. Separá llegar al límite de completar la tarea. Omití credenciales, datos identificatorios y razonamiento privado del modelo.

## Elegir el contraste

- **Referencia única.** Cuando el valor correcto sea inequívoco, compará tras una normalización definida de antemano. Conservá el valor original para diagnosticar.
- **Criterios independientes.** Si hay muchas salidas válidas, evaluá propiedades observables por separado. Una muestra humana puede validar el evaluador aunque no exista una respuesta textual única.
- **Comparación.** Para elegir entre dos versiones, fijá entrada y contexto, ocultá identidad, alterná orden, aceptá empates y registrá si ambas incumplen. Para varias opciones, explicitá quién compara qué y bajo qué criterio.

Entregá un contrato de salida, traza mínima y tabla de pruebas. En [prototipo de referencia](references/prototipo.md) hay una plantilla, un registro y casos listos para adaptar. Diferenciá casos diseñados, ejecutados y verificados. Una preferencia offline no mide el efecto sobre usuarios reales.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 2, «LLMs and Evaluation Basics», pp. 29–50 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
