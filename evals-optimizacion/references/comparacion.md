# Planilla de experimento

## Decisión y límites

```md
- Tarea, segmento y error observado
- Cambio aislado y mecanismo esperado
- Versión base, candidata, lotes de desarrollo y confirmación
- Criterios críticos y margen admisible por criterio
- Ventana, repeticiones, unidad, moneda y fuente de precios
- Responsable, señales de freno y versión recuperable
```

| Resultado | Base | Candidata | Diferencia | Evidencia y límites |
|---|---:|---:|---:|---|
| Tareas elegibles y resueltas | | | | |
| Regresiones críticas por segmento | | | | |
| Costo total por tarea iniciada | | | | |
| Costo total por tarea resuelta | | | | |
| Latencia p50 y p95 de punta a punta | | | | |
| Consultas escaladas o reintentadas | | | | |
| Revisión humana y mantenimiento | | | | |

Sumá todos los intentos al costo. Dividí por tareas únicas resueltas para costo por resolución. Si ninguna se resolvió, informá el costo y dejá el cociente indefinido. Medí los percentiles sobre tiempos completos por solicitud, sin sumar percentiles de componentes.

## Comprobar las palancas

- **Tokens**. Separá entrada sin caché, entrada leída desde caché, escritura cuando corresponda y salida. Usá unidades y tarifas vigentes del contrato disponible. Evitá contar dos veces tokens ya incluidos en otro rubro.
- **Caché**. Probá mover encabezados estables antes de fechas, IDs y ejemplos variables. Medí porcentaje de tokens realmente reutilizados en frío y en caliente. Asegurá separación entre usuarios y tiendas. Reutilizar el prefijo de cómputo no autoriza reutilizar una respuesta con stock viejo.
- **Lotes**. Medí tiempo total hasta disponer de resultados, errores parciales, costo de reprocesar y cumplimiento de la ventana.
- **Ajuste o destilación**. Incluí generación y validación de ejemplos, entrenamiento, servicio ocioso, mantenimiento y recambio de modelos. Separá datos de entrenamiento de la prueba de aceptación.

## Comparación trabajada

Por cada 1.000 consultas ficticias, A cuesta 20 unidades y resuelve 900. B cuesta 18 y resuelve 720. El costo por resolución pasa de 0,0222 a 0,025. Aunque la llamada promedio se abarata, el costo por tarea resuelta sube 12,5 % y la resolución cae 18 puntos porcentuales. Rechazá B si había que conservar la resolución.

Con calidad comparable, calculá el punto de equilibrio como costo fijo incremental del período dividido por ahorro variable por tarea. Si el ahorro unitario es cero o negativo, esa vía no recupera un costo fijo positivo. Informá sensibilidad al volumen y distinguí transición de operación estable.

**Pistas de lectura** · pp. 205–210, cambios de precisión. Pp. 210–213, costos y caché. Pp. 221–223, decisión y seguimiento.
