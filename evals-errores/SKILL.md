---
name: evals-errores
description: "Hacer análisis de errores de aplicaciones con LLM a partir de trazas, preparar casos sintéticos cuando faltan y convertir notas humanas en una taxonomía de fallas medible. Usar antes de elegir métricas o automatizar etiquetas."
---

# Descubrir fallas que se puedan corregir

Diferenciá consulta (entrada), traza (una ejecución completa) y paso (una acción). Una consulta repetida produce varias trazas. Conservá el vínculo para medir variabilidad sin inflar la cantidad de casos independientes.

## Armar el lote

- Con registros disponibles, combiná una muestra que refleje el uso con una búsqueda dirigida de casos difíciles, reformulaciones, quejas y abandonos. Identificá cada origen, versión y período. Mantené separados sus denominadores.
- Sin registros, diseñá combinaciones de tarea, perfil y dificultad. Convertí cada combinación en un pedido realista, eliminá duplicados e imposibles y anticipá el resultado antes de correrlo. Una consulta escrita se convierte en traza recién al ejecutar el sistema. Usá un entorno aislado autorizado.
- Como orientación del capítulo, alrededor de 100 trazas puede servir para empezar. En tareas estrechas, arrancá con menos y enriquecé por tandas. Buscá saturación, registrando cuántos tipos nuevos aparecen por tanda.

## Pasar de observaciones a categorías

1. **Lectura abierta.** Mostrá al experto el pedido y la secuencia completa. Pedile que describa en lenguaje cotidiano el primer desvío observable, su ubicación y por qué importa. Guardá aciertos. Si faltan anotaciones humanas, prepará la hoja y separá tus observaciones preliminares de lo confirmado.
2. **Agrupación axial.** Agrupá las notas por comportamiento. Separá fallas parecidas si requieren correcciones distintas. Para cada grupo escribí definición, inclusiones, exclusiones, caso típico, contraejemplo y traza de origen. La IA puede proponer agrupaciones a partir de notas existentes.
3. **Reetiquetado.** Volvé al lote original con la nueva definición. Permití varias categorías por traza. Distinguí presente, ausente verificado, sin revisar y fuera de alcance. Si interesa una falla posterior, buscala expresamente en todas las trazas elegibles.
4. **Cuantificación.** Informá casos afectados sobre casos revisados y elegibles por categoría, cobertura y desconocidos. Priorizá según daño, frecuencia y posibilidad de intervención. Separá hechos observados de hipótesis causales.
5. **Iteración.** Revisá bordes y categorías residuales. La sugerencia de unas 20 trazas problemáticas más ausencia de modos nuevos es una señal para agrupar, no garantía de cobertura. Versioná cambios y volvé con datos frescos.

Devolvé las notas, el diccionario de fallas y la matriz de conteos. Usá el [taller de trazas](references/taller.md) para generar pedidos, orientar la revisión y evitar el sesgo del primer error.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 3, «Error Analysis», pp. 52–68 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
