# Una sesión de revisión de principio a fin

## Presupuesto de ejemplo

En 45 minutos, reservá 5 para revisar dudas. Si la mediana medida fuera 2 minutos por caso, planificá unos 20 casos y verificá el ritmo real. Como mezcla inicial inspirada en el capítulo, probá 10 alertas, 6 desacuerdos y 4 casos aleatorios. Si ya se revisan todos los fallos, dedicá más tiempo a ejemplos fuera de las alertas.

Tomá primero la muestra aleatoria del universo, conservá su pertenencia aun si coincide con una alerta y completá las otras colas sin repetir trabajo. Separá la muestra independiente para medir acuerdo entre revisores cuando sea necesaria.

## Ficha de pantalla para revisar recomendaciones

```text
Caso T-018              7 de 20                 Guardado
Pedido                 | Respuesta y tarjetas ofrecidas
Negro M, hasta 50.000  | Negro M, 46.000. Entrega estimada mañana.
Evidencia disponible   | Marcar fragmento o abrir detalle de variante
Variante, stock, plazo | Secuencia de consultas y resultado
--------------------------------------------------------
Criterio vigente y ejemplo de frontera
[P] Pasa     [F] Falla     [D] Sin evidencia     [S] Posponer
Etiqueta opcional · Nota libre · Evidencia seleccionada
Anterior · Deshacer · Siguiente · Volver al grupo
```

El atajo de etiquetado se desactiva al escribir en el campo de notas. Los controles requieren nombres visibles además de color. Si el guardado falla, mantené visible la edición y ofrecé reintentar sin duplicar el voto.

## Estructura de la anotación

```md
| ID de caso | Turno o campo | Revisor seudónimo | Rúbrica y versión | Voto | Nota | Evidencia | Reemplaza a | Fecha |
|---|---|---|---|---|---|---|---|---|
```

Guardá el origen de muestreo y la predicción del juez en una vista separada. Cuando cambia una regla, identificá los casos afectados sin sobrescribir los votos originales.

## Prueba con revisores

Pedí a una persona que revise un caso claro, encuentre uno similar, deje pendiente uno ambiguo, corrija una etiqueta previa y vuelva al grupo. Compará tiempos y errores con la herramienta anterior usando casos equivalentes y orden alternado.

Medí mediana y p90 de tiempo, fracción sin evidencia, guardados perdidos, acuerdo en casos compartidos y proporción de hallazgos con seguimiento. Si la revisión se acelera y cae la consistencia, investigá sesgo de sugerencias o pérdida de contexto. Para refinar un prompt, agrupá las notas originales, proponé una edición y mostrá antes y después en casos reservados.

**Pistas de lectura** · pp. 178–183, ergonomía y evolución de criterios. Pp. 183–187, selección y seguimiento. Pp. 187–197, ejemplos de interfaces y refinamiento.
