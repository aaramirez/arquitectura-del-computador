---
titulo: "Segmentación: el *pipeline*"
curso: "Arquitectura del computador"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Segmentación: el *pipeline*

*El procesador de un ciclo del capítulo 8 ejecuta el programa de la lista en 26,4 ns porque cada instrucción espera a la anterior. Este capítulo lo convierte en una línea de montaje de cinco etapas, de la búsqueda de la instrucción a la escritura del resultado, con un reloj cuatro veces más rápido. Mide con un simulador cuánto se pierde por los riesgos de datos y de control, y cuánto recuperan el adelantamiento y la predicción de saltos: de 59 a 46 ciclos para las mismas 33 instrucciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## La lavandería como analogía: lavar, secar y doblar a la vez

El computador del curso terminó el [capítulo 8](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html) como un procesador de un ciclo: ejecuta cada instrucción completa, de la búsqueda a la escritura, en un ciclo de 800 ps. Durante ese ciclo la memoria de instrucciones trabaja al principio y después descansa; la ALU (*Arithmetic Logic Unit*, unidad aritmético-lógica) espera a que lleguen los registros, y la memoria de datos espera a la ALU. Cada pieza trabaja una fracción del tiempo.

> **Imagínalo así.** Tienes cuatro cargas de ropa, y cada una pasa por la lavadora (media hora), la secadora (media hora) y la mesa de doblar (media hora). Si esperas a doblar una carga para meter la siguiente a la lavadora, las cuatro tardan 6 horas. Pero apenas la primera pasa a la secadora, la lavadora queda libre: mete ahí la segunda. Con las tres máquinas ocupadas a la vez, las cuatro cargas terminan en 3 horas. Ninguna carga se lavó más rápido; lo que cambió es cuántas cargas salen por hora.

*Diagrama: **La lavandería en serie y segmentada.** Cuatro cargas, A, B, C y D, cada una con tres etapas de media hora: lavar (azul), secar (naranja) y doblar (verde). Arriba, en serie, cada carga empieza cuando la anterior terminó: 6 horas. Abajo, segmentada, cada carga empieza media hora después de la anterior, y desde la tercera media hora las tres máquinas trabajan a la vez: 3 horas. El recuadro recuerda la idea central: cada carga tarda lo mismo, 1,5 horas, pero sale una cada media hora.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-diagrama-1))

Esa técnica se llama **segmentación** o, con la palabra que usa todo el mundo, ***pipeline*** (tubería, línea de montaje): partir un trabajo en **etapas** (*stages*) y procesar varios trabajos a la vez, cada uno en una etapa distinta. Hay que separar dos medidas. La **latencia** (*latency*) es cuánto tarda un trabajo de principio a fin, y no mejora: cada carga sigue tardando hora y media. La **productividad** o **rendimiento** (*throughput*) es cuántos trabajos terminan por unidad de tiempo, y esa sí mejora: con muchas cargas, una cada media hora, el triple que en serie.

El triple es el máximo, porque hay tres etapas, y solo se alcanza si las etapas duran lo mismo. Si la secadora tardara una hora, todo el mundo esperaría a la secadora. La ganancia ideal de un *pipeline* de $k$ etapas equilibradas es $k$.

## Las cinco etapas del *pipeline* clásico

El ciclo de instrucción del capítulo 8 ya venía partido en cinco pasos. El *pipeline* clásico de RISC (*Reduced Instruction Set Computer*, computador de conjunto de instrucciones reducido), el de los procesadores MIPS y Berkeley RISC de los años ochenta, convierte cada paso en una etapa con su propio ciclo de reloj:

| Etapa | Qué hace | Pieza principal | Tiempo |
|---|---|---|---|
| **IF** (*instruction fetch*, búsqueda) | buscar la instrucción en la dirección del PC (*program counter*, contador de programa) y calcular PC + 4 | memoria de instrucciones | 200 ps |
| **ID** (*instruction decode*, decodificación) | decodificar y leer los registros | unidad de control y banco de registros | 100 ps |
| **EX** (*execute*, ejecución) | operar o calcular una dirección | ALU | 200 ps |
| **MEM** (*memory access*, acceso a memoria) | leer o escribir un dato | memoria de datos | 200 ps |
| **WB** (*write back*, escritura del resultado) | escribir el resultado en un registro | banco de registros | 100 ps |

