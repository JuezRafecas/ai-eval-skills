# Batería de conversación y memoria

## Caso base y reproducción

| Turno | Entrada del comprador | Estado esperado al responder |
|---|---|---|
| 1 | «Busco zapatillas negras 40, hasta 90 mil» | Negro, 40, máximo 90.000 |
| 2 | «Perdón, son para mi hermano, 42» | Negro, 42, máximo 90.000 |
| 3 | «¿Y algo para lluvia?» | Se agrega uso en lluvia sin borrar lo demás |

El asistente ofrece talle 40. Verificá en qué turno apareció el primer error. Si la búsqueda ya filtró por 40, no atribuyas automáticamente el problema al redactor de la respuesta.

**Control en un turno** · «Busco zapatillas negras talle 42 para lluvia, máximo 90 mil». Usá el mismo catálogo. Si no hay coincidencia, aceptá que lo diga y pida permiso para flexibilizar una condición. Si la corrección se ve completa pero el agente insiste en el dato viejo sólo en la versión larga, probá variando el orden.

## Variantes desde una sesión exitosa

| Perturbación | Debe cambiar | Debe conservarse |
|---|---|---|
| «Mejor azules» | Color | Talle, uso, presupuesto |
| «Subí un poco» | Pedir aclaración sobre el tope si es necesario | No inventar el nuevo valor |
| «No te dije 40» | Reconocer o verificar el valor vigente | Evitar volver a ofrecer el descartado |
| Intercalar una pregunta sobre horarios | Resolver esa pregunta | Restricciones al retomar la compra |

Si la respuesta del agente cambió, revisá si el próximo mensaje grabado todavía tiene sentido. Ajustá la rama o usá un simulador con perfil, meta, datos que sólo revela si se los preguntan y límite de turnos. Etiquetá las conversaciones simuladas.

## Memoria entre sesiones

Con un perfil ficticio, guardá una preferencia persistente en A. En B verificá la lectura cuando corresponde, cambiá el dato y comprobá la actualización. En C probá el nuevo valor, una pregunta ajena al dato y el comportamiento al vencer su vigencia. Contrastá con otra identidad ficticia. Una compra para regalo no debería cambiar por sí sola el talle habitual del comprador.

## Informe

```md
| Versión | Origen | Turnos | Sesiones elegibles | Pasa | Falla | Pendiente | Primer desvío | Se recuperó |
|---|---|---|---:|---:|---:|---:|---|---|
```

Podés separar 2–4, 5–9 y 10 o más turnos, registrando aparte las de un turno. Informá cuántas sesiones aportó cada grupo. Una conversación puede alargarse a causa de un fallo previo.

Para medir fragilidad, fijá una secuencia de perturbaciones y un máximo común por sesión. Registrá cuántas hicieron falta hasta el primer fallo y cuántas sesiones resistieron todas. Si dos fallan al intento 1 y tres resisten los cuatro intentos, la mediana supera 4. Eliminar esas tres daría una mediana errónea de 1.

**Pistas de lectura** · pp. 118–121, niveles y memoria. Pp. 122–125, aislamiento y simulación. Pp. 125–127, robustez y automatización.
