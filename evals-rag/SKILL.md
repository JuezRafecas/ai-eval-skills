---
name: evals-rag
description: "Evaluar RAG y búsqueda documental. Aislar recuperación, reranking y generación, armar consultas con evidencia, medir Recall@k, MRR y NDCG, comparar fragmentación y verificar respaldo de respuestas."
---

# Separar encontrar evidencia de usarla bien

Congelá la consulta original y la reformulada, versión del corpus, permisos, índice, ranking inicial, ranking final, contexto entregado y respuesta. Reconstruí cada etapa sin asumir que todos los candidatos llegaron al modelo.

## Preparar la referencia

1. Partí de consultas reales autorizadas con hechos verificables y ubicación en el documento. Incluí sinónimos, nombres exactos, consultas que requieren varias fuentes y preguntas sin respuesta en el corpus.
2. Para ampliar cobertura, extraé un hecho autocontenido de un fragmento y redactá una pregunta que se conteste con ese hecho. Agregá un distractor parecido que carezca del dato decisivo. Reescribí en lenguaje de usuario y filtrá ejemplos artificiales o ambiguos.
3. Verificá si hay otras fuentes válidas. Identificá los hechos necesarios, sus pasajes y grados de relevancia antes de juzgar el orden. Conservá las referencias por documento y ubicación para poder cambiar la fragmentación. Separá desarrollo y prueba por familia de documento o pregunta.

## Localizar el primer punto de pérdida

| Pregunta | Medida o contraste | Si falla, inspeccioná |
|---|---|---|
| ¿Existe la evidencia y es accesible? | Inspección de fuente, fecha, permisos y extracción | Corpus, actualización o ingestión |
| ¿Entró en candidatos? | Recall@k por consulta | Reescritura, índice, filtros y método de búsqueda |
| ¿Quedó bien ubicada? | MRR si basta un hecho, NDCG@k con relevancia graduada, precisión para el ruido | Reordenamiento y duplicados |
| ¿Llegó al prompt? | Cobertura de hechos tras selección y recorte | Presupuesto, formato y posición |
| ¿Se usó correctamente? | Respaldo por afirmación y pertinencia respecto del pedido | Omisión, invención, distorsión o respuesta fuera de tema |

Probá reemplazar el contexto por evidencia correcta conocida y luego por evidencia irrelevante en un entorno aislado. Una respuesta idéntica ante ausencia de respaldo merece investigación. Controlá otras fuentes, memoria y caché. Verificá también la abstención apropiada.

Usá [métricas y cálculo](references/metricas.md) al puntuar rankings y el [experimento de recuperación](references/experimento.md) al cambiar fragmentos o contexto. Entregá resultados por etapa y tipo de consulta, casos sin evidencia, calidad final, costo y latencia. Evitá recomendar por una sola métrica.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 7, «Evaluating Retrieval-Augmented Generation», pp. 128–145 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