Para que cinco instrucciones convivan en la misma ruta de datos, cada una tiene que llevar consigo lo que necesita. Entre etapa y etapa se agrega un **registro de segmentación** (*pipeline register*): IF/ID, ID/EX, EX/MEM y MEM/WB. Al final de cada ciclo, cada registro guarda lo que salió de su etapa (la instrucción, los valores leídos, el resultado de la ALU y también las **señales de control**) y lo entrega a la etapa siguiente en el ciclo que viene. Así, la unidad de control decodifica una sola vez, en ID, y las señales viajan con su instrucción hasta WB.

*Diagrama: **La ruta de datos segmentada.** Las cinco etapas en columnas, cada una con su color, separadas por los cuatro registros de segmentación (barras moradas). IF tiene el PC, PC + 4 y la memoria de instrucciones; ID, la unidad de control, el banco de registros y el generador de inmediatos; EX, la ALU y el sumador del salto; MEM, la memoria de datos; WB, el multiplexor de resultado, que devuelve el dato al banco por la línea rosa de abajo. Las flechas naranjas a trazos son el adelantamiento, desde EX/MEM y MEM/WB hacia la ALU. Arriba, la unidad de detección de riesgos puede congelar el PC y el registro IF/ID e insertar una burbuja; desde EX, un salto mal predicho anula lo que se buscó detrás.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-diagrama-2))

El reloj tiene que alcanzar para la etapa más lenta: **200 ps**, cuatro veces menos que los 800 ps del procesador de un ciclo. Las etapas ID y WB solo necesitan 100 ps y desperdician la otra mitad, por eso la ganancia ideal es 4 y no 5. En un chip real, además, cada registro de segmentación agrega un pequeño retardo propio; Patterson y Hennessy lo ignoran en este ejemplo y el curso también.

Con el *pipeline* lleno, en cada ciclo entra una instrucción y sale otra: el CPI (*cycles per instruction*, ciclos por instrucción) ideal sigue siendo 1, pero ahora con ciclos de 200 ps. Llenarlo cuesta: la primera instrucción termina en el ciclo 5, y desde ahí sale una por ciclo. El programa de la lista, sin ningún tropiezo, tardaría $33 + 4 = 37$ ciclos, **7,4 ns**, frente a los 26,4 ns del capítulo 8: 3,57 veces más rápido.

## Riesgos estructurales, de datos y de control

«Sin ningún tropiezo» es mucho suponer. Hay situaciones en que la instrucción siguiente no puede entrar a su etapa en el ciclo que le toca. Se llaman **riesgos** (*hazards*), y son de tres clases.

**Riesgos estructurales** (*structural hazards*): dos instrucciones necesitan la misma pieza en el mismo ciclo. Si el computador del curso tuviera una sola memoria, la `lw` que está en MEM y la instrucción que está en IF querrían usarla a la vez. Por eso la ruta segmentada mantiene dos memorias, como el procesador de un ciclo; en los chips reales son dos **cachés** (*caches*), memorias pequeñas y rápidas junto al procesador que guardan copias de lo más usado, una de instrucciones y otra de datos ([capítulo 12](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html)). El banco de registros también se comparte: WB escribe y ID lee en el mismo ciclo. Se resuelve con un truco de reloj: **se escribe en la primera mitad del ciclo y se lee en la segunda**, así que una instrucción en ID ve lo que escribe la que está en WB.

**Riesgos de datos** (*data hazards*): una instrucción necesita un resultado que la anterior todavía no escribió. En el programa de la lista:

```
lw   t0, 0(a0)      # t0 llega de la memoria en MEM, y se escribe en WB
add  a2, a2, t0     # necesita t0 en EX, un ciclo después de que lw entró a EX
```

La `lw` escribe `t0` en el ciclo 5 de su vida (WB), pero la `add`, que va un ciclo detrás, lo lee en su ciclo 2 (ID). Si nadie hace nada, `add` suma un `t0` viejo. Es una **dependencia verdadera** (*true dependence*): leer después de escribir (*read after write*, RAW).

**Riesgos de control** (*control hazards*): el procesador busca una instrucción por ciclo, pero no sabe cuál es la siguiente hasta resolver un salto. En el computador del curso, `beq` compara en EX, y `j bucle` calcula su destino con el sumador del salto, también en EX. Para cuando el salto se resuelve, IF ya buscó dos instrucciones más.

La salida más simple para cualquier riesgo es esperar: detener las instrucciones de atrás hasta que el problema pase. Una **detención** (*stall*) deja una etapa vacía que avanza por el *pipeline* como un hueco en la línea de montaje: una **burbuja** (*bubble*). Cada burbuja es un ciclo en que no termina ninguna instrucción. Las dos secciones siguientes muestran cómo se reducen.

