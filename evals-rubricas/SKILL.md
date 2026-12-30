---
name: evals-rubricas
description: "Alinear revisores humanos de respuestas de IA, escribir rúbricas y medir acuerdo entre anotadores con kappa o alfa. Usar para resolver desacuerdos y producir etiquetas humanas de referencia."
---

# Hacer que la misma regla se pueda aplicar dos veces

Elegí quién tiene autoridad sobre el criterio. Un experto alcanza si conoce el dominio, puede decidir y cubre el volumen. Registrá el alcance y controlá cambios de criterio con casos repetidos. Si hay perspectivas distintas o carga repartida, usá el circuito colaborativo.

## Organizar la calibración humana

1. Definí responsables, quién facilita y quién resuelve excepciones. Escribí una pregunta binaria por falla con evidencia permitida, caso que pasa, caso que falla, frontera y regla ante información insuficiente.
2. Armá un piloto compartido. El capítulo propone 20–50 trazas que mezclen casos representativos y bordes. Todos anotan por separado, sin ver votos, sugerencias de un mismo modelo ni etiquetas de referencia. Conservá las etiquetas originales.
3. Emparejá por ID, versión y criterio. Calculá acuerdo por criterio **antes** de discutir. Reportá matriz, base, distribución por revisor, cobertura y desacuerdos específicos. Evitá un promedio entre criterios que oculte ambigüedades.
4. Agrupá diferencias por regla confusa. Un moderador identifica qué evidencia usó cada persona, dónde admite dos lecturas el texto y qué ejemplo o excepción resolvería ambas. Si la disputa es de política, escalala al responsable. Dejá el caso pendiente hasta resolverlo.
5. Entregá la nueva redacción como propuesta para el equipo. Probala en otra tanda independiente. Conservá versión, fecha, justificación y etiquetas adjudicadas separadas de los votos. Revisitá los casos afectados por cambios de criterio.

## Elegir la medida

| Situación | Medida |
|---|---|
| Dos revisores, mismas unidades, categorías sin orden | Kappa de Cohen más acuerdo bruto |
| Varios revisores y cantidad fija de votos intercambiables por unidad | Kappa de Fleiss |
| Dos revisores, categorías ordenadas con distancias justificadas | Kappa ponderada con pesos documentados |
| Cobertura desigual o faltantes | Alfa de Krippendorff con distancia apropiada y detalle de faltantes |

Leé la [planilla de acuerdo y cálculo](references/acuerdo.md) para un ejemplo numérico. El libro sugiere κ alrededor de 0,6 o mayor como orientación inicial. Considerá prevalencia, costo del error y tamaño de la muestra antes de dar por confiable el criterio. Para evaluar un juez contra etiquetas ya adjudicadas, medí sensibilidad y especificidad.

Entregá rúbrica versionada, base humana de referencia, cambios pendientes e informe de acuerdo. Programá en el plan una relectura ciega de casos ancla para detectar deriva.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 4, «Collaborative Evaluation Practices», pp. 69–89 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
