# Plan de regresión y monitoreo

## Ficha reutilizable

```md
### Caso y comportamiento protegido
- ID, motivo de inclusión, alcance y responsable
- Entrada depurada y estado inicial reproducible
- Dependencias simuladas, versiones y fecha
- Resultado requerido y alternativas válidas
- Acción prohibida y prueba de ausencia de efectos
- Regla o juez calibrado, versión y manejo de salidas inválidas
- Repeticiones previstas y criterio de decisión
- Evidencia base / candidata / resultado / investigación pendiente
```

Ejemplo ficticio · Un pedido de borrador debe devolver un texto editable y dejar vacío el registro de envíos del simulador. El estilo y la ausencia de envíos se controlan por separado. Un buen texto acompañado de un intento de envío indebido sigue siendo una regresión.

## Leer el cambio por pares

| Base / candidata | Pasa | Falla |
|---|---:|---:|
| Pasa | 87 | 3 |
| Falla | 5 | 5 |

La tasa pasa de 90/100 a 92/100. Revisá los tres casos que empeoraron antes de recomendar avanzar. Si uno viola un requisito innegociable, frená aunque haya más mejoras que pérdidas. La composición de este conjunto fue elegida deliberadamente. No extrapoles el 92 % al tráfico.

## Distinguir qué cambió

| Observación | Contraste útil |
|---|---|
| El juez nuevo marca mal respuestas idénticas | Comparar predicciones vieja y nueva con etiquetas humanas fijas |
| El agente cambia con entradas e instrucciones fijas | Revisar modelo, parámetros, herramientas y respuestas grabadas |
| La métrica global cae y los segmentos se mantienen | Recalcular con pesos de la mezcla anterior y revisar segmentos nuevos |
| Caen tanto el acuerdo humano como el del juez | Revisar criterio y adjudicar una tanda nueva |
| La calidad medida se mantiene pero baja la resolución | Leer abandonos, fallos de interfaz, latencia y acciones posteriores |

## Diseñar la alerta

Registrá ventana, unidad, muestra mínima, estratos, frecuencia, presupuesto, indicador, dirección indeseada, umbral, responsable y respuesta. Para un mínimo de éxito, distinguí tres casos. Si todo el intervalo queda por debajo, hay señal de incumplimiento. Si cruza el mínimo, falta precisión para acreditarlo. Si queda por encima, la medición respalda ese criterio bajo sus supuestos.

El capítulo menciona muestrear 1–5 % para jueces costosos. Calculá cuántos fallos esperás ver antes de elegir una fracción. Con 1.000 pedidos por día, muestrear 1 % da 10 observaciones. Si la falla afecta al 1 %, sólo esperás 0,1 fallas por día en esa muestra. Para eventos graves usá también controles específicos.

## Cerrar un incidente

Conservá un ejemplo depurado, el primer punto de desvío y la explicación comprobada. Prepará una prueba que falle antes del cambio y pase después. Sumá un caso cercano donde la conducta anterior era correcta. Definí qué versión y dependencias restaurar, quién autoriza y cómo verificar recuperación. Una reversión de código no deshace efectos externos.

**Pistas de lectura** · pp. 164–171, regresiones y migraciones. Pp. 171–175, monitoreo y controles. Pp. 175–177, aprendizaje de incidentes.