## Adelantamiento (*forwarding*) y burbujas

Sin ayuda, la `add` tiene que esperar en ID hasta que la `lw` llegue a WB y escriba `t0`. Son dos ciclos de detención, **dos burbujas**, por cada carga seguida de su uso. Y no solo pasa con cargas: una suma cuyo resultado usa la instrucción siguiente también obliga a esperar dos ciclos, y una que lo usa dos instrucciones después, uno.

Pero el dato existe antes de escribirse. El resultado de una suma está listo al final de EX, guardado en el registro EX/MEM; el de una carga, al final de MEM, en MEM/WB. El **adelantamiento** (*forwarding*, también *bypassing*) agrega caminos que llevan esos valores directamente a la entrada de la ALU, sin pasar por el banco de registros. Una **unidad de adelantamiento** (*forwarding unit*) compara, en cada ciclo, los registros que lee la instrucción en EX con los registros de destino de las dos que van delante:

- si la instrucción en MEM va a escribir el registro que EX lee (y no es `x0`), el valor se toma de EX/MEM;
- si no, y la que está en WB lo escribe, se toma de MEM/WB;
- si ninguna, se usa lo que se leyó del banco.

Con eso, una suma seguida de su uso no pierde nada. La carga es la excepción: su dato sale de la memoria al final de MEM, y la `add` lo necesita al principio de su EX, que con el *pipeline* sin detener sería el mismo ciclo. Ningún cable viaja hacia atrás en el tiempo. Hace falta **una burbuja**, y la pone una **unidad de detección de riesgos** (*hazard detection unit*) en ID con una regla corta: si la instrucción en EX es una carga y su registro de destino es `rs1` o `rs2` de la instrucción en ID, detener un ciclo. Detener quiere decir congelar el PC y el registro IF/ID, para que las instrucciones de atrás repitan su etapa, y poner ceros en las señales de control de ID/EX, para que lo que entra a EX no haga nada.

*Diagrama: **El riesgo de carga y uso, ciclo a ciclo.** Cinco participantes: la `lw`, la unidad de detección de riesgos, la `add`, la unidad de adelantamiento y el banco de registros; a la derecha, los ciclos 5, 6 y 7 de la primera vuelta. En el ciclo 5, ① la `add`, en ID, lee `t0`, y ② la `lw`, en EX, avisa que escribirá `t0` y que es una carga: ③ la unidad de detección congela el PC y el registro IF/ID y manda una burbuja a EX. En el ciclo 6, ④ la `lw` lee el 3 de la memoria mientras la `add` sigue en ID. En el ciclo 7, ⑤ y ⑥ el adelantamiento lleva el 3 desde MEM/WB a la ALU, ⑦ la `add` calcula 0 + 3, y ⑧ la `lw` escribe `t0`, tarde para la lectura de ID pero a tiempo para nadie más.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-diagrama-3))

En el programa de la lista hay exactamente una dependencia que obliga a esperar: cada `lw t0` seguida de `add a2, a2, t0`. Las demás quedan lejos. La `addi a1, a1, -1` que alimenta al `beq` de la vuelta siguiente, por ejemplo, va separada por el `j` y por las dos instrucciones que se anulan detrás de él. Con 5 vueltas, el programa pierde **10 burbujas de datos sin adelantamiento** y **5 con adelantamiento**.

*Diagrama: **El programa de la lista en el *pipeline*: la primera vuelta.** Con adelantamiento y saltos que se predicen no tomados. Cada fila es una instrucción y cada columna un ciclo, del 1 al 16, y cada casilla dice en qué etapa está. La `add` se queda dos ciclos en ID (borde punteado), una burbuja (○) pasa por EX en el ciclo 6 y la flecha naranja lleva `t0` desde MEM/WB hasta la ALU en el ciclo 7. El `j bucle` se resuelve en EX en el ciclo 10: las instrucciones de `0x1C` y `0x20`, buscadas detrás de él, se anulan (casillas tachadas), y el `beq` de la segunda vuelta recién entra en el ciclo 11.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-diagrama-4))

