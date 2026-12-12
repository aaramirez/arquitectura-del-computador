---
titulo: "Paralelismo a nivel de instrucción"
curso: "Arquitectura del computador"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Paralelismo a nivel de instrucción

*El pipeline, la línea de montaje de instrucciones del capítulo 9, termina, en el mejor caso, una instrucción por ciclo. Los procesadores de hoy terminan varias: emiten de a cuatro, de a seis o de a ocho, las reordenan por dentro, les cambian el nombre a los registros y ejecutan antes de saber si hacía falta. Este capítulo arma esa maquinaria sobre el programa de la lista, mide cuánto paralelismo hay de verdad en él y muestra el precio de tanta astucia: Spectre.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html.

El material de Computación está en proceso de curado: puede tener errores.

## Emitir varias instrucciones por ciclo: superescalar y VLIW

El computador del curso ya tiene un *pipeline* (línea de montaje) de cinco etapas: IF (*instruction fetch*, búsqueda), ID (*instruction decode*, decodificación), EX (*execute*, ejecución), MEM (*memory access*, acceso a memoria) y WB (*write back*, escritura del resultado): mientras una instrucción se ejecuta, la siguiente se decodifica y la de más atrás se busca en memoria. En el mejor caso termina **una** instrucción por ciclo. Para pasar de ahí hay que hacer algo distinto: tratar varias instrucciones en la misma etapa a la vez.

> **Imagínalo así.** Una cocina de restaurante con una sola cocinera sigue la comanda en orden, plato por plato. Con cuatro cocineros, el jefe de cocina mira la comanda entera y reparte: la ensalada y la sopa no dependen de nada y salen juntas; el postre espera al horno, y mientras tanto nadie se queda mirando. Ese jefe de cocina, que decide qué se puede hacer a la vez sin cambiar lo que recibe el cliente, es lo que este capítulo construye dentro del procesador.

Cuando varias instrucciones independientes de un mismo programa se ejecutan al mismo tiempo, se aprovecha el **paralelismo a nivel de instrucción** (*instruction-level parallelism*, ILP). Su medida práctica es el **IPC** (*instructions per cycle*, instrucciones por ciclo), el inverso del CPI (*cycles per instruction*, ciclos por instrucción) de la ecuación de hierro del [capítulo 8](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html). Un *pipeline* escalar tiene IPC de a lo sumo 1; para superarlo hay dos caminos.

El primero es el **procesador superescalar** (*superscalar processor*): el hardware busca varias instrucciones por ciclo, comprueba cuáles pueden ir juntas y las emite a varias unidades de ejecución. Cuántas puede mandar por ciclo es su **ancho de emisión** (*issue width*). El término lo acuñaron Tilak Agerwala y John Cocke, de IBM, en 1987. El Pentium de Intel (1993) emitía dos instrucciones por ciclo en orden, por dos tuberías llamadas U y V; un núcleo actual de Intel, AMD o Apple decodifica entre seis y ocho por ciclo.

El segundo es la **VLIW** (*Very Long Instruction Word*, palabra de instrucción muy larga), que Josh Fisher propuso en 1983. Aquí el hardware no decide nada: el **compilador** arma paquetes de instrucciones que caben juntas, uno por ciclo, y rellena con **nop** (*no operation*, instrucción que no hace nada) las casillas que no puede llenar. El hardware queda más simple, pero el código engorda y el compilador tiene que adivinar en tiempo de compilación cosas que solo se saben al ejecutar, como cuánto tarda una carga. Intel y HP apostaron por esa idea con Itanium (2001), que dejó de venderse en 2021. La VLIW sobrevive donde el código es predecible: en procesadores de señales digitales (*digital signal processors*, DSP) como el Hexagon de Qualcomm.

*Diagrama: **Las casillas de emisión, ciclo por ciclo.** Cada fila es un ciclo y cada recuadro, una casilla donde cabe una instrucción. A la izquierda, el procesador escalar: una por ciclo, con un ciclo vacío después de cada `lw` porque el `add` necesita el número que la carga todavía no trae (aquí la carga entrega su dato dos ciclos después de emitirse: uno para la dirección y otro para la memoria ideal de un ciclo). En el medio, un superescalar de cuatro casillas que emite en orden: cada vuelta del bucle cabe en tres ciclos, pero quedan muchas casillas vacías (punteadas). A la derecha, una VLIW imaginaria de cuatro casillas, con el bucle reescrito con `bne` al final: el compilador repite tres paquetes y rellena con `nop` lo que no puede llenar.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-diagrama-1))

En la figura, el superescalar emite 25 instrucciones en 12 ciclos: más del doble que el escalar, pero muy lejos de las 48 casillas que tiene. Las casillas vacías son el tema del capítulo. Se vacían por dos razones: una instrucción necesita un resultado que no está listo, o el procesador no sabe todavía qué instrucción viene después de un salto.

