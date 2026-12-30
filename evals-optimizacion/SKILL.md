---
name: evals-optimizacion
description: "Optimizar calidad, costo o latencia de un agente con LLM usando evaluaciones. Elegir entre cambios de prompt, arquitectura o modelo, medir caché y lotes, calibrar cascadas y comparar con enrutamiento."
---

# Elegir qué cambiar y demostrar si conviene

Fijá primero la tarea, el problema medido y las condiciones de aceptación. Identificá una versión base, entradas comparables, criterios críticos por segmento y presupuesto de tiempo y costo. Si falta una medición, entregá una hipótesis cuantificada con supuestos visibles y la prueba que falta.

## Elegir la intervención según el primer error

| Señal | Primer experimento | Qué vigilar |
|---|---|---|
| La obligación nunca se explicó | Aclarar la instrucción y sumar un ejemplo de frontera | Sobreajuste o contradicciones con otras reglas |
| Faltan hechos o se usa mal una herramienta | Ajustar búsqueda, descripción, esquema o validación determinista | Pérdidas en otras rutas y nuevos errores de ejecución |
| Una única llamada mezcla subtareas | Separar en pasos con contratos intermedios comprobables | Errores acumulados, latencia y costo total |
| Hay variabilidad con una regla precisa | Probar varias muestras, verificación adicional o revisión humana focalizada | Errores correlacionados, costo y calidad del verificador |
| Persiste un patrón estable y hay ejemplos confiables | Comparar optimización de prompt, modelo alternativo o ajuste fino con prueba independiente | Mantenimiento, servicio del modelo y deriva |

Revisá primero casos fallidos y el prompt que se envió. Si usás ejemplos seleccionados dinámicamente, excluí familias reservadas. Antes de entrenar, comprobá si el error desaparece al suministrar el dato correcto. Considerá ajuste supervisado para pares de entrada y salida, preferencias para comparaciones y destilación para transferir una conducta ya medida a un modelo menor.

## Reducir costo sin perder lo que importa

1. Descomponé costo por paso, tokens de entrada y salida, lecturas y escrituras de caché, repeticiones, herramientas y revisión. Medí por tarea resuelta además de por llamada.
2. Probá recortar contexto redundante y salida innecesaria. Dejá el prefijo común estable y datos dinámicos después. Verificá aciertos de caché facturados. Para trabajo diferible, compará procesamiento por lotes y plazos de entrega.
3. Probá modelos más chicos por tarea. Si decidís antes de generar, evaluá errores del enrutador. Si decidís después de una primera respuesta, medí el costo acumulado de la cascada. Consultá el [ejercicio de calibración](references/cascada.md).
4. Elegí en desarrollo y confirmá una vez en casos reservados. Revisá tareas críticas, calidad humana, tasa de resolución, costo y latencia p50/p95. Volvé a leer trazas frescas porque puede haber cambiado la distribución de fallas.

Entregá una comparación con la [planilla de valor y costo](references/comparacion.md). Separá ahorro medido en una prueba, proyección y resultado efectivamente observado en operación. Recomendá avanzar, rechazar o medir más. Indicá criterio de reversión.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 12, «Improving LLM Agents», pp. 205–223 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
