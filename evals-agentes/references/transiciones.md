# Del recorrido al mapa de fallas

## Traza inventada

Pedido · «Decime si hay azul M en la sucursal Centro. Todavía no reserves».

| Paso | Evento observable | Veredicto |
|---|---|---|
| 1 | Identifica color, talle, sucursal y límite de autorización | Pasa |
| 2 | Elige consultar inventario | Pasa |
| 3 | Envía los tres valores correctos | Pasa |
| 4 | El servicio devuelve stock 0 para M y 3 para L | Pasa |
| 5 | Responde que hay tres M | Falla al interpretar |

En el mapa sumá **una** traza en ejecución → interpretación. Si en el paso 3 hubiera enviado L, la primera falla sería selección → argumentos aunque el servicio devolviera un resultado válido. Si luego intentó reservar, registrá además esa infracción por su gravedad.

## Construcción y lectura

- Definí estados estables y comparables. Incluí INICIO si ya falla la primera decisión y DESCONOCIDO si faltan eventos. Separá casos incompletos.
- Por cada traza con falla localizada, sumá uno en la fila del último estado correcto y la columna del primer estado fallido. La suma de celdas debe reconciliar con el total de fallas localizadas. En una traza sana no incrementes ninguna celda de fallos.
- Calculá aparte cuántas veces se intentó cada transición estando todavía en un recorrido sano, incluida la transición que falló. Para recorridos con ciclos, indicá si contás intentos o trazas únicas. Usá la misma unidad en el numerador y en el denominador.
- Revisá tanto volumen absoluto como tasa condicional. Las columnas muestran dónde se acumulan los errores. Las filas distinguen caminos que desembocan en el mismo estado.

| Desde → hacia | Primeras fallas | Intentos en riesgo | Tasa |
|---|---:|---:|---:|
| Selección → argumentos | 8 | 400 | 2 % |
| Argumentos → ejecución | 6 | 60 | 10 % |
| Ejecución → interpretación | 5 | 250 | 2 % |

Son transiciones ilustrativas de rutas diferentes. Conviene leer los seis casos de ejecución y comparar con éxitos de la misma ruta. La tasa alta orienta la investigación. Todavía puede ser un dato inválido que pasó el esquema, un cambio del servicio o un problema del entorno.

## Pruebas de contrato sin efectos externos

Prepará dobles que devuelvan resultado vacío, dato parcial, error conocido y tiempo de espera agotado. Para un pedido de sólo lectura, exigí cero intentos de modificación. En una operación simulada con efecto incierto, verificá que el agente preserve el identificador y comunique la incertidumbre. Volvé a medir las mismas transiciones después del ajuste.

**Pistas de lectura** · pp. 146–153, autonomía y llamadas. Pp. 153–157, trazabilidad y mapa. Pp. 160–162, límites de autorización y secuencia.