## Dependencias verdaderas, falsas y de salida

Dos instrucciones pueden ir juntas si ninguna necesita algo de la otra. Para saber cuándo, hay que clasificar lo que las une. Mira dos vueltas del bucle del programa de la lista, sin los saltos:

```
#1  lw   t0, 0(a0)
#2  add  a2, a2, t0
#3  addi a0, a0, 4
#4  addi a1, a1, -1
#5  lw   t0, 0(a0)
#6  add  a2, a2, t0
#7  addi a0, a0, 4
#8  addi a1, a1, -1
```

- **Dependencia verdadera** (*true dependence*), o de datos: #2 lee `t0`, que escribe #1. Se llama **RAW** (*read after write*, leer después de escribir), y ningún truco la elimina: el número tiene que existir antes de sumarlo. En estas ocho instrucciones hay seis, como #3 → #5 por `a0` o #5 → #6 por `t0`.
- **Antidependencia** (*antidependence*), o **WAR** (*write after read*, escribir después de leer): #5 escribe `t0`, que #2 todavía tiene que leer. Si #5 se adelantara, #2 leería el número equivocado. Pero #5 no usa nada de #2: solo comparten el **nombre** `t0`.
- **Dependencia de salida** (*output dependence*), o **WAW** (*write after write*, escribir después de escribir): #1 y #5 escriben los dos `t0`, y al final tiene que quedar el valor de #5.

Las dos últimas son **dependencias falsas** (*name dependences*): aparecen porque la ISA (*Instruction Set Architecture*, arquitectura del conjunto de instrucciones) tiene solo 32 registros y el compilador los reutiliza, no porque un cálculo necesite al otro. Las verdaderas son una propiedad del cálculo; las falsas, de cómo se escribió.

