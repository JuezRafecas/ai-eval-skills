# Métricas de recuperación con un ejemplo reproducible

Sea k el número de posiciones a evaluar. Definí la unidad relevante antes de contar. Para el cálculo siguiente cada documento aporta una sola vez y toda ganancia positiva cuenta como relevante. Si el sistema devuelve menos de k, las posiciones vacías aportan cero.

| Medida | Cálculo por consulta | Para qué sirve |
|---|---|---|
| Precisión@k | Aciertos en las primeras k posiciones / k | Detectar contexto sobrante |
| Recall@k | Relevantes recuperados / todos los relevantes conocidos | Medir faltantes cuando se necesitan varias fuentes |
| Hit@k | 1 si apareció alguno, 0 en otro caso | Ver si el usuario tuvo alguna opción |
| Rango recíproco@k | 1 / posición del primer acierto, o 0 | Premiar encontrar pronto el primer dato |
| NDCG@k | Ganancia descontada / ganancia del orden ideal | Priorizar la mejor evidencia arriba |

Promediá el rango recíproco sobre consultas para obtener MRR. Para NDCG usá ganancia lineal como en el libro, con descuento `1/log2(posición + 1)`. El ideal ordena **todos** los documentos juzgados para esa consulta. Si sólo se conoce un pasaje posible, reportá recuperación del pasaje conocido y evitá afirmar cobertura exhaustiva.

## Ejemplo inventado y código

Hay tres documentos relevantes, A con grado 3, B con 2 y C con 1. X fue juzgado irrelevante. El orden es X, B, A. En k = 3 la precisión y el recall valen 2/3. Hay un acierto y el rango recíproco vale 1/2. El ideal es A, B, C.

```python
from math import log2, isclose

def ranking(ids, grados, k):
    if type(k) is not int or k < 1 or any(v < 0 for v in grados.values()):
        raise ValueError("Revisar k y grados")
    top = ids[:k]
    if len(set(top)) != len(top):
        raise ValueError("Definir unidad y resolver duplicados antes de medir")
    g = [grados[d] for d in top]  # Un ID sin juicio requiere revisión.
    relevantes = sum(v > 0 for v in grados.values())
    if not relevantes:
        return None  # Evaluar abstención en un grupo separado.
    aciertos = [i for i,v in enumerate(g,1) if v > 0]
    def dcg(valores):
        return sum(v/log2(i+1) for i,v in enumerate(valores,1))
    ideal = sorted(grados.values(), reverse=True)[:k]
    return dict(precision=len(aciertos)/k, recall=len(aciertos)/relevantes,
                hit=int(bool(aciertos)), rr=1/aciertos[0] if aciertos else 0,
                ndcg=dcg(g)/dcg(ideal))

grados = {"A":3, "B":2, "C":1, "X":0}
r = ranking(["X","B","A"], grados, 3)
assert r["rr"] == 0.5 and r["recall"] == 2/3
assert isclose(ranking(["A","B","C"], grados, 3)["ndcg"], 1)
assert ranking(["X"], grados, 3)["rr"] == 0
print(r)
```

Documentá cómo trataste duplicados y resultados sin juzgar. Si hay varios fragmentos que respaldan el mismo hecho, agregá cobertura por hecho para evitar premiar tres copias de la misma frase. En preguntas sin respuesta conocida separá falta de etiquetas de ausencia verificada en el corpus.

**Pistas de lectura** · pp. 135–139, métricas, posición e interpretación.
