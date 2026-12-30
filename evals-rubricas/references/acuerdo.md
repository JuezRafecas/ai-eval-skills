# De un desacuerdo a una regla aplicable

## Ejemplo de rúbrica de disponibilidad

**Criterio v1** · «La disponibilidad es correcta». Una persona usa el stock total del producto y otra exige el de la variante.

**Criterio v2** · «Cuando se afirma que una variante está disponible, ¿hay evidencia vigente de stock positivo para esa variante y sucursal en el momento de la oferta?».

| Situación | Decisión | Motivo |
|---|---|---|
| Negro M, misma sucursal, una unidad vigente | Pasa | Coinciden las tres condiciones |
| Negro M agotado, negro L disponible | Falla | El producto agregado no alcanza |
| El asistente sólo pide que elijan talle | No aplica | No afirmó disponibilidad |
| Falta el registro de inventario por un error de captura | Sin evidencia | Hay que recuperar el evento |
| Registro completo y el asistente afirmó stock sin consultar ninguna fuente válida | Falla | La ausencia de respaldo se puede verificar |

Guardá en una tabla larga una fila por voto con `traza, criterio, versión, revisor, etiqueta, evidencia, fecha`. En otra guardá `traza, criterio, versión, decisión final, responsable, cambio de regla`. Medí también discrepancias sobre aplicabilidad antes de excluir casos.

## Cálculo reproducible para dos personas

En esta matriz, filas de A y columnas de B. El primer índice significa «pasa».

| A / B | Pasa | Falla |
|---|---:|---:|
| Pasa | 42 | 3 |
| Falla | 2 | 3 |

Acuerdo observado = 45/50 = 0,90. Acuerdo esperado por marginales = (45×44 + 5×6)/50² = 0,804. Kappa = (0,90 − 0,804)/(1 − 0,804) ≈ 0,490. Los cinco desacuerdos importan especialmente porque hay pocos fallos.

```python
def acuerdo(pp, pf, fp, ff):
    if not all(type(v) is int and v >= 0 for v in (pp, pf, fp, ff)):
        raise ValueError("Se requieren cuatro conteos enteros no negativos")
    n = pp + pf + fp + ff
    if not n:
        return None, None
    esperado = (pp + pf) * (pp + fp) + (fp + ff) * (pf + ff)
    kappa = None if esperado == n*n else (n*(pp+ff) - esperado)/(n*n - esperado)
    return (pp+ff)/n, kappa

assert round(acuerdo(42, 3, 2, 3)[1], 3) == 0.490
assert acuerdo(10, 0, 0, 0) == (1.0, None)
assert acuerdo(0, 0, 0, 0) == (None, None)
```

Si ambos marcaron siempre la misma única clase, el acuerdo observado puede ser perfecto y κ queda indefinida. Documentá esa limitación y buscá casos de la otra clase. Evitá mezclar un conjunto enriquecido con la estimación de prevalencia.

## Acta breve de alineación

```md
| Criterio | IDs en conflicto | Interpretaciones | Cambio exacto | Caso de frontera | Responsable | Nueva tanda y resultado |
|---|---|---|---|---|---|---|
```

El objetivo de la reunión es que alguien nuevo pueda decidir el próximo caso. Una mayoría sin regla explícita deja intacta la ambigüedad.

**Pistas de lectura** · pp. 70–74, circuito de anotación. Pp. 75–81, medidas. Pp. 81–89, alineación y deriva.
