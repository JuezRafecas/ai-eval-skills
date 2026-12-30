# Taller de trazas

## 1. Generar entradas cuando todavía no hay tráfico

| Dimensión | Valores iniciales |
|---|---|
| Tarea | Recomendar, sustituir, comparar |
| Perfil | Compra propia, regalo, recompra |
| Dificultad | Sin restricción, tope exacto, corrección, catálogo incompleto |

Elegí combinaciones que obliguen a tomar decisiones diferentes. Dales prioridad a las que parezcan plausibles y tengan una consecuencia clara. Conservá los casos raros de alto impacto en una colección de desafío aparte.

```text
Convertí cada fila en un mensaje natural de cliente. Mantené las restricciones.
Variá registro y longitud sin nombrar la categoría ni sugerir la respuesta.
Si la fila es incoherente, marcala para revisión. Devolvé ID y mensaje.
```

Ejemplo inventado · sustituir × regalo × tope exacto → «Ese se agotó. Es para mi hermano y tengo hasta 40 mil, envío incluido». Anotá antes de probar qué hacer si el costo del envío sigue desconocido. Revisá que el agente pueda consultar el dato en el entorno de prueba.

## 2. Registrar sin imponer categorías

```md
| Consulta | Ejecución | Origen | Versión | Primer paso problemático | Nota literal del experto | Consecuencia | Duda |
|---|---|---|---|---|---|---|---|
```

Dale al revisor también ejemplos buenos. No anticipes el nombre de la falla que esperás encontrar. Si usás IA para ordenar notas, pedile que justifique cada agrupación con IDs, deje sueltas las dudosas y detecte categorías que podrían necesitar correcciones distintas.

## 3. Armar un diccionario a partir de notas

- **P · excede el presupuesto**. Incluí ofertas presentadas como aptas con total conocido superior al tope. Excluí alternativas explícitamente fuera de presupuesto si la política las permite. Un envío desconocido requiere otro criterio.
- **S · afirma stock sin respaldo**. Incluí afirmaciones positivas sin evidencia vigente en el contexto completo. Excluí «voy a consultar». Si el registro está truncado, dejalo sin evaluar.

Un problema de envío desconocido y otro de suma incorrecta pueden producir una oferta cara. Separalos cuando haga falta cambiar componentes distintos.

## 4. Verificar el efecto del reetiquetado

Supongamos cuatro trazas completas y elegibles en una colección dirigida. Se revisaron exhaustivamente P y S.

| Traza | Primera nota | P | S |
|---|---|---:|---:|
| T1 | Supera el tope y luego promete disponibilidad | 1 | 1 |
| T2 | Promete disponibilidad sin consultar | 0 | 1 |
| T3 | Recomienda una opción válida | 0 | 0 |
| T4 | Supera el tope | 1 | 0 |

Si sólo se anotara el primer desvío, S aparecería en 1/4. Al buscarlo en todas las trazas aparece en 2/4. Hay 3/4 trazas con alguna falla y cuatro etiquetas positivas. No sumes prevalencias ni proyectes este lote dirigido al tráfico.

**Pistas de lectura** · pp. 54–59, consultas y trazas. Pp. 60–64, codificación. Pp. 65–68, conteos y revisión.