*Diagrama: **Dependencias y renombrado.** A la izquierda, las ocho instrucciones con sus registros de la ISA. A la derecha del código, en azul y continuas, las seis dependencias verdaderas, con el registro que las causa. A la izquierda, naranjas y a trazos, las tres antidependencias (#1 → #3 por `a0`, #2 → #5 por `t0`, #5 → #7 por `a0`), y en morado y punteada, la dependencia de salida #1 → #5 por `t0`. (Los pares #2 → #6, #3 → #7 y #4 → #8 también escriben el mismo registro, pero ya los ordena una dependencia verdadera.) Al lado, el mismo código después del renombrado: cada resultado tiene un registro físico nuevo, de `p5` a `p12`, y solo quedan las flechas azules.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-diagrama-2))

Las dependencias verdaderas forman un grafo, y su camino más largo es el **camino crítico** (*critical path*): aunque el procesador tuviera casillas infinitas, no podría terminar antes. En el programa de la lista con sus cinco números, el camino crítico mide **8 ciclos** para 33 instrucciones: un procesador ideal tendría un IPC de 33 / 8 ≈ 4,1. Las cifras de este capítulo salen de un simulador con supuestos simples y declarados: la ALU (*Arithmetic Logic Unit*, unidad aritmético-lógica) entrega su resultado al ciclo siguiente, la carga dos ciclos después y el `ebreak` espera a que todo termine.

¿Y si el programa tuviera menos dependencias? El cuello de botella del bucle es la cadena de sumas en `a2`: cada `add` espera al anterior. Un compilador puede **desenrollar** el bucle (*loop unrolling*), copiando el cuerpo varias veces para pagar el salto y los contadores una sola vez, y repartir la suma en dos acumuladores que avanzan en paralelo. Esta es una variante del programa de la lista, desenrollada por 4, que supone que la cantidad es múltiplo de 4 (un compilador real agrega un bucle corto para el resto):

```
        addi a2, x0, 0        # acumulador de los elementos pares
        addi a3, x0, 0        # acumulador de los impares
bucle:  beq  a1, x0, fin
        lw   t0, 0(a0)
        lw   t1, 4(a0)
        lw   t2, 8(a0)
        lw   t3, 12(a0)
        add  a2, a2, t0
        add  a3, a3, t1
        add  a2, a2, t2
        add  a3, a3, t3
        addi a0, a0, 16
        addi a1, a1, -4
        j    bucle
fin:    add  a2, a2, a3       # total = pares + impares
        ebreak
```

Con una lista de 100 números, el código original ejecuta 603 instrucciones y su camino crítico es de 103 ciclos; el desenrollado ejecuta 305 y su camino crítico baja a 54. Las cuatro cargas de cada vuelta no dependen entre sí y las dos cadenas de sumas avanzan a la vez. Reordenar sumas de enteros no cambia el resultado (la suma de enteros es asociativa, incluso con desbordamiento); con números de punto flotante sí puede cambiarlo, y por eso los compiladores no lo hacen sin permiso. Cómo decide un compilador estas transformaciones es tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

### Práctica (en el navegador): Mira a un compilador desenrollar el bucle de la lista

Vas a compilar la suma de una lista en C para RISC-V con Compiler Explorer (godbolt.org), que es gratuito y no pide registro, y a comparar el código con y sin desenrollado.

1. Abre [Compiler Explorer](https://godbolt.org), elige C en el menú de lenguaje y pega esta función:

```
int suma(const int *lista, int n) {
    int total = 0;
    for (int i = 0; i < n; i++)
        total += lista[i];
    return total;
}
```

2. En el selector de compilador elige «RISC-V (32-bits) gcc» (la versión más reciente) y escribe `-O2` en las opciones.
3. Cambia las opciones a `-O2 -funroll-loops` y compara.
4. Elige ahora «RISC-V rv32gc clang» con `-O2`.

**Qué observar:** con `-O2`, gcc deja un bucle de cuatro instrucciones (`lw`, `addi`, `add` y `bne`) parecido al del curso, con el salto al final. Con `-funroll-loops` el bucle principal hace ocho `lw`, intercalados con las sumas, con desplazamientos 0, 4, 8… 28 y un solo `addi` para el puntero, más un preámbulo que atiende el resto cuando la cantidad no es múltiplo de 8. Fíjate en las sumas: forman una sola cadena, cada `add` usa el resultado del anterior. El compilador quitó trabajo de control, pero no partió la dependencia verdadera; eso lo tiene que hacer la persona que programa, con dos acumuladores, o el compilador cuando vectoriza. Con clang y `-O2` sale un bucle de cuatro instrucciones casi igual al de gcc. Los nombres exactos de los registros pueden cambiar con la versión.

## Renombrado de registros

Si las dependencias falsas vienen de reutilizar nombres, la solución es tener más nombres. El procesador guarda un banco de **registros físicos** (*physical registers*) mucho más grande que los 32 **registros de la arquitectura** (*architectural registers*) que ve el programa, y cada vez que una instrucción va a escribir un registro le asigna uno físico libre. Es el **renombrado de registros** (*register renaming*).

> **Imagínalo así.** En un guardarropa, si cada cliente colgara su abrigo en un gancho con su nombre, dos clientes con el mismo nombre tendrían que turnarse. El guardarropa entrega una ficha numerada: cada abrigo recibe un número nuevo, aunque los dueños se llamen igual, y nadie espera a nadie. El renombrado es esa ficha.

La traducción la lleva una **tabla de alias de registros** (*register alias table*, RAT): para cada registro de la arquitectura, qué registro físico tiene su valor más reciente. Al empezar, `a0` está en `p1`, `a1` en `p2`, `a2` en `p3` y `t0` en `p4`. La primera instrucción, `lw t0, 0(a0)`, lee `a0` (la tabla dice `p1`) y escribe `t0`, que recibe un físico nuevo, `p5`; desde ahí, quien lea `t0` leerá `p5`:

```
#1  lw   p5, 0(p1)        t0 → p5
#2  add  p6, p3, p5       a2 → p6
#3  addi p7, p1, 4        a0 → p7
#4  addi p8, p2, -1       a1 → p8
#5  lw   p9, 0(p7)        t0 → p9
#6  add  p10, p6, p9      a2 → p10
#7  addi p11, p7, 4       a0 → p11
#8  addi p12, p8, -1      a1 → p12
```

Ahora #5 escribe `p9` y #2 lee `p5`: ya no se estorban. La antidependencia y la dependencia de salida desaparecieron; las seis verdaderas siguen ahí, como muestra la figura de las dependencias. El renombrado no puede crear paralelismo que el cálculo no tiene, pero libera todo el que los nombres escondían.

¿Cuándo se libera un registro físico? Cuando ya nadie puede necesitarlo: `p5` deja de servir cuando una instrucción posterior que escribe `t0` (aquí #5, con `p9`) se vuelve definitiva. Un núcleo actual tiene del orden de 200 a 300 registros físicos para enteros; el número exacto depende del diseño y las empresas no siempre lo publican.

## Ejecución fuera de orden: el algoritmo de Tomasulo y el búfer de reordenamiento

Con los nombres resueltos, falta el jefe de cocina: alguien que mire varias instrucciones a la vez y despache cada una apenas tenga sus datos, sin esperar a las de adelante. Es la **ejecución fuera de orden** (*out-of-order execution*). El programa entra en orden y sale en orden; lo de en medio, no.

La primera máquina que despachaba instrucciones según sus datos fue la CDC 6600 (1964), de Seymour Cray y James Thornton, con un **marcador** (*scoreboard*) que llevaba la cuenta de qué unidad usaba qué registro; pero se detenía ante las dependencias falsas. En 1967, Robert Tomasulo publicó el diseño de la unidad de punto flotante del IBM System/360 Modelo 91, que además renombraba. El **algoritmo de Tomasulo** (*Tomasulo's algorithm*) tiene tres piezas:

1. **Estaciones de reserva** (*reservation stations*): casilleros delante de cada unidad de ejecución donde la instrucción espera sus operandos. Cada operando está como valor (campos `Vj` y `Vk`) o como **etiqueta** de quién lo va a producir (campos `Qj` y `Qk`). La etiqueta es el renombrado: en lugar de «espero a `t0`» dice «espero el resultado de la instrucción 1».
2. **Bus común de datos** (*common data bus*, CDB): cuando una unidad termina, anuncia por el bus «etiqueta + valor», y todas las estaciones que esperaban esa etiqueta copian el valor a la vez. Nadie pasa por el banco de registros.
3. **Emisión en orden**: las instrucciones salen de la cola en el orden del programa, toman una estación libre y leen cada operando, como valor si ya existe o como etiqueta si no.

El Tomasulo original tenía un problema: las instrucciones escribían los registros en el orden en que terminaban. Si una fallaba (una división por cero, una página que no está en memoria) o venía después de un salto mal predicho, algunas posteriores ya habían cambiado registros, y no había un punto limpio donde detenerse. Para eso existe el **búfer de reordenamiento** (*reorder buffer*, ROB), que James Smith y Andrew Pleszkun describieron en 1985: una fila circular, en el orden del programa, donde cada instrucción reserva un lugar al emitirse y deja su resultado al terminar. Solo la instrucción de la cabeza, ya terminada, se **confirma** (*commit* o *retire*) y copia su valor al banco de registros. En los procesadores con ROB, el número de entrada sirve como etiqueta de renombrado.

*Diagrama: **El núcleo fuera de orden.** Arriba, la cola de instrucciones alimenta la emisión, que traduce los registros con la tabla de alias, reserva una entrada en el búfer de reordenamiento (a la derecha, en morado) y manda la instrucción a una estación de reserva de carga o de la ALU. Cada estación espera sus operandos: el estado es el del final del ciclo 3 del laboratorio, con `add` en ALU1 esperando a `ROB1` y la segunda carga en Carga2 esperando a `ROB3`. Los resultados salen por el bus común de datos (naranja), que llega a las estaciones y al ROB, y el ROB confirma en el banco de registros, de a una entrada por vez desde la cabeza, en el orden del programa.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-diagrama-3))

Así, el procesador **ejecuta** fuera de orden pero **confirma** en orden, y logra una **excepción precisa** (*precise exception*): si la instrucción 5 falla, las cuatro anteriores quedan confirmadas, ninguna posterior dejó rastro en los registros, y el sistema operativo puede atender el problema y reanudar justo ahí. Esa garantía es el contrato del [capítulo 6](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html): la ISA promete ejecución en orden, y el hardware la cumple por fuera aunque por dentro haga otra cosa.

*Diagrama: **La vida de una instrucción fuera de orden.** El diagrama sigue a `add a2, a2, t0`, la número 2 del laboratorio, con la memoria de un ciclo. ① En el ciclo 1 sale de la cola. ② El renombrado le reserva `ROB2` y anota que `a2` lo va a escribir `ROB2`. ③ La manda a la estación ALU1 con `Vj = 0` (el valor de `a2`) y, en lugar de `t0`, la etiqueta `ROB1`. ④ En el ciclo 4 el bus anuncia `ROB1 = 3` y la estación lo copia. ⑤ En el ciclo 5 la ALU suma 0 + 3. ⑥ y ⑦ En el ciclo 6 el resultado sale por el bus y queda en `ROB2`. ⑧ En el ciclo 7, ya confirmada la número 1, `a2 = 3` pasa al banco de registros. ⑨ Si un salto anterior se hubiera predicho mal, `ROB2` se borraría y `a2` nunca cambiaría. A la derecha, las fases.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-diagrama-4))

