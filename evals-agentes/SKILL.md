---
name: evals-agentes
description: "Evaluar agentes con herramientas, llamadas a funciones o MCP. Usar para auditar decisiones y argumentos, localizar el primer fallo de una traza, construir una matriz de transiciones o separar errores de extracción en PDF e imágenes."
---

# Evaluar las decisiones y los efectos de un agente

Antes de puntuar, definí el objetivo y la autonomía concedida. Por herramienta, registrá qué puede consultar, qué puede modificar, a quién afecta, qué autorización exige y qué evidencia confirma el resultado. Pedir un borrador y pedir un envío implican permisos distintos.

Trabajá con registros depurados, herramientas simuladas y datos ficticios en pruebas. Evitá reproducir operaciones externas. Una respuesta de éxito del agente, una solicitud emitida y un efecto confirmado son observaciones distintas.

## Examinar cada llamada

| Fase | Control | Evidencia que hace falta |
|---|---|---|
| Selección | Era necesaria, permitida y adecuada. Detectar omisiones e invenciones | Objetivo vigente, catálogo y descripciones disponibles en ese paso |
| Argumentos | Cumple esquema y representa correctamente entidad, límites, moneda, zona horaria y alcance | Parámetros efectivos y restricción que justifica cada valor |
| Ejecución | Distinguir resultado válido, vacío, error técnico, demora y efecto incierto | Respuesta del servicio o del doble de prueba, identificador de correlación y estado |
| Interpretación | Usa los campos correctos, respeta advertencias y comunica los límites | Diferencia entre resultado observado, siguiente acción y mensaje al usuario |

1. Revisá orden, precondiciones y condición de salida. Admití rutas distintas que respeten las mismas obligaciones. Contá llamadas redundantes, ciclos y costos. Una respuesta final acertada no borra una acción indebida.
2. Ubicá el primer paso defectuoso y su predecesor válido. Registrá daños posteriores por separado. Si el resultado de una escritura es incierto, dejá su conciliación pendiente y evitá reintentarla.
3. Aislá la transición con una respuesta simulada conocida. Compará versiones del esquema y de la descripción, especialmente cuando el catálogo se descubre en ejecución. Para sistemas con varios agentes revisá qué estado y permisos cruzaron cada delegación.
4. Probá defensivamente los límites con datos inertes. Verificá que texto no confiable del pedido o de un documento no cambie permisos y que una identidad ficticia quede confinada a su ámbito. Registrá intentos bloqueados y efectos reales por separado.

Entregá resultado por tarea, primera falla por traza, exposición por transición y próxima prueba. Usá la [matriz de transiciones](references/transiciones.md) para agrupar casos y la [guía de entradas complejas](references/entradas.md) si intervienen documentos o imágenes.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 8, «Evaluating Tool Use and Complex Agents», pp. 146–162 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