> **Laboratorio interactivo: Diagrama del *pipeline*: ejecuta el programa de la lista y mira las burbujas aparecer; activa el adelantamiento y mira cuántas desaparecen**
>
> Pulsa «Ciclo» y mira las cinco etapas: qué instrucción hay en cada una, cuándo aparece una burbuja en EX y cuándo se anulan instrucciones. La lectura de abajo explica qué pasa en cada ciclo. Con el adelantamiento apagado, cuenta las burbujas de datos; después actívalo: ¿cuántas desaparecen y cuál queda? Cambia la política de saltos y el largo de la lista, y fíjate en qué pasa con el predictor de 2 bits si apagas el adelantamiento: ¿por qué aparecen burbujas de datos nuevas?
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-lab-1

El adelantamiento no es la única forma de quitar una burbuja. El compilador puede **reordenar** las instrucciones para separar la carga de su uso, sin cambiar lo que calcula el programa. Si `addi a0, a0, 4` se pone entre `lw` y `add`, la `add` llega a EX dos ciclos después de la carga y el dato ya está en MEM/WB: el programa de la lista pasa de 54 a **49 ciclos** con adelantamiento. Esa técnica, la **planificación de instrucciones** (*instruction scheduling*), es tarea del compilador; se estudia en [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

### Práctica (en el navegador): Mira al compilador separar la carga de su uso

Vas a compilar la suma de un arreglo para RISC-V con dos niveles de optimización y a buscar en el ciclo la carga y la suma que la usa. Es la misma función de la práctica del [capítulo 6](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html).

1. Abre [Compiler Explorer](https://godbolt.org), elige el lenguaje C y pega:

```
int suma(int *lista, int n) {
    int total = 0;
    for (int i = 0; i < n; i++)
        total += lista[i];
    return total;
}
```

2. Elige el compilador «RISC-V (32-bits) gcc» y escribe `-O1` en el campo de opciones.
3. Con «Add new» y «Compiler», abre un segundo panel con el mismo compilador y `-O2`.
4. En cada panel, busca el ciclo (la etiqueta `.L3` a la que vuelve el `bne`) y mira qué instrucción va justo después del `lw`.

**Qué observar:** con `-O1`, el `lw a4,0(a5)` va seguido de `add a0,a0,a4`, que usa `a4` de inmediato: en el *pipeline* del curso, una burbuja por vuelta. Con `-O2`, el compilador pone `addi a5,a5,4` entre los dos, y la burbuja desaparece aunque el procesador no tenga nada distinto. En los dos niveles el ciclo tiene 4 instrucciones y un solo salto, el `bne` del final, en lugar del `beq` y el `j` del curso. La versión del compilador puede cambiar los nombres de los registros o de las etiquetas.

## Saltos: predicción estática, dinámica y el búfer de destinos

El riesgo de control no se arregla con un cable: la información de hacia dónde va el programa simplemente no existe hasta que el salto se resuelve. Hay tres respuestas, de la más simple a la más inteligente.

**Parar.** Cada vez que ID decodifica un salto, IF deja de buscar hasta que el salto se resuelva en EX. Cuesta dos ciclos por salto, se tome o no. El programa de la lista tiene 11 saltos (6 `beq` y 5 `j`): 22 ciclos perdidos.

**Predecir.** En lugar de esperar, el procesador apuesta y sigue buscando. Si acierta, no pierde nada; si falla, **anula** (*flush*) las instrucciones que buscó por el camino equivocado antes de que cambien algún registro o la memoria, y busca en el destino correcto. La anulación es posible porque las instrucciones de atrás todavía no llegaron a MEM ni a WB, las únicas etapas que cambian el estado. Eso incluye el `ebreak` de `0x1C`, que se busca detrás de cada `j bucle` y se anula antes de detener nada, y lo que haya en `0x20`, fuera del programa.

La apuesta más barata es la **predicción estática** (*static prediction*), que no mira la historia: «nunca salta» (*predict not taken*), que es la que usa el computador del curso, o «siempre salta». Una variante astuta es «salta si va hacia atrás»: los saltos hacia atrás suelen cerrar un ciclo y casi siempre se toman. Con «nunca salta», en el programa de la lista aciertan los 5 `beq` que no saltan y fallan el último `beq` y los 5 `j`: **6 fallos × 2 ciclos = 12 ciclos perdidos**.

**Predecir con memoria.** La **predicción dinámica** (*dynamic prediction*) aprende de lo que hizo cada salto antes. Una **tabla de historia de saltos** (*branch history table*, BHT), indexada con los bits bajos del PC, guarda para cada salto un predictor. El más simple es de **1 bit**: repite lo último que pasó. Falla dos veces por cada salida de un ciclo, una al salir y otra al volver a entrar. El de **2 bits**, que James Smith estudió en 1981, es un contador que satura entre 0 y 3: los valores 2 y 3 predicen «tomado» y cada salto lo mueve un paso. Hacen falta dos fallos seguidos para cambiar de opinión, así que una salida aislada del ciclo no lo confunde.

Predecir «tomado» tiene un problema extra: en IF todavía no se sabe adónde saltar, porque el destino se calcula en EX. El **búfer de destinos de saltos** (*branch target buffer*, BTB), que describieron Johnny Lee y Alan Jay Smith en 1984, es una pequeña tabla que se consulta en IF con el PC, al mismo tiempo que la memoria de instrucciones. Si el PC está en la tabla y el contador dice «tomado», el próximo PC es el destino guardado, sin esperar a decodificar nada.

*Diagrama: **El predictor de 2 bits y el búfer de destinos.** Arriba, los cuatro estados del contador: 11 y 10 predicen «tomado» (azul), 01 y 00 predicen «no tomado» (naranja). Cada salto tomado (T) mueve el estado un paso a la izquierda y cada no tomado (N), uno a la derecha; en los extremos se queda. Abajo, el BTB del programa de la lista: el PC `0x18` del `j bucle` está en la tabla con destino `0x04` y contador 11, así que IF salta sin esperar; el `beq` de `0x04` no tiene entrada, porque solo salta al final, y se predice «no tomado». Con este BTB se pierden 4 ciclos de control en lugar de 12.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-diagrama-6))