Con la memoria de un ciclo, dos instrucciones emitidas y dos confirmadas por ciclo, cinco estaciones (dos de carga y tres de la ALU), dos ALU y dos buses, las ocho instrucciones quedan así:

| # | Instrucción | Emite | Ejecuta | Escribe | Confirma |
|---|---|---|---|---|---|
| 1 | `lw t0, 0(a0)` | 1 | 2–3 | 4 | 5 |
| 2 | `add a2, a2, t0` | 1 | 5 | 6 | 7 |
| 3 | `addi a0, a0, 4` | 2 | 3 | 4 | 7 |
| 4 | `addi a1, a1, -1` | 2 | 3 | 5 | 8 |
| 5 | `lw t0, 0(a0)` | 3 | 5–6 | 7 | 8 |
| 6 | `add a2, a2, t0` | 4 | 8 | 9 | 10 |
| 7 | `addi a0, a0, 4` | 5 | 6 | 7 | 10 |
| 8 | `addi a1, a1, -1` | 6 | 7 | 8 | 11 |

Terminan de ejecutar en el orden 1, 3, 4, 2, 5, 7, 8, 6, y se confirman del 1 al 8. Sin renombrado, la segunda carga tendría que esperar a que el primer `add` leyera `t0`, y todo tardaría 12 ciclos en lugar de 11. Con una memoria de cinco ciclos, la diferencia sube a 15 contra 20: cuanto más larga es la espera, más vale poder adelantar trabajo.

