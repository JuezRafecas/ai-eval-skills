# Ficha de decisión y diagnóstico diferencial

## Para completar

```md
## Cambio bajo consideración
- Usuario, tarea y resultado que puede comprobar
- Alternativa actual y costo de equivocarse
- Caso bueno / malo y primer evento que los distingue
- Hipótesis principal / alternativa / observación que las separaría
- Qué dato o decisión de producto falta y quién puede aportarlo
- Unidad / población / período / exclusiones
- Evento desfavorable / casos elegibles / casos sin evidencia
- Efecto mínimo útil / criterio que no puede empeorar
- Siguiente prueba / responsable / cuándo volver a medir
```

## La misma queja puede requerir tres intervenciones distintas

Una tienda recibe «me ofreció un talle que no había». La ficha de producto muestra stock total. La variante solicitada no tiene unidades.

| Lo que averiguamos | Qué hacer primero | Qué evitar |
|---|---|---|
| El equipo nunca vio pedidos con color y talle simultáneos | Leer conversaciones con dos restricciones y revisar el modelo de variantes | Añadir una excepción para un único SKU |
| El agente ve las variantes, pero «disponible» se definió por producto | Acordar disponibilidad por variante, sucursal y momento de consulta | Penalizar respuestas con una regla decidida después y ocultar el cambio |
| El agente recibe la regla y el stock de la variante, falla al reformular el pedido | Medir paráfrasis en casos reservados y probar un filtro de elegibilidad | Dar por resuelto el problema por una ejecución exitosa |

## Una primera medición útil

Tomá una conversación con una solicitud explícita de variante como unidad. En cada conversación marcá si se ofreció **al menos una** variante agotada como disponible. Usá el inventario visible al momento de la respuesta. Reportá por separado las conversaciones sin inventario reconstruible y aquellas sin oferta.

En un lote inventado de 40 pedidos, 5 carecen de inventario histórico. Hay 3 fallos entre los 35 verificables. Informá 3/35 y cobertura 35/40. Si todos los casos desconocidos fueran aceptables o todos fallaran, la tasa sobre los 40 estaría entre 3/40 y 8/40. Es un rango por datos faltantes, no un intervalo estadístico.

Para evitar que gane un asistente que nunca recomienda, medí también cuántos pedidos con alternativas válidas recibieron una opción útil. Quien decide la publicación debe definir qué deterioro toleraría y qué trataría como incidente.

**Pistas de lectura** · pp. 18–21, usos y alcance. Pp. 22–25, diagnóstico. Pp. 26–28, ciclo de evaluación.