*Diagrama: **Un salto predicho, de IF a EX.** Cuatro participantes: la etapa IF, el BTB, la etapa ID y la etapa EX; a la derecha, las fases. Se lee de arriba abajo, con el `j bucle` de `0x18` en una vuelta en que ya está en la tabla. ① IF consulta el BTB con el PC `0x18` y ② la tabla responde «tomado, destino `0x04`», así que ③ IF busca `0x04` en el ciclo siguiente, sin esperar. ④ y ⑤ El salto avanza a ID y a EX mientras IF sigue buscando por el camino predicho. ⑥ En EX se calcula el destino real y se compara con el predicho. Si coinciden, ⑦ el contador se refuerza y no se pierde ningún ciclo. Si no, ⑧ EX anula las dos instrucciones que están en IF e ID y busca en el destino correcto, y ⑨ corrige el contador o crea la entrada: 2 ciclos perdidos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-diagrama-7))

Con el predictor de 2 bits y el BTB, el programa de la lista falla solo dos veces: el primer `j`, que todavía no está en la tabla, y el último `beq`, el que sale del ciclo. Son **4 ciclos de control** en lugar de 12.

> **Laboratorio interactivo: Predictor de saltos: elige un predictor de 1 o 2 bits y mira su tasa de aciertos en un ciclo `for` y en datos al azar**
>
> Elige el `beq` del programa de la lista, corriendo diez veces con listas de cinco números, y compara los cuatro predictores en la tabla de abajo. ¿Por qué el de 1 bit acierta menos que «siempre no tomado»? Cambia a «un for con el salto al final» y mira qué estático gana. Después prueba los datos al azar: ¿algún predictor pasa del 50 %? Avanza salto a salto para ver moverse el estado del contador.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-lab-2

Los números del laboratorio, con el `beq` de la lista corriendo diez veces (60 ejecuciones del salto), son instructivos. «Siempre no tomado» acierta 50 de 60, el 83,3 %. El de 2 bits, lo mismo: aprende que el `beq` casi nunca salta y solo falla la salida. El de 1 bit acierta 41, el **68,3 %**: después de cada salida queda convencido de que el salto se toma y falla también la primera vuelta de la lista siguiente. Con un `for` que tiene el salto al final, que vuelve cuatro veces y sale una, «siempre tomado» acierta el 80 %, el de 2 bits el 78 % y el de 1 bit el 60 %. Y con datos al azar ningún predictor se aleja del 50 % más que por suerte: no hay patrón que aprender.

Los procesadores actuales usan predictores mucho más elaborados, que combinan la historia de cada salto con la de los últimos cientos de saltos del programa: la familia TAGE (*TAgged GEometric history length*, historias de largo geométrico con etiquetas), de André Seznec y Pierre Michaud (2006), y los basados en **perceptrones** (*perceptrons*), una forma muy simple de red neuronal, que propusieron Daniel Jiménez y Calvin Lin en 2001 y que AMD presentó en 2016 en sus núcleos Zen. Los necesitan porque sus *pipelines* son mucho más largos que el del curso.

