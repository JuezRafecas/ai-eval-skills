---
name: evals-exploracion
description: "Explorar grandes conjuntos de trazas de LLM con distribuciones, segmentos, agrupamiento y búsqueda semántica. Usar para detectar anomalías y contrastar hipótesis antes de atribuir un fallo a un cambio."
---

# Pasar de un patrón a una hipótesis verificable

Empezá por la unidad del registro. Una fila puede ser una sesión, una ejecución, un turno o una llamada. Reconciliá identificadores, duplicados, reintentos, versiones, períodos y faltantes. Si una unión multiplica filas, corregí la granularidad antes de calcular tasas.

## Explorar

1. Prepará una tabla por unidad con tarea, versión, canal, duración, turnos, llamadas, tokens, costo, señal de usuario y etiqueta revisada, según existan. Documentá de dónde sale cada campo. Una valoración ausente queda desconocida.
2. Mirá distribuciones y colas antes del promedio. Si hay dos picos, leé ejemplos de ambos. Para extremos, probá percentiles 1 y 99 o los límites de 1,5 rangos intercuartílicos. Son candidatos para inspección.
3. Cruzá indicadores con versión, idioma, producto, canal, longitud y período. Mostrá tasas junto con tamaños. Revisá cambios de mezcla, estacionalidad y causalidad inversa. Una mala respuesta puede generar llamadas extra.
4. Agrupá sobre la representación que corresponda a la pregunta. El texto de entrada suele agrupar intención. Las secuencias de herramientas muestran rutas. Las notas humanas acercan fallos concretos. Inspeccioná representantes, bordes y ejemplos al azar.

## Confirmar o descartar

- Tomá un caso semilla y buscá por ID, palabras, similitud y atributos específicos. Compará vecinos verdaderos con falsos parecidos. Si un modelo extrae atributos, validá una muestra humana antes de usarlos.
- Leé una tanda del grupo. Escribí un criterio observable y buscá contraejemplos dentro y fuera. El capítulo sugiere mirar unos 20 casos y explorar si el 70–80 % comparte el patrón. Es una guía de cohesión. Para confirmarlo, aplicá la regla a otra tanda y a un grupo comparable.
- Si el patrón se sostiene, registrá una categoría candidata y diseñá una intervención controlada que podría refutar la explicación. Si no, dividí el grupo o descartá la hipótesis. Conservá también una muestra aleatoria.

Entregá hallazgo con denominadores, ejemplos depurados, límites y próximo contraste. Usá [consulta y ejemplo de confusión por mezcla](references/analisis.md) para evitar conclusiones causales espurias. Usá asistentes de código para buscar y calcular sobre datos autorizados, y revisá la evidencia detrás de sus explicaciones.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 11, «Data Analysis for Traces», pp. 198–204 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
