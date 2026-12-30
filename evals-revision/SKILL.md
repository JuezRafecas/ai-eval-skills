---
name: evals-revision
description: "Diseñar o mejorar el flujo y la interfaz de revisión humana de trazas de IA. Usar para distribuir el tiempo de expertos, elegir qué ejemplos revisar y convertir las anotaciones en pruebas y mejoras."
---

# Hacer que cada minuto de revisión produzca evidencia

Definí quién revisa, qué decisión toma, qué necesita ver al mismo tiempo y adónde irá su veredicto. Observá una tanda con la herramienta existente. Registrá tiempo buscando contexto, cambios de pantalla, errores de etiquetado y decisiones imposibles. Justificá cualquier interfaz nueva por una dificultad observada.

## Diseñar la cola

1. Reservá una muestra aleatoria para descubrir puntos ciegos, otra de posibles fallas y otra de incertidumbre o desacuerdo entre evaluadores. Registrá motivo de selección, período, universo y solapamientos. Si el revisor debe juzgar a ciegas, ocultá la señal que eligió el caso.
2. Ajustá la mezcla según capacidad y propósito. Para investigar incidentes priorizá gravedad. Para medir calidad usá una muestra con probabilidades conocidas. Separá la cola dirigida del cálculo poblacional.
3. Permití navegar del grupo al caso conservando filtros y posición. Mostrá agrupaciones por tarea, versión, criterio, segmento y costo. Incluí búsqueda por ID, texto y casos parecidos.

## Diseñar la decisión individual

- Mostrá pedido, restricciones y respuesta en lenguaje del dominio. Dejá visibles los datos que permiten decidir. Permití desplegar eventos, argumentos y resultados completos depurados. En agentes, agregá secuencia, llamadas, latencia y costo.
- Ofrecé nota libre para explorar, etiquetas definidas para clasificar y selección del turno o fragmento exacto como evidencia. Diferenciá falla, falta de datos, no aplica y posponer.
- Soportá atajos, anterior, siguiente, deshacer, progreso, estado de guardado y recuperación de errores. Habilitá revisar decisiones anteriores cuando evoluciona la rúbrica. Conservá historial.
- En lote, mostrá el alcance antes de aplicar una etiqueta. Separá adjudicación humana y sugerencia automática. Evitá revelar el voto de otro revisor durante una ronda independiente.

Entregá la cola propuesta, una ficha de pantalla, esquema de anotación y prueba de uso. En [sesión de revisión](references/flujo.md) hay un presupuesto de ejemplo y criterios de aceptación. Cada hallazgo debe tener un destino verificable, como un caso de regresión propuesto, una regla a aclarar o un desacuerdo del juez para recalibrar.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 10, «Interfaces for Human Review», pp. 178–197 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