## Cuánto se gana de verdad: CPI con riesgos

Cada burbuja suma un ciclo. El CPI real de un *pipeline* es el ideal, 1, más los ciclos perdidos por instrucción:

$$
\text{CPI} = 1 + \frac{\text{burbujas de datos} + \text{ciclos perdidos en saltos}}{\text{instrucciones}}
$$

Para el programa de la lista con adelantamiento y «nunca salta»: $1 + (5 + 12) / 33 = 1{,}52$. Si se cuentan además los 4 ciclos de llenado, que pesan mucho en un programa tan corto, el total es $33 + 4 + 5 + 12 = 54$ ciclos y el CPI medido, $54 / 33 = 1{,}64$. En un programa largo el llenado se diluye: cada vuelta del ciclo cuesta 6 instrucciones, 1 burbuja y 2 ciclos del `j`, 9 ciclos, y el CPI tiende a $9 / 6 = 1{,}5$.

*Diagrama: **Cuánto se gana de verdad.** El tiempo total del programa de la lista en cinco versiones del computador del curso. Arriba, el procesador de un ciclo: 33 ciclos de 800 ps, 26,4 ns. Debajo, cuatro barras con ciclos de 200 ps, partidas en los 37 ciclos ideales (azul), las burbujas de datos (naranja) y los ciclos perdidos en saltos (rosa): sin adelantamiento, 59 ciclos y 11,8 ns, 2,24 veces más rápido; con adelantamiento, 54 ciclos y 10,8 ns, 2,44 veces; con adelantamiento y predictor de 2 bits con BTB, 46 ciclos y 9,2 ns, 2,87 veces; sin ningún riesgo, 37 ciclos y 7,4 ns, 3,57 veces.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html#09-diagrama-5))

Las cifras, todas para las mismas 33 instrucciones y calculadas con el simulador del laboratorio:

| Versión | Ciclos | Burbujas de datos | Ciclos en saltos | CPI | Tiempo | Frente a un ciclo |
|---|---|---|---|---|---|---|
| Un ciclo (800 ps) | 33 | — | — | 1 | 26,4 ns | 1× |
| Sin adelantamiento, «nunca salta» | 59 | 10 | 12 | 1,79 | 11,8 ns | 2,24× |
| Con adelantamiento, «nunca salta» | 54 | 5 | 12 | 1,64 | 10,8 ns | 2,44× |
| Con adelantamiento, parar en cada salto | 64 | 5 | 22 | 1,94 | 12,8 ns | 2,06× |
| Con adelantamiento, 2 bits y BTB | 46 | 5 | 4 | 1,39 | 9,2 ns | 2,87× |
| Sin riesgos (ideal) | 37 | 0 | 0 | 1,12 | 7,4 ns | 3,57× |

La ecuación de hierro del capítulo 8 lo explica todo. El número de instrucciones no cambió. El tiempo de ciclo bajó a la cuarta parte. El CPI subió de 1 a 1,64, y esa subida se comió casi un tercio de la ganancia. En este programa, una de cada tres instrucciones es un salto (11 de 33) y solo 5 son cargas: por eso los saltos pesan más que las cargas, y por eso aquí la predicción vale más que el adelantamiento.

¿Y si se agregan más etapas? Partir la ruta en 10 o 20 etapas acorta el ciclo, pero un salto mal predicho anula más instrucciones, porque se resuelve más tarde. El Pentium 4 de Intel llevó la idea al extremo: 20 etapas en 2000 y 31 en su versión Prescott de 2004, con frecuencias altísimas y un gran consumo. Los núcleos actuales se quedaron en unas 15 a 20: según las mediciones de Agner Fog, un salto mal predicho cuesta entre 15 y 20 ciclos en los Intel Skylake y entre 15 y 25 en los AMD Zen 5. Con esa penalización, cada punto de acierto del predictor se nota.

## El computador del curso se segmenta

El computador del curso ya es un procesador RV32I segmentado en cinco etapas: IF, ID, EX, MEM y WB, con registros de segmentación entre ellas, adelantamiento desde EX/MEM y MEM/WB, una unidad de detección de riesgos para las cargas y saltos que se predicen no tomados y se resuelven en EX. Ejecuta el programa de la lista en **54 ciclos de 200 ps, 10,8 ns**: 2,44 veces más rápido que el procesador de un ciclo, sin cambiar una sola instrucción del programa. Con un predictor de 2 bits y un BTB baja a 46 ciclos, 9,2 ns.

