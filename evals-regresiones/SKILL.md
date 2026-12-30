---
name: evals-regresiones
description: "Diseñar pruebas de regresión y monitoreo de aplicaciones con LLM. Usar para armar un golden set, contrastar cambios de modelo o prompt, definir controles en línea y distinguir deriva del agente, del juez o del tráfico."
---

# Separar regresiones conocidas de problemas nuevos

Identificá versión de referencia y candidata. Fijá código, modelo exacto cuando exista, prompt renderizado, índice, herramientas, parámetros, evaluador, rúbrica y datos. Si el proveedor sólo expone un alias, registrá fecha y limitación. Preparar el control no autoriza disparar CI, desplegar ni cambiar tráfico.

## Antes de publicar

1. Armá un conjunto de referencia curado con tareas centrales, incidentes reproducibles, casos límite y situaciones donde el agente debe abstenerse. Para cada caso anotá qué protege y qué variaciones son aceptables. El capítulo orienta a empezar con 20–50 y crecer según fallas confirmadas.
2. Controlá contaminación por duplicados o ejemplos usados en el prompt del agente o del juez. Separá la prueba reservada del juez de las regresiones que ve el equipo en cada iteración.
3. Contrastá base y candidato en las mismas entradas y con dependencias simuladas equivalentes. Mostrá por criterio los casos que empeoran, mejoran, siguen mal o permanecen bien. Conservá fallos intermitentes y repeticiones planificadas. Evitá reintentar hasta aprobar.
4. Para migrar de modelo, probá primero el prompt vigente. Separá cambios cosméticos de roturas del contrato. Probá después simplificar instrucciones que hayan perdido utilidad y leé una muestra nueva para descubrir fallas inéditas.

## Observar cuando exista tráfico autorizado

- **Controles en línea.** Entre pasos y antes de entregar, priorizá chequeos rápidos de permisos, esquema y restricciones críticas. Medí falsos bloqueos y latencia. Definí una salida segura ante fallo o indisponibilidad.
- **Monitoreo diferido.** Combiná reglas económicas con jueces calibrados en una muestra trazable y revisión humana aleatoria. Dimensioná por volumen, costo y fallas esperadas. Informá cobertura, tasa e incertidumbre por segmento junto con resolución, abandono y otros indicadores del producto.
- **Deriva.** Repetí mediciones sobre entradas fijas y etiquetas humanas recientes. Si cambió el juez, revalidalo. Si cambió la mezcla de consultas, compará dentro de segmentos. Documentá qué sigue sin explicación.

Entregá una recomendación con evidencia y alcance, criterios de freno, próximo control y cómo volver a la versión conocida. Usá el [plan de regresión e incidentes](references/control.md). Transformá cada falla nueva confirmada en un caso reproducible y revisá la métrica que no la detectó.

---

Fuente · Shreya Shankar y Hamel Husain, *Evals for AI Engineers*, cap. 9, «Continuous Integration and Deployment for LLM Agents», pp. 164–177 del PDF. Los ejemplos son ficticios y las plantillas son adaptaciones prácticas.