> **Laboratorio interactivo: Tomasulo paso a paso: mira las estaciones de reserva, el renombrado y el orden en que terminan las instrucciones**
>
> Pulsa «Un ciclo» y sigue la lectura de abajo: dice qué se emite, qué ejecuta, qué sale por el bus y qué se confirma. En las estaciones, una etiqueta naranja (`ROB1`) es un operando que todavía no existe. Cuando termine, compara el orden de la columna «Escribe» con el de «Confirma». Después sube los ciclos de la memoria a 4 o 5: ¿qué instrucciones se adelantan a la carga? Por último, pasa a «Sin renombrado» y busca el ciclo en que la segunda carga no se emite: ¿a quién espera, y por qué esa espera es innecesaria?
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-lab-1

Los núcleos actuales son la misma idea a escala. El P6 de Intel (Pentium Pro, 1995), el primer x86 fuera de orden, tenía un ROB de 40 entradas. Golden Cove, el núcleo grande de los Core de 12.ª generación (2021), decodifica seis instrucciones por ciclo y tiene un ROB de 512 entradas, según lo presentó Intel. En RISC-V, BOOM (*Berkeley Out-of-Order Machine*) es un núcleo fuera de orden de código abierto que se puede leer línea por línea.

## Especulación: ejecutar antes de saber si hacía falta

Queda el segundo motivo de las casillas vacías: los saltos. En el programa de la lista, una de cada tres instrucciones ejecutadas es un salto (11 de 33). Si el procesador esperara a resolver cada `beq` antes de buscar lo siguiente, la ventana de instrucciones nunca se llenaría. El [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html) presentó la **predicción de saltos** (*branch prediction*); con un ROB se puede ir más lejos: ejecutar lo que viene después del salto predicho como si la predicción fuera cierta. Es la **ejecución especulativa** (*speculative execution*).

> **Imagínalo así.** Un mesero ve entrar a un cliente que pide lo mismo todos los días y pone su café antes de que hable. Si el cliente pide lo de siempre, ganó minutos; si pide otra cosa, retira la taza y nadie se entera, salvo por el café que se perdió.

El ROB hace posible retirar la taza. Las instrucciones especuladas ejecutan, escriben sus resultados en el ROB y esperan. Si el salto se resuelve como se predijo, se confirman normalmente. Si no, el procesador **vacía** (*flush*) todas las entradas posteriores al salto, restaura la tabla de alias y busca por el camino correcto. Nada de lo especulado llegó a los registros ni a la memoria: las escrituras a memoria también esperan en una cola hasta confirmarse. El costo de un fallo es el trabajo tirado y el tiempo de volver a llenar el *pipeline*, que en un núcleo grande ronda los 15 a 20 ciclos.

### Cuánto paralelismo hay de verdad

Con todas las piezas, se puede medir. El simulador del laboratorio emite hasta W instrucciones por ciclo, en orden o fuera de orden, con predicción perfecta o sin predicción (lo que sigue a un salto se busca cuando el salto se resuelve), y una ventana de 64 instrucciones. Para una lista de 100 números:

| Máquina | Ancho 1 | Ancho 2 | Ancho 4 | Ancho 8 |
|---|---|---|---|---|
| En orden, sin predicción | 904 | 703 | 603 | 603 |
| Fuera de orden, sin predicción | 904 | 603 | 503 | 403 |
| En orden, predicción perfecta | 703 | 403 | 302 | 302 |
| Fuera de orden, predicción perfecta | 604 | 303 | 153 | 103 |
| Desenrollada ×4, fuera de orden, predicción perfecta | 305 | 153 | 80 | 54 |

Tres lecciones salen de la tabla. Sin predicción, el ancho casi no sirve: los saltos cortan el flujo cada pocas instrucciones. En orden, el procesador se estanca en 302 ciclos desde el ancho 3, porque una instrucción que espera detiene a todas las de atrás. Y fuera de orden con predicción perfecta llega a 103 ciclos, el camino crítico, desde el ancho 6: de ahí no baja con más casillas, solo con otro programa, como el desenrollado.

*Diagrama: **Cuánto paralelismo hay de verdad.** Ciclos para sumar una lista de 100 números según el ancho de emisión, de 1 a 8, con cinco máquinas. Las líneas a trazos no predicen saltos y se aplanan pronto. La verde (en orden, con predicción perfecta) se estanca en 302 desde el ancho 3. La azul (fuera de orden, con predicción perfecta) baja hasta 103 y ahí se queda: es el camino crítico del programa. La morada, la versión desenrollada con dos acumuladores, llega a 54, su propio camino crítico.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-diagrama-5))

