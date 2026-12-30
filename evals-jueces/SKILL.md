---
name: evals-jueces
description: "Diseñar evaluadores automáticos de aplicaciones con LLM, escribir y calibrar un LLM-as-judge contra etiquetas humanas, medir TPR y TNR, y estimar la tasa de éxito corregida con incertidumbre."
---

# Convertir una falla en un evaluador confiable

Elegí una falla observable por vez. Revisá si hay una regla de producto clara, si los datos necesarios llegan al agente y si existe una referencia humana para validar el control. Si falta la regla, devolvé una propuesta con casos límite antes de poner un puntaje.

## Diseñar el evaluador

1. Escribí el contrato con unidad, población elegible, evidencia disponible, condición de aprobación y salida ante información faltante. Mantené fuera del veredicto binario los errores técnicos y los casos no evaluables. Reportá cuántos hay.
2. Para esquema, tipos, límites, pertenencia, fechas o estado final comprobable, implementá una regla reproducible. Para tono, pertinencia o respaldo semántico, armá un juez de un solo criterio. Podés filtrar primero con código, midiendo también los errores del filtro.
3. Para conjuntos de salidas, elegí la propiedad que necesita el usuario. `Success@k` pregunta si al menos una sirve. Precisión mide cuántas sirven y cobertura requiere conocer el conjunto relevante. Para diversidad, medí similitud promedio entre pares distintos y reportá calidad por separado.
4. Usá la [plantilla de juez y plan de calibración](references/juez.md). Reservá por grupos disjuntos los ejemplos para el prompt, los de desarrollo y los de prueba final. Congelá criterio, modelo, parámetros, plantilla, parser y política de repetición antes de abrir la prueba.

## Distinguir calidad del juez y de la aplicación

Definí **positivo = pasa**. Entre los casos que el experto aprueba, la fracción aprobada por el juez es sensibilidad (TPR). Entre los que rechaza, la fracción rechazada es especificidad (TNR). Una TNR baja deja pasar fallas. Una TPR baja bloquea resultados buenos. Presentá ambos denominadores, aunque la exactitud global parezca excelente.

Para estimar el éxito de la aplicación sobre otro lote, leé el [cálculo de corrección e intervalo](references/correccion.md). Requiere ambas clases humanas, errores del juez trasladables y un lote de destino apropiado. Si falta alguna condición, reportá la fracción que el juez marcó como aprobada con su alcance y qué falta validar.

## Entregar y mantener

Mostrá versión, matriz humana contra juez, desacuerdos por segmento, salidas inválidas, tasa bruta, estimación corregida si corresponde, incertidumbre y decisión que admite. Contrastá el intervalo con el mínimo definido antes de mirar resultados. Si la decisión cambia dentro del rango plausible, explicá qué muestra adicional ayudaría.

Recalibrá ante cambios de modelo, criterio, distribución o procesamiento. Evitá que un juez sin validar decida automáticamente sobre usuarios o despliegues.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 5, «Implementing Automated Evaluators», pp. 91–116 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
