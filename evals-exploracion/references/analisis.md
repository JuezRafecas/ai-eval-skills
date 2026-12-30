# Investigar una aparente regresión

## Datos ficticios a nivel de sesión

| Versión | Tarea | Fallas | Sesiones | Tasa |
|---|---|---:|---:|---:|
| A | Consulta simple | 9 | 900 | 1 % |
| A | Cambio con varias condiciones | 10 | 100 | 10 % |
| B | Consulta simple | 1 | 100 | 1 % |
| B | Cambio con varias condiciones | 90 | 900 | 10 % |

A tiene 19/1.000 fallas y B tiene 91/1.000. Si se mantiene la mezcla de A, B también tiene 1,9 %. La distribución de tareas explica la diferencia agregada en este ejemplo. Eso no prueba equivalencia ni descarta diferencias dentro de segmentos más finos.

## Consulta local de ejemplo

Ejecutable en SQLite sobre un extracto autorizado con una fila por sesión, columnas `id_sesion`, `version`, `tarea` y `veredicto`. Comprobá primero que la primera consulta no devuelva filas. Si las hay, revisá duplicados, claves y granularidad.

```sql
SELECT id_sesion, COUNT(*) AS filas
FROM sesiones
GROUP BY id_sesion
HAVING id_sesion IS NULL OR COUNT(*) <> 1;

WITH resumen AS (
  SELECT version, tarea, COUNT(*) AS n,
         SUM(CASE WHEN veredicto IN ('pasa','falla') THEN 1 ELSE 0 END) AS evaluadas,
         SUM(CASE WHEN veredicto = 'falla' THEN 1 ELSE 0 END) AS fallas
  FROM sesiones
  GROUP BY version, tarea
)
SELECT version, tarea, n, evaluadas, n - evaluadas AS sin_veredicto,
       fallas, 1.0 * fallas / NULLIF(evaluadas, 0) AS tasa
FROM resumen ORDER BY version, tarea;
```

Para ajustar por composición, fijá pesos comunes y sumá `peso de tarea × tasa por tarea`. Informá qué tareas faltan en alguna versión. Si no hay observaciones de una tarea, no le asignes tasa cero.

## Buscar un mecanismo específico

Hipótesis · «El bot descarta la sucursal al reformular una consulta». Buscá una traza confirmada y vecinos semánticos. Extraé tres atributos verificables, presencia de sucursal en pedido, en consulta y en respuesta. Leé ejemplos de cada combinación. Agregá controles del mismo tipo de tienda, versión y longitud donde sí la preservó.

Un texto parecido sobre horarios puede quedar muy cerca y no mostrar la falla. Un mensaje breve como «¿y ahí?» podría mostrarla sólo al leer la conversación anterior. Si la búsqueda temática falla, filtrá por cambio de estado o por argumento ausente.

```md
| Hipótesis | Datos y corte | Criterio falsable | Grupo observado | Comparación | Contraejemplo | Confusores | Próxima prueba |
|---|---|---|---|---|---|---|---|
```

**Pistas de lectura** · pp. 198–200, exploración y confirmación. Pp. 201–204, búsqueda, asistentes y límites.