Esas cifras descansan en el supuesto que vienen arrastrando los capítulos 8 a 10: que la memoria responde en un ciclo. El [capítulo 11](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html) lo desmiente, y el [capítulo 12](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html) recalcula el tiempo del programa con una memoria lenta y una caché. Y el *pipeline* del curso termina, en el mejor caso, una instrucción por ciclo; el [capítulo 10](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html) rompe ese techo emitiendo varias a la vez.

### Práctica (en el navegador): El mismo programa en un *pipeline* real, con y sin adelantamiento

Vas a ejecutar el programa de la lista en QtRvSim, el simulador RISC-V de la práctica del [capítulo 8](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html), ahora con la ruta segmentada, y a comparar sus contadores de ciclos y de detenciones.

1. Abre [QtRvSim en línea](https://comparch.edu.cvut.cz/qtrvsim/app/). En la ventana inicial, ve a la página *Core ISA and Hazards*: marca *Pipelined* y, en *Hazard unit*, elige *Stall when hazard is detected* (detener, sin adelantamiento). Pulsa *Start empty*.
2. Crea un archivo de código nuevo (*File*, *New source*), pega el programa de la práctica del capítulo 8 y compílalo con *Compile Source*.
3. Pulsa *Run* hasta que se detenga en el `ebreak` y anota los contadores *Cycles* y *Stalls* de la vista del núcleo.
4. Abre una simulación nueva (*File*, *New simulation*), elige ahora *Stall or forward when hazard is detected* (detener o adelantar) y repite los pasos 2 y 3.

**Qué observar:** con adelantamiento, *Stalls* y *Cycles* bajan, porque solo las cargas seguidas de su uso siguen deteniendo el *pipeline*. Avanzando de a un paso (*Step*) se ve la detención después de cada `lw` y las instrucciones que se descartan detrás de cada `j`. Los totales no coinciden exactamente con los de este capítulo: el simulador tiene 3 instrucciones más de preámbulo y sus propias decisiones sobre dónde resuelve los saltos, pero la diferencia entre las dos configuraciones cuenta la misma historia.

> **Un caso real.** En enero de 2018 se publicaron Spectre y Meltdown, dos familias de ataques que aprovechan exactamente lo que este capítulo presenta como una ventaja: el procesador busca y ejecuta instrucciones por el camino que predice antes de saber si es el correcto, y aunque las anula después, deja rastros en la caché que un atacante puede medir. Spectre, en particular, entrena al predictor de saltos para que la víctima ejecute especulativamente un código que nunca debió correr. El *pipeline* del curso no da ese flanco por una razón simple: anula las instrucciones antes de que lleguen a MEM, así que ninguna carga buscada por el camino equivocado llega a leer la memoria de datos. Los procesadores fuera de orden del [capítulo 10](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html) especulan mucho más lejos, y ahí está el problema.

> **En la práctica.** **Escribir código que se lleva bien con el predictor.** Los equipos que optimizan bibliotecas de alto rendimiento (bases de datos, compresores, motores de juegos) miden con contadores de hardware cuántos saltos se predicen mal, por ejemplo con `perf stat -e branch-misses` en Linux. Cuando un salto depende de datos al azar, como un `if` dentro de un ciclo sobre datos desordenados, a veces conviene reemplazarlo por aritmética sin saltos, o por una instrucción de **movimiento condicional** (*conditional move*), que elige entre dos valores sin cambiar el flujo del programa. El ejemplo clásico es sumar los elementos mayores que un umbral: con los datos ordenados el predictor acierta casi siempre y el ciclo corre varias veces más rápido que con los mismos datos desordenados.

## La idea clave

La **segmentación** parte la ejecución de cada instrucción en cinco **etapas**, IF, ID, EX, MEM y WB, separadas por **registros de segmentación**, y trabaja en cinco instrucciones a la vez. No acorta la **latencia** de una instrucción: aumenta la **productividad**, y con ella deja bajar el ciclo de 800 a 200 ps. Los **riesgos** frenan el flujo: **estructurales** (dos instrucciones quieren la misma pieza), **de datos** (una necesita un resultado que no se escribió) y **de control** (no se sabe cuál es la siguiente). El **adelantamiento** lleva resultados directo a la ALU y deja una sola **burbuja** por cada carga seguida de su uso; la **predicción de saltos** con un contador de 2 bits y un **BTB** evita la mayoría de los ciclos perdidos en saltos. El programa de la lista pasa de 26,4 ns en un ciclo a 10,8 ns segmentado y a 9,2 ns con predicción. Segmentar no acelera una instrucción: acelera el flujo de instrucciones, siempre que los riesgos no lo detengan.

## Pruébate

### Pruébate

- **¿Por qué la ganancia ideal del *pipeline* del curso es 4 y no 5, si tiene cinco etapas?**
  Respuesta: Porque las etapas no están equilibradas: el reloj lo fija la más lenta, 200 ps, y las etapas ID y WB solo necesitan 100. El ciclo baja de 800 a 200 ps, no a 160.
- **¿Qué instrucción del programa de la lista provoca la única burbuja de datos que queda con adelantamiento, y por qué el adelantamiento no la evita?**
  Respuesta: La `add a2, a2, t0` después de `lw t0, 0(a0)`. El dato de la carga sale de la memoria al final de MEM, y la `add` lo necesitaría al principio de su EX en ese mismo ciclo: hay que esperar uno.
- **Sin adelantamiento, ¿por qué la `addi a1, a1, -1` no detiene al `beq` de la vuelta siguiente con la política «nunca salta», y sí con el BTB?**
  Respuesta: Con «nunca salta», el `j` se resuelve en EX y anula dos instrucciones, así que el `beq` llega cuatro posiciones detrás de la `addi`, cuando `a1` ya se escribió. Con el BTB el `j` no anula nada, el `beq` queda dos posiciones detrás y tiene que esperar un ciclo: por eso esa configuración tiene 14 burbujas de datos en lugar de 10.
- **Con adelantamiento y «nunca salta», ¿cuántos ciclos tarda el programa con una lista de 8 números?**
  Respuesta: $6 \times 8 + 3 = 51$ instrucciones, más 4 de llenado, 8 burbujas de carga y 9 saltos tomados × 2 = 18: $51 + 4 + 8 + 18 = 81$ ciclos.
- **¿Por qué un predictor de 1 bit falla dos veces por cada ciclo `for` que termina, y uno de 2 bits solo una?**
  Respuesta: El de 1 bit cambia de opinión con un solo resultado: falla al salir del ciclo y, como queda recordando «salir», falla otra vez al entrar al ciclo siguiente. El de 2 bits necesita dos fallos seguidos para cambiar de predicción, así que la salida lo mueve de 11 a 10 y sigue prediciendo «tomado».
- **¿Por qué se pueden anular las instrucciones buscadas por el camino equivocado sin dejar rastro en el *pipeline* del curso?**
  Respuesta: Porque se resuelve el salto en EX, cuando esas instrucciones están en IF e ID, y ninguna de esas etapas cambia registros ni memoria: solo MEM y WB lo hacen.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué era la ranura de retardo de salto (*branch delay slot*) de MIPS y por qué RISC-V decidió no tenerla?
   Pista: busca «MIPS branch delay slot» y la sección de diseño del manual de RISC-V.
2. ¿Qué es la pila de direcciones de retorno (*return address stack*) y por qué predice mejor los `ret` que un BTB?
3. ¿Qué es el predictor gshare de Scott McFarling (1993) y qué gana al mezclar la historia global con el PC?
   Pista: busca «McFarling combining branch predictors 1993».
4. ¿Qué es el riesgo de escribir después de leer (*write after read*, WAR) y por qué no ocurre en el *pipeline* en orden de cinco etapas?
5. ¿Cuántas etapas conviene tener, si cada registro de segmentación agrega su propio retardo y cada etapa más encarece los saltos mal predichos? ¿Qué profundidad óptima calcularon Hartstein y Puzak en 2002?
   Pista: busca «Hartstein Puzak optimum pipeline depth».

## Para saber más

### Para saber más

- [Branch prediction, de Dan Luu](https://danluu.com/branch-prediction/) · una explicación de los predictores de saltos, del de 1 bit a los actuales, con su costo en un pipeline, en inglés
- [Classic RISC pipeline](https://en.wikipedia.org/wiki/Classic_RISC_pipeline) · el pipeline de cinco etapas de MIPS, sus riesgos y sus soluciones, en Wikipedia en inglés
- [The microarchitecture of Intel, AMD and VIA CPUs, de Agner Fog](https://www.agner.org/optimize/microarchitecture.pdf) · mediciones del pipeline y de la predicción de saltos de procesadores reales, en inglés
- [CS 61C de Berkeley](https://inst.eecs.berkeley.edu/~cs61c/fa24/) · el curso que enseña la ruta de datos y el pipeline de RISC-V, con apuntes y videos, en inglés
