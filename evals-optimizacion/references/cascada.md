# Calibrar una cascada sin confundir acuerdo y calidad

Una cascada paga un modelo económico para todos los pedidos. Si la confianza no alcanza, paga además el modelo de referencia. Un enrutador elige de antemano y puede equivocarse sin segunda oportunidad.

## Validación offline

1. Corré las dos alternativas sobre los mismos casos de calibración en un entorno permitido. Para clases discretas definí coincidencia exacta. Para texto abierto definí equivalencia de tarea antes de comparar y validá el criterio.
2. Si están disponibles, usá probabilidades de las etiquetas de una clasificación simple. Comprobá variantes de tokenización y probabilidades ausentes. En generación abierta una puntuación declarada por el modelo sólo sirve como señal candidata. Verificá su relación empírica con aciertos.
3. Ordená por confianza y agrupá empates. Buscá el umbral que cubra más consultas respetando el acuerdo requerido **entre las aceptadas por el modelo económico**. Revisá soporte, incertidumbre y segmentos críticos. Si no hay umbral útil, compará directamente contra el modelo de referencia.
4. Congelá el umbral. En otra muestra medí cobertura, escalamiento, desacuerdos y calidad contra etiquetas humanas. El modelo de referencia también puede fallar. Registrá fallas compartidas y la latencia de las solicitudes que pasan por ambos.

## Ejemplo inventado

```python
def elegir(bandas, meta):
    # Cada tupla contiene confianza, cantidad y coincidencias con la referencia.
    if not 0 <= meta <= 1:
        raise ValueError("Meta fuera de rango")
    grupos = {}
    for confianza, n, iguales in bandas:
        if not 0 <= confianza <= 1 or not 0 <= iguales <= n or n <= 0:
            raise ValueError("Banda inválida")
        prev_n, prev_ok = grupos.get(confianza, (0,0))
        grupos[confianza] = prev_n+n, prev_ok+iguales
    aceptadas = acuerdos = 0
    mejor = None
    for t in sorted(grupos, reverse=True):
        n, ok = grupos[t]
        aceptadas += n
        acuerdos += ok
        if acuerdos/aceptadas >= meta:
            mejor = (t, aceptadas, acuerdos/aceptadas)
    return mejor

bandas = [(0.95,40,40), (0.80,30,28), (0.60,30,22)]
assert elegir(bandas, 0.95) == (0.8,70,68/70)
assert elegir([(0.9,1,1), (0.9,1,0)], 0.95) is None
```

Con meta ilustrativa de 95 %, el modelo económico atiende 70/100 y coincide en 68/70. Se escalan 30. Si el segundo modelo devuelve exactamente la respuesta usada como referencia, el acuerdo global aparente es 98/100. Ese número incluye los 30 casos escalados. La meta sobre los aceptados evita inflar el desempeño del primero.

Si cada llamada económica cuesta 0,002 unidades y cada llamada de referencia 0,020, el costo variable esperado por consulta es 0,002 + 0,30 × 0,020 = 0,008. La reducción teórica es 60 % frente a 0,020. Falta incorporar infraestructura, costo de calibración, diferencias de longitud, reintentos y latencia. Estas cifras son ficticias y el código ilustra la selección puntual, sin garantía estadística.

**Pistas de lectura** · pp. 213–221, confianza, calibración y enrutamiento.
