# Evals para IA

13 skills en español para evaluar aplicaciones con modelos de lenguaje. La [guía general](evals/SKILL.md) te ayuda a elegir por dónde empezar. Las otras 12 cubren desde el análisis de errores hasta la comparación de calidad, latencia y costo.

**[Probar el taller](evals/references/taller.md)** · **[Ver las 13 skills](evals/SKILL.md)** · **[Descargar ZIP](https://github.com/JuezRafecas/evals-para-ia/archive/refs/heads/main.zip)**

## Una primera evaluación en ocho conversaciones

Un asistente de tienda responde correctamente que hay stock, pero también intenta reservar el producto sin que se lo hayan pedido. ¿La sesión pasó la prueba?

El [taller](evals/references/taller.md) incluye esa conversación y otras siete trazas ficticias. Podés resolverlo leyendo el Markdown en GitHub, sin conectar servicios ni usar datos de clientes. Al terminar, compará tus criterios y tus cuentas con la [solución explicada](evals/references/solucion.md).

Si usás Codex con las skills instaladas, probá este pedido.

~~~text
$evals Resolvé el taller de ocho trazas sin leer la solución.
Ubicá el primer desvío de cada sesión, separá los casos sin evidencia
y proponé una prueba de regresión para el problema más importante.
~~~

## Elegí según el problema

| Necesito… | Skill | Recurso para empezar |
|---|---|---|
| Decidir qué medir | [`$evals-diagnostico`](evals-diagnostico/SKILL.md) | [Ficha de decisión](evals-diagnostico/references/decision.md) |
| Preparar una primera versión evaluable | [`$evals-prototipo`](evals-prototipo/SKILL.md) | [Prompt, registro y pruebas](evals-prototipo/references/prototipo.md) |
| Descubrir fallas en mis trazas | [`$evals-errores`](evals-errores/SKILL.md) | [Taller de clasificación](evals-errores/references/taller.md) |
| Resolver desacuerdos entre revisores | [`$evals-rubricas`](evals-rubricas/SKILL.md) | [Cálculo de kappa](evals-rubricas/references/acuerdo.md) |
| Validar un juez automático | [`$evals-jueces`](evals-jueces/SKILL.md) | [Calibración](evals-jueces/references/juez.md) y [tasa corregida](evals-jueces/references/correccion.md) |
| Encontrar cuándo el asistente perdió el contexto | [`$evals-dialogos`](evals-dialogos/SKILL.md) | [Pruebas de conversación y memoria](evals-dialogos/references/sesiones.md) |
| Distinguir errores de búsqueda y de generación | [`$evals-rag`](evals-rag/SKILL.md) | [Métricas](evals-rag/references/metricas.md) y [experimento](evals-rag/references/experimento.md) |
| Revisar agentes que usan herramientas | [`$evals-agentes`](evals-agentes/SKILL.md) | [Matriz de transiciones](evals-agentes/references/transiciones.md) y [entradas complejas](evals-agentes/references/entradas.md) |
| Detectar qué empeoró entre dos versiones | [`$evals-regresiones`](evals-regresiones/SKILL.md) | [Pruebas y monitoreo](evals-regresiones/references/control.md) |
| Organizar la revisión humana | [`$evals-revision`](evals-revision/SKILL.md) | [Cola y ficha de revisión](evals-revision/references/flujo.md) |
| Investigar patrones en miles de sesiones | [`$evals-exploracion`](evals-exploracion/SKILL.md) | [Análisis por segmento con SQL](evals-exploracion/references/analisis.md) |
| Bajar costos sin perder calidad | [`$evals-optimizacion`](evals-optimizacion/SKILL.md) | [Comparación de costos](evals-optimizacion/references/comparacion.md) y [cascada de modelos](evals-optimizacion/references/cascada.md) |

## Instalación en Codex

En macOS o Linux, ejecutá este bloque desde donde quieras guardar el repositorio. Crea enlaces a la copia local y conserva cualquier skill que ya tenga el mismo nombre.

~~~sh
(
  set -e
  git clone https://github.com/JuezRafecas/evals-para-ia.git
  cd evals-para-ia
  destino="${CODEX_HOME:-$HOME/.codex}/skills"
  mkdir -p "$destino"
  for skill in evals evals-*; do
    [ -f "$skill/SKILL.md" ] || continue
    if [ -e "$destino/$skill" ] || [ -L "$destino/$skill" ]; then
      printf 'Ya existe, se conserva %s\n' "$destino/$skill"
      continue
    fi
    ln -s "$PWD/$skill" "$destino/$skill"
  done
)
~~~

Abrí una conversación nueva y escribí `$evals`. Conservá la carpeta clonada para que los enlaces sigan funcionando. Para actualizar, ejecutá `git pull --ff-only` dentro de esa carpeta.

También podés descargar el ZIP y copiar las carpetas de las skills a tu directorio de skills. Conservá cada `SKILL.md` junto con su carpeta `references/`. Para que la guía general pueda abrir todos los capítulos, instalá las 13 carpetas juntas.

## Origen

La colección sigue los doce capítulos de *Evals for AI Engineers* de Shreya Shankar y Hamel Husain, publicado por O’Reilly. Cada guía indica el capítulo y las páginas de la edición consultada. Es una adaptación independiente en español con ejercicios ficticios, plantillas y ejemplos de Python y SQL. El libro no está incluido.