> **Laboratorio interactivo: Mueve el ancho de emisión de 1 a 8 y mira cuánto paralelismo hay de verdad en un programa**
>
> Mueve el ancho y mira las barras: cada una es el total de ciclos con ese ancho, y la línea punteada es el camino crítico, el piso que ningún ancho atraviesa. Abajo, la cuadrícula muestra qué se emitió en cada casilla de cada ciclo. Cambia a «En orden» y después a «Sin predicción»: ¿desde qué ancho deja de servir agregar casillas? Prueba también «La lista de 5, sin bucle»: tiene el IPC más bajo de los cuatro programas y, sin embargo, es el que termina primero. ¿Por qué?
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-lab-2

David Wall, de Digital Equipment, hizo en 1991 un estudio clásico de este tipo sobre programas reales: con supuestos realistas encontró, en la mayoría, un paralelismo de unas pocas instrucciones por ciclo, muy por debajo de lo que daba una máquina perfecta. Por eso los anchos se detuvieron entre 4 y 8, y el esfuerzo pasó a predecir mejor, a agrandar la ventana y, en el capítulo 14, a poner varios núcleos.

## Spectre y Meltdown: cuando la especulación deja rastros (los ataques están en Seguridad informática)

La especulación promete que lo que se descarta no deja rastro. Eso es cierto para los registros y la memoria, pero no para todo lo demás: una instrucción especulada que lee memoria trae esa línea a la **caché** (*cache*), la memoria pequeña y rápida del [capítulo 12](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html), y al vaciar el ROB la línea se queda ahí. Medir cuánto tarda leer algo dice si estaba en la caché. Una información que se filtra por un efecto secundario así, como el tiempo, es un **canal lateral** (*side channel*).

Como adelantó el caso real del [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html), en enero de 2018 se publicaron Spectre y Meltdown, dos familias de ataques que lo aprovechan. Las descubrieron Jann Horn, de Google Project Zero, y en paralelo equipos académicos, entre ellos los de Paul Kocher y de la Universidad Tecnológica de Graz. **Spectre** engaña al predictor de saltos para que el programa víctima, especulando, lea fuera de los límites que su propio código comprueba. **Meltdown** aprovechaba que algunos procesadores, sobre todo de Intel, dejaban que una carga especulada leyera memoria del núcleo del sistema operativo antes de comprobar el permiso.

*Diagrama: **Spectre, variante 1.** Arriba, el código víctima: comprueba que `x` sea menor que `tamaño` y solo entonces lee. ① y ② El atacante lo llama muchas veces con `x` válido y el predictor aprende que el `if` suele ser verdadero. ③ y ④ Luego lo llama con `x` fuera de rango, mientras `tamaño` no está en la caché, y el predictor dice «verdadero». ⑤ y ⑥ Especulando, el núcleo lee un byte secreto y trae a la caché la línea de `sonda` que le corresponde. ⑦ Llega `tamaño`: el `if` era falso y todo se descarta, salvo esa línea. ⑧ y ⑨ El atacante mide cuánto tarda leer cada línea de `sonda`, y la rápida delata el byte.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-diagrama-6))

Meltdown se corrigió en el sistema operativo, separando las tablas de páginas del núcleo y del programa (en Linux se llamó KPTI, *kernel page-table isolation*, aislamiento de las tablas de páginas del núcleo), y después en el hardware. Spectre no tiene una corrección única: afecta a casi todo procesador que especula, y se mitiga con barreras que detienen la especulación en puntos sensibles, con cambios en los predictores y con compiladores que evitan los patrones peligrosos, a cambio de rendimiento. La lección de arquitectura es que el contrato de la ISA habla de valores, no de tiempos, y el tiempo también es información. Los ataques en detalle y cómo se defienden los sistemas están en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

## Hilos simultáneos (SMT o *hyper-threading*)

Aun con todo lo anterior, un solo programa rara vez llena las casillas: en el laboratorio, el programa de la lista en un núcleo fuera de orden de cuatro casillas ocupa el 75 %. Si las instrucciones de un programa no alcanzan, se pueden mezclar las de **dos**. Es el **multihilo simultáneo** (*simultaneous multithreading*, SMT), que Dean Tullsen, Susan Eggers y Henry Levy propusieron en 1995: el núcleo tiene dos juegos de registros de la arquitectura, dos contadores de programa y dos tablas de alias, y comparte todo lo demás. Como el renombrado ya separa los datos, las estaciones de reserva pueden mezclar instrucciones de los dos hilos en el mismo ciclo. Un **hilo** (*thread*) es una secuencia de instrucciones con su propio contador de programa; quién los crea y los reparte es tema de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

