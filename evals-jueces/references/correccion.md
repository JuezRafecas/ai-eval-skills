# Estimar el éxito cuando el juez se equivoca

Necesitás pares de etiquetas humanas y del juez sobre una prueba reservada, más predicciones del mismo juez en un lote nuevo. Usá la misma definición de «pasa» y una sola unidad de análisis. Confirmá que los errores condicionales sean comparables por versión, idioma, dificultad y canal. Una diferencia marcada exige recalibrar o analizar por estrato.

## Ejemplo inventado

| Humano / juez | Pasa | Falla |
|---|---:|---:|
| Pasa | 90 | 10 |
| Falla | 20 | 80 |

- TPR = 90/100 = 0,90. TNR = 80/100 = 0,80.
- En otro lote el juez aprueba 760/1000 = 0,76. La fracción esperada es `TPR × éxito + (1 − TNR) × (1 − éxito)`.
- Al despejar, `éxito = (observada + TNR − 1) / (TPR + TNR − 1)`. Da 0,80. Es una estimación de proporción, no una corrección de cada etiqueta.

## Cálculo local reproducible

Este ejemplo en Python estándar implementa la corrección de Rogan–Gladen y un intervalo percentil condicional al lote observado. Mantiene fija la proporción del lote nuevo, como en el capítulo. Remuestrea las parejas humanas y automáticas juntas. Usá este diseño para pares independientes. Con varias observaciones por usuario o sesión, remuestreá grupos completos. Si el diseño fijó cupos por clase, respetalos en cada réplica.

```python
from random import Random
from statistics import quantiles

def corregir(pp, pf, fp, ff, aprobadas, total, replicas=5000, semilla=17):
    # Primera letra humana, segunda del juez. P = pasa, F = falla.
    if any(type(x) is not int or x < 0 for x in (pp,pf,fp,ff,aprobadas,total,replicas)):
        raise ValueError("Conteos inválidos")
    if not total or aprobadas > total or replicas < 100:
        raise ValueError("Revisar el lote o la cantidad de réplicas")
    observada = aprobadas / total
    def estimar(a, b, c, d):
        if a+b == 0 or c+d == 0:
            return None
        tpr, tnr = a/(a+b), d/(c+d)
        margen = tpr + tnr - 1
        if margen < 0.05:
            return None
        return (observada + tnr - 1) / margen
    def acotar(x):
        return max(0.0, min(1.0, x))
    punto = estimar(pp,pf,fp,ff)
    if punto is None:
        raise ValueError("Falta una clase o el juez no discrimina lo suficiente")
    rng = Random(semilla)
    pesos = (pp,pf,fp,ff)
    muestras = []
    for _ in range(replicas):
        votos = rng.choices(range(4), weights=pesos, k=sum(pesos))
        tasa = estimar(*(votos.count(i) for i in range(4)))
        if tasa is not None:
            muestras.append(acotar(tasa))
    if len(muestras) < 2:
        raise ValueError("Remuestreo insuficiente")
    q = quantiles(muestras, n=1000, method="inclusive")
    return dict(bruta=observada, sin_recorte=punto, corregida=acotar(punto),
                intervalo95=(q[24],q[974]), descartadas=replicas-len(muestras))

resultado = corregir(90, 10, 20, 80, 760, 1000)
assert abs(resultado["corregida"] - 0.8) < 1e-9
print(resultado)
```

El corte de 0,05 evita una división muy inestable. Superarlo no garantiza un juez útil. Conservá la estimación previa al recorte a [0, 1]. Si queda afuera, si faltan clases o se descartan muchas réplicas, revisá muestra y estabilidad antes de decidir.

El intervalo cubre incertidumbre de calibración bajo los supuestos indicados. Para extrapolar del lote nuevo al tráfico futuro, incorporá también la variación de ese lote con un remuestreo independiente acorde a su diseño, además de revisar deriva y dependencias. Con pocos ejemplos o cero errores observados, el remuestreo puede subestimar el riesgo.

**Pistas de lectura** · pp. 103–108, estimación e intervalo. Pp. 109–111, interpretación para decidir.
