---
name: evals
description: "Elegir y combinar skills de evaluación de aplicaciones con IA a partir de Evals for AI Engineers. Usar para recorrer el libro por capítulos, empezar un plan integral de evals o practicar con un caso completo."
---

# Evals para aplicaciones con IA

Si ya tenés trazas, empezá por [analizar errores](../evals-errores/SKILL.md). Si todavía estás definiendo qué tiene que resolver el agente, empezá por [diagnóstico](../evals-diagnostico/SKILL.md). Si querés probar el método ahora, usá el [taller de ocho trazas ficticias](references/taller.md).

Para un pedido concreto, elegí la guía que responde la pregunta y abrí sólo sus referencias necesarias. Ejecutá el trabajo que el usuario pidió. Para un recorrido del libro, seguí el orden de las cuatro partes. Cada capítulo funciona por separado y contiene instrucciones, un ejemplo y un recurso para reutilizar.

## I · Fundamentos

| Capítulo y páginas | Cuándo usar la skill | Qué obtenés |
|---|---|---|
| 1 · 16–28 | [`$evals-diagnostico`](../evals-diagnostico/SKILL.md) · ¿Qué está fallando y qué decisión quiero tomar? | Hipótesis, evidencia que las separa y primera medición |
| 2 · 29–50 | [`$evals-prototipo`](../evals-prototipo/SKILL.md) · ¿Cómo hago evaluable la primera versión? | Contrato, traza y pruebas con referencia, por criterio o por pares |

## II · Análisis

| Capítulo y páginas | Cuándo usar la skill | Qué obtenés |
|---|---|---|
| 3 · 52–68 | [`$evals-errores`](../evals-errores/SKILL.md) · Tengo trazas y quiero saber qué corregir | Notas, categorías propias del producto y conteos |
| 4 · 69–89 | [`$evals-rubricas`](../evals-rubricas/SKILL.md) · Los revisores no coinciden | Regla de decisión, medición de acuerdo y casos para alinear |

## III · Medición

| Capítulo y páginas | Cuándo usar la skill | Qué obtenés |
|---|---|---|
| 5 · 91–116 | [`$evals-jueces`](../evals-jueces/SKILL.md) · ¿Qué puedo automatizar y cuánto confiar en el juez? | Control, prompt, matriz de errores, tasa corregida e intervalo |
| 6 · 117–127 | [`$evals-dialogos`](../evals-dialogos/SKILL.md) · El asistente olvida correcciones o falla en conversaciones largas | Pruebas de sesión, turno, memoria y fragilidad |
| 7 · 128–145 | [`$evals-rag`](../evals-rag/SKILL.md) · ¿Falló la búsqueda o la respuesta? | Medición de recuperación, ranking, fragmentación y respaldo |
| 8 · 146–162 | [`$evals-agentes`](../evals-agentes/SKILL.md) · Algo salió mal entre llamadas a herramientas | Primer desvío, matriz de transiciones y pruebas de límites |

## IV · Producción y mejora

| Capítulo y páginas | Cuándo usar la skill | Qué obtenés |
|---|---|---|
| 9 · 164–177 | [`$evals-regresiones`](../evals-regresiones/SKILL.md) · ¿Qué puede romper esta versión y cómo lo detecto? | Casos de referencia, monitoreo y respuesta ante incidentes |
| 10 · 178–197 | [`$evals-revision`](../evals-revision/SKILL.md) · El equipo tarda demasiado en revisar | Cola de trabajo, ficha y prueba de uso |
| 11 · 198–204 | [`$evals-exploracion`](../evals-exploracion/SKILL.md) · Hay miles de registros y una caída difícil de explicar | Segmentación, consulta SQL y contraste de hipótesis |
| 12 · 205–223 | [`$evals-optimizacion`](../evals-optimizacion/SKILL.md) · Quiero mejorar precisión o bajar costo y latencia | Comparación controlada, umbral de cascada y costo por resolución |

## Pedidos para copiar

```text
$evals-errores Leé el JSONL adjunto. Separá consultas, ejecuciones y pasos.
Prepará una hoja para revisar el primer desvío de cada traza. Si encontrás
notas humanas, agrupá las fallas con ejemplos y contraejemplos.
```

```text
$evals-rag En estos casos tengo candidatos, contexto final y respuesta.
Mostrame en qué etapa se perdió cada hecho y qué experimento lo confirmaría.
```

```text
$evals-optimizacion Compará estas dos versiones sobre los mismos pedidos.
Incluí reintentos, costo por tarea resuelta, p95 y regresiones por segmento.
```

## Combinar las guías sin perder evidencia

- **De cero a una medición**. Recorré 1 → 2 → 3 → 4 → 5. Si todavía no hay etiquetas humanas, prepará la revisión y entregá candidatos. La confianza en un juez se mide después.
- **Investigar un incidente**. Buscá casos comparables con 11, revisá el primer fallo con 3 y elegí 6, 7 u 8 según el recorrido. Usá 9 para conservarlo como prueba.
- **Cambiar de modelo**. Fijá una base con 9, contrastá calidad y costo con 12, revisá ejemplos nuevos con 10 y recalibrá el juez con 5 si corresponde.

Para pasar de una guía a otra conservá ID del caso, origen, período, versión, unidad de evaluación, evidencia, criterio y estado de revisión. Separá ejemplos sintéticos, casos dirigidos y muestra representativa. Trabajá con datos depurados y respetá el alcance autorizado. Si la evidencia sólo alcanza para diseñar una prueba, dejá explícito qué falta para medir.

## Lectura y práctica

El [taller](references/taller.md) se puede resolver sin servicios externos. Usá la [solución razonada](references/solucion.md) al terminar o cuando el usuario pida el ejemplo resuelto. Los capítulos 4, 5, 7, 11 y 12 incluyen cálculos o consultas ejecutables dentro del Markdown.

Fuente de las cuatro partes · Shreya Shankar y Hamel Husain, *Evals for AI Engineers. Systematically Measuring and Improving AI Applications*, O’Reilly, primera edición indicada en el PDF, octubre de 2026. Paginación del archivo de 247 páginas. Las guías sintetizan los métodos en español. Ejemplos, código, plantillas y precauciones operativas son adaptaciones propias. Los tamaños de muestra orientativos del libro no reemplazan los requisitos de cada producto.