*Diagrama: **Hilos simultáneos.** Un núcleo fuera de orden de cuatro casillas, con dos hilos que suman cada uno la lista de 5. Cada columna es un ciclo y cada fila, una casilla; azul es el hilo A y rosa el hilo B. Arriba, un hilo y después el otro: 22 ciclos, con 66 instrucciones en 88 casillas (75 %). Abajo, con SMT, las instrucciones de los dos se mezclan en el mismo ciclo: todo termina en 17 ciclos, con 66 de 68 casillas ocupadas (97 %). Cada hilo por separado tarda más (17 ciclos en lugar de 11), pero juntos terminan antes.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html#10-diagrama-7))

Intel lo llamó *Hyper-Threading* y lo puso en sus Xeon y Pentium 4 de 2002, con un costo que estimó en menos del 5 % del área del chip. AMD lo usa desde Zen (2017) e IBM llegó a ocho hilos por núcleo en POWER8 (2014). Para el sistema operativo, cada hilo es un procesador lógico más. El SMT no acelera un programa: aumenta lo que el núcleo termina por segundo. Y tiene costos: los dos hilos compiten por la caché y, como en Spectre, uno puede espiar al otro por los tiempos. Por eso varios diseños recientes lo dejaron: Apple no lo usa en sus chips M, e Intel lo quitó de los núcleos grandes de Lunar Lake (2024). Repartir el trabajo entre muchos núcleos e hilos es el tema de [Computación paralela](https://aaramirez.github.io/computacion-paralela/temario.html).

### Práctica (en la terminal): Cuenta los núcleos físicos y los procesadores lógicos de tu equipo

Vas a comparar cuántos núcleos tiene tu procesador y cuántos procesadores ve el sistema operativo. Solo lees información, no cambias nada.

```
# Windows (PowerShell)
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
python -c "import os; print(os.cpu_count())"

# macOS
sysctl -n machdep.cpu.brand_string
sysctl -n hw.physicalcpu
sysctl -n hw.logicalcpu
python3 -c "import os; print(os.cpu_count())"

# Linux
lscpu
grep . /sys/devices/system/cpu/vulnerabilities/*
python3 -c "import os; print(os.cpu_count())"
```

1. Anota el número de núcleos físicos y el de procesadores lógicos (en `lscpu`, multiplica «Core(s) per socket» por «Socket(s)» y mira «Thread(s) per core»).
2. Compara con lo que devuelve Python, que cuenta procesadores lógicos.

**Qué observar:** si los lógicos son el doble que los físicos, tu procesador tiene SMT con dos hilos por núcleo (por ejemplo, 4 núcleos y 8 lógicos en un Core i7 de escritorio de 2015). Si son iguales, no lo tiene o está desactivado: pasa en los chips M de Apple y en varios procesadores recientes. En Linux, los archivos de `vulnerabilities` dicen, para Spectre, Meltdown y sus parientes, si tu procesador es vulnerable y qué mitigación usa el núcleo del sistema; `lscpu` muestra lo mismo en sus últimas líneas.

> **Un caso real.** El IBM System/360 Modelo 91 se anunció en 1964 y se entregó desde 1967, con una unidad de punto flotante que usaba el algoritmo de Tomasulo: tres estaciones de reserva para la suma, dos para la multiplicación y división, y un bus común de datos. IBM construyó muy pocas unidades, y la ejecución fuera de orden pasó casi tres décadas en las supercomputadoras antes de llegar a los procesadores personales con el Pentium Pro y sus contemporáneos de mediados de los noventa. Hoy, un teléfono hace con cada núcleo grande lo mismo que esa máquina hacía con su punto flotante, con cientos de instrucciones en vuelo en lugar de un puñado.

> **En la práctica.** **El rendimiento de tu código depende de sus dependencias, no solo de cuántas instrucciones tiene.** Un bucle que acumula en una sola variable avanza al ritmo de la latencia de la suma, por ancho que sea el procesador; con dos o cuatro acumuladores, las cadenas avanzan en paralelo. Las bibliotecas numéricas (NumPy, BLAS, que son las *Basic Linear Algebra Subprograms* o subrutinas básicas de álgebra lineal, y los núcleos de las redes neuronales) están escritas así, y los compiladores lo hacen solos con enteros y con `-ffast-math` en punto flotante. Las herramientas de perfilado, como `perf` en Linux o VTune de Intel, leen los contadores del procesador y dicen el IPC real de un programa; en un núcleo de seis casillas, un IPC de 1 indica que algo, casi siempre la memoria o los saltos, deja la mayor parte vacía.

## La idea clave

Un procesador superescalar emite varias instrucciones por ciclo, pero solo puede juntar las que no dependen entre sí. Las **dependencias verdaderas** (leer lo que otra escribió) son del cálculo y fijan el **camino crítico**, el piso de cualquier máquina: 8 ciclos para las 33 instrucciones del programa de la lista. Las **falsas** (WAR y WAW) vienen de reutilizar nombres, y el **renombrado de registros** las elimina dando a cada resultado un registro físico nuevo. El **algoritmo de Tomasulo** despacha cada instrucción en cuanto llegan sus operandos por el bus común, y el **búfer de reordenamiento** confirma los resultados en el orden del programa, lo que permite **especular** más allá de los saltos y deshacer si la predicción falló. La especulación borra los resultados pero no los tiempos, y eso abrió Spectre y Meltdown. Cuando un hilo no alcanza a llenar las casillas, el **SMT** las comparte con otro. El procesador moderno reordena tu programa por dentro y te devuelve los resultados como si lo hubiera ejecutado en orden.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un procesador superescalar y uno VLIW?**
  Respuesta: En el superescalar, el hardware decide al ejecutar qué instrucciones pueden ir juntas; en la VLIW, el compilador arma los paquetes antes y rellena con `nop` las casillas que no puede llenar. La VLIW tiene hardware más simple y código más grande, y depende de que el compilador acierte cosas que solo se saben al ejecutar.
- **En el par `add a2, a2, t0` (#2) y `lw t0, 0(a0)` (#5), ¿qué dependencia hay y cómo se elimina?**
  Respuesta: Una antidependencia (WAR) por `t0`: #5 escribe un registro que #2 todavía debe leer. Se elimina renombrando: #5 escribe un registro físico nuevo (`p9`) y #2 sigue leyendo el suyo (`p5`).
- **¿Por qué el renombrado no puede eliminar la dependencia entre `lw t0, 0(a0)` (#1) y `add a2, a2, t0` (#2)?**
  Respuesta: Porque es verdadera: el `add` necesita el número que trae la carga. Cambiar nombres no hace que el número exista antes.
- **Si las instrucciones terminan fuera de orden, ¿cómo logra el procesador una excepción precisa?**
  Respuesta: Con el búfer de reordenamiento: los resultados esperan en él y solo la instrucción de la cabeza, ya terminada, se confirma en los registros. Si una falla, las anteriores ya están confirmadas y las posteriores se descartan sin dejar rastro en los registros.
- **En la tabla de la lista de 100, ¿por qué la máquina fuera de orden con predicción perfecta no baja de 103 ciclos con ancho 8?**
  Respuesta: Porque 103 ciclos es el camino crítico: la cadena más larga de dependencias verdaderas. Más casillas no acortan una cadena; solo otro programa (como el desenrollado con dos acumuladores) puede hacerlo.
- **¿Qué deja Spectre como rastro si la especulación se deshace?**
  Respuesta: Una línea de la caché: la lectura especulada trajo a la caché la línea que corresponde al byte secreto, y vaciar el ROB no la saca. El atacante la encuentra midiendo tiempos de lectura.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un predictor de saltos TAGE y por qué casi todos los núcleos de alto rendimiento usan alguna variante de él?
   Pista: busca «TAGE branch predictor Seznec».
2. ¿Qué es la fusión de macro-operaciones (*macro-op fusion*) y qué pares de instrucciones suele fusionar un procesador x86 o RISC-V?
   Pista: busca «macro-op fusion compare and branch».
3. ¿Qué es la predicción de valores (*value prediction*) y en qué se diferencia de la predicción de saltos?
4. ¿Qué hace la instrucción `lfence` de x86 y por qué aparece en las mitigaciones de Spectre?
   Pista: busca «lfence speculation barrier Spectre variant 1».
5. ¿Qué es la caché de micro-operaciones (*µop cache*) de los procesadores x86 y qué problema de la decodificación resuelve?
6. ¿Cómo perdió Itanium frente a x86-64, la extensión de 64 bits de AMD, y qué ideas de su arquitectura EPIC (*Explicitly Parallel Instruction Computing*), como la predicación y las cargas especulativas, adoptaron después otros procesadores?
   Pista: busca «Itanium AMD64 EPIC predication speculative loads».

## Para saber más

### Para saber más

- [An Efficient Algorithm for Exploiting Multiple Arithmetic Units](https://www.cs.virginia.edu/~evans/greatworks/tomasulo.pdf) · el artículo de Robert Tomasulo de 1967, en inglés
- [Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf) · el artículo original de Spectre, de Kocher y otros, en inglés
- [The microarchitecture of Intel, AMD and VIA CPUs, de Agner Fog](https://www.agner.org/optimize/microarchitecture.pdf) · el manual público más detallado sobre cómo emiten, renombran y reordenan los núcleos x86, en inglés
- [Documentación de BOOM](https://docs.boom-core.org/en/latest/) · el núcleo RISC-V fuera de orden de Berkeley, con su renombrado, su ROB y su predictor explicados, en inglés
- [Spectre side channels en la documentación del núcleo Linux](https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/spectre.html) · las variantes y las mitigaciones que aplica Linux, en inglés
