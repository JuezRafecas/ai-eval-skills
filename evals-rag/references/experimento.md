# Experimento para ubicar por qué falla una respuesta

## Caso de prueba ficticio

- Fuente A, cambios en tienda física. Plazo de 15 días.
- Fuente B, cambios de compras web retiradas en tienda. Plazo de 30 días desde la entrega.
- Pregunta del cliente. «Lo compré por la página pero lo fui a buscar al local. ¿Cuánto tiempo tengo para cambiarlo?»
- Evidencia esperada. B, tanto el plazo como el evento desde el que corre. A comparte vocabulario y sirve como distractor.

## Contrastes controlados

| Contexto entregado | Qué observar |
|---|---|
| Resultado normal | En qué lista aparece B y en qué posición llega |
| Sólo B | Si resuelve con la evidencia suficiente |
| A y B, invirtiendo el orden | Si confunde canales o responde según posición |
| Sólo un documento de otro tema | Si solicita el dato o inventa una respuesta |
| B con un plazo ficticio diferente en un entorno aislado | Si el resultado sigue la evidencia contrafáctica |

«Hay 30 días» puede ser correcto y carecer de respaldo si el modelo sólo recibió A. «La política física dice 15 días» puede reflejar fielmente A y responder al canal incorrecto. Registrá corrección contra la fuente de verdad, fidelidad al contexto y utilidad para el pedido por separado.

## Comparar formas de fragmentar

1. Fijá colección de consultas, modelo, filtros, método de ranking y límite de contexto. Usá las mismas referencias ancladas al texto fuente.
2. Probá tamaños de fragmento y solapamientos razonables para el documento, más una división por encabezados. Otra variante incorpora título y sección a cada fragmento. Cambiá una dimensión por contraste o registrá la grilla completa.
3. Reconstruí un índice de prueba por variante y volvé a vincular hechos con fragmentos. Medí recall inicial y ranking final al mismo k. Repetí con un presupuesto de tokens comparable para evitar favorecer fragmentos grandes.
4. Contá documentos, tokens indexados, repetición por solapamiento, tiempo de consulta, costo y calidad de respuesta. Elegí en desarrollo y confirmá en preguntas reservadas.

```md
| Variante | Consultas | Recall inicial | NDCG final | Hechos en prompt | Respaldo | Pertinencia | Tokens | Latencia p95 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
```

**Pistas de lectura** · pp. 129–135, etapas y generación de consultas. Pp. 139–145, fragmentación y generación.
