# Separar percepción, extracción y uso del dato

Cuando el agente recibe un archivo, conservá una referencia al original autorizado, la representación efectivamente entregada y la salida. Para cada dato importante vinculá página, región, fila o elemento con el campo producido. No hace falta duplicar el archivo.

## PDF

Elegí páginas de texto nativo, escaneadas, con columnas y con tablas según existan. Compará la vista renderizada con el texto extraído. En una tabla, verificá que importe, unidad y fila sigan asociados. Un texto con todas las palabras y columnas cruzadas ya es una extracción fallida.

Repetí sobre una transcripción corregida manualmente y el mismo pedido. Si el agente acierta sólo al corregir el texto, aislaste una contribución de la extracción. Si falla con ambas entradas, revisá también el procesamiento posterior. Si no tenés el original, declaralo.

## Documento extenso

- **Salida de tamaño fijo**. Para encontrar una cláusula, mové la evidencia al inicio, medio y final de documentos de varias longitudes con distractores parecidos. Medí acierto y ubicación de la fuente.
- **Salida que crece con el documento**. Para extraer todos los productos medí cobertura, duplicados y campos correctos por fila. Probá fragmentos cada vez más largos, luego verificá por separado la fusión y el tratamiento de filas partidas. Controlá el límite de salida además del de entrada.

## Imagen

Para tareas de lectura de imagen, distinguí presencia de objetos, conteo, relaciones espaciales y lectura de rótulos. Contrastá con anotaciones humanas sobre el original y con el recorte o resolución efectivamente recibidos. Un texto descriptivo fluido puede omitir justamente el dato solicitado.

```md
| Caso | Página o región | Valor verificado | Extracción | Salida con original | Salida con entrada corregida | Primer defecto | Evidencia faltante |
|---|---|---|---|---|---|---|---|
```

**Pistas de lectura** · pp. 157–160, imágenes, documentos largos y PDF.
