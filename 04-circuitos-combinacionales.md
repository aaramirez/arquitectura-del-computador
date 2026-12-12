---
titulo: "Circuitos combinacionales: sumar y elegir"
curso: "Arquitectura del computador"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Circuitos combinacionales: sumar y elegir

*Con las compuertas del capítulo 3 se pueden armar circuitos que eligen entre varias señales, que encienden una sola línea entre muchas y que suman. Este capítulo construye un sumador de 8 bits, mide cuánto tarda el acarreo en cruzarlo, lo acelera con más compuertas y termina con la ALU del computador del curso: un solo circuito que suma, resta, compara y hace AND, OR y NOR según cuatro cables de control.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Circuitos sin memoria: la salida depende solo de la entrada

El capítulo 3 terminó con una compuerta NAND y la promesa de que con ella se arma todo. Este capítulo cumple la primera parte de esa promesa: con compuertas se construye el circuito que hace las cuentas del procesador.

> **Imagínalo así.** Piensa en una tabla de multiplicar pegada en la pared. Le preguntas «7 por 8» y responde 56; mañana, la misma pregunta, la misma respuesta. No recuerda qué le preguntaste antes ni le importa: la respuesta depende solo de la pregunta de ahora. Una calculadora de bolsillo, en cambio, guarda el número de la pantalla y lo usa en la operación siguiente: tiene memoria.

Un **circuito combinacional** (*combinational circuit*) es como la tabla de la pared: su salida depende solo de los valores de sus entradas en este momento, y está hecho de compuertas conectadas sin ningún lazo que devuelva una salida hacia atrás. Cualquier circuito así se describe por completo con una tabla de verdad, y cualquier tabla de verdad se puede construir como circuito combinacional, como mostró el capítulo 3 con las formas canónicas.

Lo único que tiene de «tiempo» un circuito combinacional es el **retardo de propagación** (*propagation delay*): cuando cambia una entrada, la salida tarda un poco en asentarse, lo que tardan las señales en atravesar la cadena más larga de compuertas, el **camino crítico** (*critical path*). Mientras tanto, la salida puede mostrar valores intermedios sin sentido. En este capítulo se mide en **retardos de compuerta**: si cada compuerta tarda lo mismo, un camino de 16 compuertas tarda 16 retardos. Es un modelo simple, pero ordena bien los diseños de más lento a más rápido.

Los circuitos que **sí** tienen memoria, los secuenciales, son el tema del capítulo 5. Un procesador combina los dos: circuitos combinacionales que calculan y registros que guardan los resultados entre un paso y el siguiente.

## Multiplexor y decodificador: elegir y direccionar

Dos circuitos combinacionales aparecen en todas partes dentro de un procesador, aunque no hagan ninguna cuenta.

El **multiplexor** (*multiplexer*, abreviado **MUX**) elige. Tiene varias entradas de datos, una salida y unas **líneas de selección** (*select lines*) que dicen cuál de las entradas pasa a la salida. Es el cambiavía de un tren: la vía por donde llega el tren a la estación depende de la posición de la aguja. El más simple, de 2 a 1, tiene las entradas $a$ y $b$ y una línea $s$:

$$
y = s'a + sb.
$$

Con $s = 0$ la salida es $a$; con $s = 1$, es $b$. Por dentro son un inversor, dos AND y una OR. Con dos líneas de selección se eligen 4 entradas; con $k$ líneas, $2^k$. En el procesador, un multiplexor decide si el siguiente valor del contador de programa es «la instrucción de al lado» o «el destino de un salto», y si el segundo operando de la suma viene de un registro o de la propia instrucción.

El **decodificador** (*decoder*) direcciona. Recibe un número de $n$ bits y enciende exactamente una de sus $2^n$ salidas, la que tiene ese número. Es el tablero del ascensor visto al revés: el número del piso enciende una sola luz. Un decodificador de 2 a 4 recibe $x_1 x_0$ y tiene las salidas $y_0$ a $y_3$; cada salida es una AND de las entradas, negadas o no: $y_2 = x_1 x_0'$. En el capítulo 5, un decodificador elige qué fila de una memoria se lee y en qué registro se escribe un resultado.

*Diagrama: **Multiplexor de 2 a 1 y decodificador de 2 a 4.** A la izquierda, el símbolo del multiplexor (el trapecio) y su circuito: un inversor sobre $s$, dos AND y una OR, que calculan $y = s'a + sb$. A la derecha, el decodificador: $x_1$ y $x_0$ bajan por cuatro rieles, directos y negados, y cada AND toma una combinación. Con $x_1 x_0 = 10$ solo se enciende $y_2$.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-diagrama-1))

Multiplexor y decodificador son, en el fondo, la misma idea: una combinación de bits de control elige una de varias opciones. El multiplexor la usa para dejar pasar un dato; el decodificador, para activar un lugar.

## El medio sumador y el sumador completo

Sumar en binario es igual que sumar en la escuela, columna por columna, de derecha a izquierda, «llevándose uno» cuando la columna se pasa. La diferencia es que en binario una columna se pasa muy pronto: $1 + 1 = 10$, que es «0 y me llevo 1».

El circuito que suma dos bits se llama **medio sumador** (*half adder*). Tiene dos salidas: la **suma** (*sum*) de la columna y el **acarreo** (*carry*) hacia la columna siguiente. Mirando la tabla:

| a | b | acarreo | suma |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

la suma es exactamente la XOR y el acarreo es exactamente la AND: $s = a \oplus b$, $c = ab$. Dos compuertas.

Pero una columna que no es la primera tiene que sumar **tres** bits: los dos de la columna y el acarreo que viene de la derecha. Ese es el **sumador completo** (*full adder*). Se arma con dos ideas que van a ser importantes más adelante:

- **propaga** (*propagate*): $p = a \oplus b$. Si vale 1, la columna deja pasar el acarreo que le llega.
- **genera** (*generate*): $g = a b$. Si vale 1, la columna produce un acarreo por su cuenta, llegue lo que llegue.

Con ellas, la suma es $s = p \oplus c_{in}$ y el acarreo de salida es $c_{out} = g + p\,c_{in}$: «sale un acarreo si la columna lo genera, o si lo propaga y le llegó uno». Son 5 compuertas: dos XOR, dos AND y una OR. Y el acarreo de salida es una vieja conocida: vale 1 cuando al menos dos de los tres bits son 1, es la **función mayoría** del capítulo 3.

*Diagrama: **El medio sumador y el sumador completo.** A la izquierda, el medio sumador: una XOR para la suma y una AND para el acarreo. En el medio, el sumador completo: la primera XOR calcula $p$, la AND de abajo calcula $g$, la segunda XOR da la suma $s = p \oplus c_{in}$ y la OR da $c_{out} = g + p\,c_{in}$. A la derecha, su tabla con las ocho combinaciones y el total en decimal: el acarreo es el bit de las «dos» y la suma, el de las «unidades».* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-diagrama-2))

### Práctica (en el navegador): Un sumador completo en el simulador de Falstad

El simulador de circuitos de Paul Falstad es gratuito y no pide registro. Abre su [sumador completo](https://www.falstad.com/circuit/e-fulladd.html).

1. Identifica las tres entradas a la izquierda y las dos salidas a la derecha.
2. Haz clic en las entradas para recorrer las ocho combinaciones, en el orden de la tabla del capítulo.
3. Busca la combinación que da las dos salidas en 1.

**Qué observar:** la salida de acarreo se enciende en cuanto dos de las tres entradas están en 1, sin importar cuáles: es la mayoría. Las dos salidas encendidas aparecen solo con las tres entradas en 1, porque $1 + 1 + 1 = 11$ en binario, 3 en decimal.

## Sumador con acarreo en cascada y su retardo

Para sumar dos números de 8 bits se ponen 8 sumadores completos en fila, uno por columna, y el acarreo de salida de cada uno se conecta al acarreo de entrada del siguiente. El primero recibe un acarreo de entrada de 0. Es el **sumador con acarreo en cascada** (*ripple-carry adder*), y es la traducción directa de sumar a mano. Su costo es fácil de contar: 5 compuertas por bit, 40 para 8 bits.

El ejemplo del capítulo es la última suma del programa de la lista que recorre el curso. El programa suma 3, 7, 1, 9 y 5; antes del último paso el total vale 20, y el procesador tiene que hacer $20 + 5$:

```
   00010100   (20)
 + 00000101   ( 5)
   --------
   00011001   (25)
```

Solo una columna se pasa, la del bit 2, donde $1 + 1 = 10$; el acarreo cae en el bit 3, que estaba vacío, y ahí muere.

El problema está en el tiempo. El bit 7 no puede dar su resultado hasta saber si le llega un acarreo, y eso depende del bit 6, que depende del 5, y así hasta el 0. En el peor caso el acarreo tiene que **viajar** por toda la fila, como una ola en un estadio, y cada sumador completo agrega dos retardos de compuerta a ese viaje (la AND de $p\,c_{in}$ y la OR). El peor caso con 8 bits es $255 + 1$: el acarreo nace en el bit 0 y cruza los ocho bits. Con el modelo de este capítulo, el sumador en cascada de $n$ bits tarda **$2n$ retardos**: 16 con 8 bits, 64 con 32 y 128 con 64.

*Diagrama: **Un sumador de 8 bits en cascada sumando 20 y 5.** Ocho sumadores completos en fila, con el bit 0 a la derecha. Arriba, los bits de 20 y de 5; abajo, los de la suma, 25. Entre los sumadores, los acarreos: solo uno vale 1, el que pasa del bit 2 al bit 3. Debajo de cada bit, en qué retardo de compuerta queda fija su suma: en este caso, todo está listo en el retardo 6. Abajo, el peor caso, $255 + 1$, donde el acarreo cruza los ocho bits y la suma tarda 16 retardos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-diagrama-3))

La figura muestra algo que el peor caso esconde: el tiempo depende de los datos. Un acarreo solo viaja mientras encuentra columnas que lo propagan ($p = 1$); en cuanto llega a una columna con $a = b$, se detiene o se regenera. En $20 + 5$ la suma está lista en 6 retardos; en $255 + 1$, en 16. Pero el procesador no sabe de antemano qué números le tocarán, así que tiene que esperar siempre el peor caso. Por eso importa achicarlo.

> **Laboratorio interactivo: Sumador de 8 bits: escribe dos números y mira el acarreo viajar de bit en bit, con el tiempo que tarda**
>
> Escribe dos números entre 0 y 255, o usa los ejemplos, y pulsa «Reproducir» o «Paso» para avanzar de a un retardo de compuerta. Cada bit muestra «?» hasta que su suma queda fija, y los acarreos se encienden a medida que llegan. Mueve el retardo de cada compuerta para pasar de retardos a picosegundos (ps, billonésimas de segundo). Compara $20 + 5$ con $255 + 1$ y busca otras parejas que obliguen al acarreo a cruzar todo el sumador.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-lab-1

## Acarreo anticipado: sumar más rápido con más compuertas

La idea para no esperar el viaje es calcular los acarreos **directamente** de las entradas, sin pasar por las columnas anteriores. Escribiendo la regla $c_{i+1} = g_i + p_i c_i$ una y otra vez y reemplazando:

$$
c_1 = g_0 + p_0 c_0
$$

$$
c_2 = g_1 + p_1 g_0 + p_1 p_0 c_0
$$

$$
c_3 = g_2 + p_2 g_1 + p_2 p_1 g_0 + p_2 p_1 p_0 c_0
$$

$$
c_4 = g_3 + p_3 g_2 + p_3 p_2 g_1 + p_3 p_2 p_1 g_0 + p_3 p_2 p_1 p_0 c_0
$$

Cada fórmula se lee igual: «hay acarreo hacia la columna 4 si la columna 3 lo genera, o si la 2 lo genera y la 3 lo propaga, o si la 1 lo genera y las dos siguientes lo propagan…». Lo importante es que cada acarreo es ya una suma de productos: una capa de AND y una OR, **dos niveles** de compuertas, sin importar cuántas columnas haya detrás. Esa técnica es el **acarreo anticipado** (*carry-lookahead*), descrita por Weinberger y Smith en 1958.

El precio se ve en las fórmulas: cada acarreo tiene más términos que el anterior, y los términos son más largos. Para 64 bits, la fórmula de $c_{64}$ tendría 65 términos con compuertas de hasta 65 entradas, algo que no se puede fabricar: una compuerta con muchas entradas es lenta y grande. Por eso el acarreo anticipado se usa de dos maneras:

- **En bloques**: cada bloque de 4 bits calcula sus cuatro acarreos con las fórmulas de arriba, de una vez, y los bloques se encadenan en cascada. El acarreo ahora salta de bloque en bloque en lugar de bit en bit. Es el diseño que usan Patterson y Hennessy en su libro, que además agrega un segundo nivel de anticipación entre bloques.
- **En árbol**: se combinan las parejas $(g, p)$ de 1 bit en grupos de 2, los de 2 en grupos de 4, los de 4 en grupos de 8, y así. Con $\log_2 n$ niveles se tienen todos los acarreos. Contando retardos con el modelo del capítulo: 1 para calcular cada $p$ y cada $g$, 2 por nivel del árbol y 1 para la suma final, en total $2 + 2 \log_2 n$; con 64 bits, $2 + 2 \cdot 6 = 14$. Es la familia de los **sumadores de prefijo paralelo** (*parallel prefix adders*), como el de Kogge y Stone (1973) o el de Brent y Kung (1982), y es la que se usa en los procesadores rápidos.

Con el modelo de este capítulo, contando cuántas compuertas hacen falta y cuántos retardos tarda cada diseño, los números para 64 bits son:

| Diseño | Compuertas | Retardo (retardos de compuerta) |
|---|---|---|
| Cascada | 320 | 128 |
| Anticipado en bloques de 4 | 416 | 34 |
| Árbol de prefijos | 1.155 | 14 |

El árbol es nueve veces más rápido que la cascada y usa más de tres veces y media sus compuertas. Las cifras dependen del modelo (los bloques usan compuertas de hasta 5 entradas; el árbol, solo de 2), pero la forma no: el retardo de la cascada crece como $n$; el del árbol, como $\log n$, y el número de compuertas del árbol crece como $n \log n$.

*Diagrama: **Tres sumadores para 8, 16, 32 y 64 bits.** A la izquierda, el retardo: la cascada (azul) crece en línea recta, $2n$, hasta 128; los bloques de 4 (morado) llegan a 34 y el árbol de prefijos (verde), a 14. A la derecha, las compuertas: con 64 bits, 320 en cascada, 416 en bloques y 1.155 en árbol. El diseño más rápido es también el más grande.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-diagrama-4))

> **Laboratorio interactivo: Cascada frente a acarreo anticipado: mueve el ancho de 4 a 64 bits y compara retardo y número de compuertas**
>
> Mueve el ancho del sumador y mira cómo cambian el retardo y el número de compuertas de los tres diseños, en las gráficas y en la tabla. Mueve también el retardo de una compuerta: el laboratorio convierte el retardo en picosegundos y en la frecuencia máxima a la que podría funcionar un procesador cuyo camino más lento fuera ese sumador.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-lab-2

Este es el intercambio que define el diseño de hardware: **área** (*area*), es decir, cuántas compuertas y cuánto silicio, contra **velocidad**. Más compuertas trabajando en paralelo compran menos tiempo. Un procesador de un teléfono barato y uno de un servidor pueden ejecutar las mismas instrucciones con sumadores muy distintos.

## Restar con el mismo sumador gracias al complemento a dos

El capítulo 2 explicó el **complemento a dos** (*two's complement*): para negar un número se invierten todos sus bits y se suma 1. Así, $-5$ en 8 bits es la inversión de $00000101$, que es $11111010$, más 1: $11111011$. La consecuencia es que restar es sumar el negativo:

$$
a - b = a + \overline{b} + 1.
$$

Y eso se hace con el sumador que ya existe, agregando dos cosas: una XOR en cada bit de $b$, que lo invierte cuando una señal de control vale 1 (recuerda que $x \oplus 1 = x'$ y $x \oplus 0 = x$), y esa misma señal conectada al acarreo de entrada del bit 0, que aporta el $+1$. No hace falta un circuito restador aparte.

Con $20 - 5$: $00010100 + 11111010 + 1 = 1\,00001111$. Los 8 bits de abajo son $00001111$, 15, y sobra un acarreo de salida en 1. Ese acarreo no es un error: en la resta, un acarreo final de 1 significa que $a \ge b$ como números sin signo, es decir, que no hizo falta «pedir prestado».

La resta deja una pregunta que el sumador solo no responde: ¿cuándo el resultado es incorrecto? Con 8 bits con signo se representan los números de $-128$ a $127$. Si se suma $127 + 1$, el sumador da $10000000$, que con signo es $-128$: el resultado no cabe. Eso es un **desbordamiento** (*overflow*), y se reconoce con una regla simple: ocurre cuando los dos operandos que entran al sumador tienen el mismo signo y el resultado tiene el signo contrario. En el circuito equivale a mirar si el acarreo que **entra** al bit 7 es distinto del que **sale** de él: $V = c_7 \oplus c_8$.

## La ALU: suma, resta, AND, OR, comparaciones y las banderas cero, signo y desbordamiento

La **ALU** (*arithmetic logic unit*, unidad aritmético-lógica) es el circuito que hace las cuentas del procesador. Recibe dos operandos, $a$ y $b$, y unas **líneas de control** que dicen qué operación hacer, y entrega el resultado y unas **banderas** (*flags*) que describen ese resultado. La ALU del computador del curso es la de Patterson y Hennessy, la misma que usará el procesador RISC-V del capítulo 8, aquí con 8 bits.

Por dentro se arma con piezas de este capítulo, repetidas en cada bit como **rebanadas** (*bit slices*) iguales:

1. Un multiplexor que puede invertir $a$ (señal **Ainvert**).
2. Un multiplexor que puede invertir $b$ (señal **Bnegate**). Bnegate también entra como acarreo del bit 0, para que la resta tenga su $+1$.
3. Una AND, una OR y un sumador completo, que calculan en paralelo sobre los valores que salen de los multiplexores. El hardware no elige qué calcular: calcula todo, siempre.
4. Un multiplexor de 4 a 1 que elige cuál de esos resultados sale, según la señal **Operation** de 2 bits. Su cuarta entrada, **Less**, sirve para comparar.

Los 4 bits de control son, literalmente, esos cables: Ainvert, Bnegate y los dos de Operation. Esta es la tabla de control:

| Control | Ainvert | Bnegate | Operation | Operación |
|---|---|---|---|---|
| 0000 | 0 | 0 | 00 | AND |
| 0001 | 0 | 0 | 01 | OR |
| 0010 | 0 | 0 | 10 | suma |
| 0110 | 0 | 1 | 10 | resta |
| 0111 | 0 | 1 | 11 | menor que (slt) |
| 1100 | 1 | 1 | 00 | NOR |

La fila de la NOR es De Morgan hecho circuito: con $a$ y $b$ invertidos, la AND calcula $a' b' = (a + b)'$. Y la de **menor que** (*set on less than*, **slt**) usa la resta: si $a < b$, entonces $a - b$ es negativo. La ALU resta, mira el signo del resultado corregido por el desbordamiento ($N \oplus V$) y lo manda a la entrada Less del bit 0; los demás bits reciben 0. El resultado es 1 si $a < b$ y 0 si no.

*Diagrama: **La ALU del curso.** Arriba a la izquierda, una rebanada: los multiplexores de Ainvert y Bnegate, la AND, la OR y el sumador completo trabajando en paralelo, y el multiplexor de 4 a 1 que elige el resultado según Operation. A la derecha, la tabla de control de 4 bits y las cuatro banderas: Z si el resultado es 0, N si su bit 7 es 1, C si el sumador saca un acarreo y V si hubo desbordamiento. Abajo, la ALU de 8 bits: ocho rebanadas iguales, con el acarreo viajando de derecha a izquierda.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-diagrama-5))

Las **banderas** de la ALU del curso son cuatro:

- **Z**, cero (*zero*): el resultado es 0. Se calcula con una NOR de los 8 bits del resultado.
- **N**, negativo (*negative*): el bit 7 del resultado, que en complemento a dos es el signo.
- **C**, acarreo (*carry*): el acarreo que sale del bit 7. En la suma indica que el resultado sin signo no cupo; en la resta, que $a \ge b$ sin signo.
- **V**, desbordamiento (*overflow*): el resultado con signo no cupo. $V = c_7 \oplus c_8$.

En la ALU del curso, C y V solo tienen sentido en las operaciones que usan el sumador (suma, resta y slt); en AND, OR y NOR valen 0.

Las banderas son la forma en que el procesador toma decisiones. La instrucción `beq a1, x0, fin` del programa de la lista, «si no quedan números, terminar», se ejecuta restando los dos registros y mirando si Z vale 1. Las arquitecturas x86 y ARM, dos de las ISA (los conjuntos de instrucciones) del capítulo 1, guardan las banderas en un registro especial para que las use la instrucción siguiente; RISC-V, la ISA del computador del curso, no tiene ese registro, y sus instrucciones de salto hacen la comparación y la decisión en un solo paso, pero por dentro la ALU calcula lo mismo.

*Diagrama: **Una resta en la ALU, paso a paso: $20 - 5$.** Participantes arriba: la unidad de control, el inversor de $b$, el sumador, el multiplexor de resultado y las banderas. ① El control pone 0110, que significa Bnegate = 1 y Operation = 10. ② $b = 00000101$ se invierte a $11111010$ y el acarreo de entrada se pone en 1. ③ El sumador calcula $00010100 + 11111010 + 1 = 1\,00001111$. ④ El multiplexor elige la salida del sumador. ⑤ Las banderas quedan Z = 0, N = 0, C = 1 y V = 0. ⑥ Sale el resultado, 15. A la derecha, cuántos retardos de compuerta cuesta cada fase en el modelo del capítulo: la suma, 10.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-diagrama-6))

> **Laboratorio interactivo: La ALU del curso: elige la operación con las líneas de control y mira el resultado y las banderas**
>
> Escribe $a$ y $b$ (de 0 a 255; el laboratorio los muestra también con signo) y elige la operación en la lista, o activa tú mismo los cuatro bits de control. La rebanada muestra qué caminos están activos, y abajo aparecen el resultado y las banderas Z, N, C y V. Prueba $20 - 5$, $5 - 20$, $127 + 1$ y $255 + 1$, y después una combinación de control que no está en la tabla, como 1101, para ver qué hace el hardware con ella.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html#04-lab-3

### Práctica (en la terminal): El sumador y la ALU del curso en Python, con operaciones de bits

Vas a escribir el sumador completo con `&`, `|` y `^`, encadenarlo en un sumador de 8 bits, comprobarlo con las 65.536 parejas de bytes posibles y armar encima la ALU del curso con su tabla de control. Solo necesitas Python 3.

1. Guarda este programa como `sumador.py`:

```
"""El sumador de 8 bits y la ALU del curso, hechos solo con operaciones de bits (&, |, ^).

Comprueba el sumador con las 65.536 parejas de bytes y muestra la ALU con su tabla de control.
Uso: python sumador.py
"""

def sumador_completo(a, b, cin):
    p, g = a ^ b, a & b            # propaga y genera
    return p ^ cin, g | (p & cin)  # suma y acarreo de salida

def sumar8(a, b, cin=0):
    """Sumador en cascada: devuelve (resultado, acarreo final, acarreo que entró al bit 7)."""
    r, c, c7 = 0, cin, 0
    for i in range(8):
        if i == 7:
            c7 = c
        s, c = sumador_completo(a >> i & 1, b >> i & 1, c)
        r |= s << i
    return r, c, c7

# 1. El sumador coincide con + en las 65.536 parejas (módulo 256)
errores = sum(sumar8(a, b)[0] != (a + b) % 256 for a in range(256) for b in range(256))
print("Parejas probadas: 65536, errores:", errores)

# 2. La ALU del curso: control de 4 bits = Ainvert, Bnegate, Operation (2 bits)
def alu(a, b, control):
    ainv, bneg, op = control >> 3 & 1, control >> 2 & 1, control & 3
    a2 = a ^ 0xFF if ainv else a
    b2 = b ^ 0xFF if bneg else b
    suma, c, c7 = sumar8(a2, b2, bneg)        # Bnegate también pone el acarreo de entrada en 1
    v = c7 ^ c                                 # desbordamiento: acarreo que entra y que sale del bit 7
    menor = (suma >> 7) ^ v                    # slt: el signo correcto de a - b
    r = [a2 & b2, a2 | b2, suma, menor][op]
    arit = op >= 2
    return r, {"Z": int(r == 0), "N": r >> 7, "C": c if arit else 0, "V": v if arit else 0}

con_signo = lambda x: x - 256 if x > 127 else x
for a, b, ctl, nombre in [(20, 5, 0b0010, "suma"), (20, 5, 0b0110, "resta"), (5, 20, 0b0110, "resta"),
                          (5, 20, 0b0111, "slt"), (127, 1, 0b0010, "suma"), (255, 1, 0b0010, "suma"),
                          (12, 10, 0b0000, "AND"), (12, 10, 0b0001, "OR"), (12, 10, 0b1100, "NOR")]:
    r, f = alu(a, b, ctl)
    print(f"{ctl:04b} {nombre:5} a={a:3} b={b:3} -> {r:08b} = {r:3} (con signo {con_signo(r):4})  {f}")
```

2. Córrelo:

```
# Windows (PowerShell)
python sumador.py

# macOS y Linux
python3 sumador.py
```

**Qué observar:** la primera línea dice `errores: 0`: el circuito de 5 compuertas por bit, encadenado, suma bien las 65.536 parejas. En la ALU, $20 - 5$ da 15 con C = 1, y $5 - 20$ da $11110001$, que sin signo es 241 y con signo es $-15$, con N = 1 y C = 0. La comparación `slt` de 5 con 20 da 1. $127 + 1$ da $-128$ con V = 1: el desbordamiento con signo. $255 + 1$ da 0 con Z = 1 y C = 1: el desbordamiento sin signo. Y la NOR de 12 y 10 da 241, que es $(00001100 \,|\, 00001010)$ invertido.

El computador del curso ya sabe hacer cuentas. Le falta algo esencial: no puede guardar el resultado. Si el total de la lista vale 20 y llega el 5, la ALU sabe calcular 25, pero el 20 tiene que estar guardado en algún lugar, y el 25 tiene que quedar guardado para la vuelta siguiente. Eso es memoria, y es el capítulo 5.

> **Un caso real.** **El error de división del Pentium.** En 1994, el profesor de matemáticas Thomas Nicely, del Lynchburg College, notó que su computadora con un procesador Intel Pentium daba resultados equivocados en algunas divisiones de punto flotante: la división de 4.195.835 entre 3.145.727 salía mal desde la quinta cifra significativa. La causa era un circuito combinacional: la unidad de división usaba una tabla de consulta con 1.066 entradas, y a cinco de ellas les faltaba el valor correcto. El error ocurría muy rara vez, pero se hizo público, e Intel terminó ofreciendo cambiar los procesadores afectados y reservó 475 millones de dólares para cubrir el costo. Desde entonces la industria invierte mucho más en verificar formalmente sus unidades aritméticas, con las técnicas que se ven en [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html).

> **En la práctica.** **Dónde vive cada pieza de este capítulo.** En un procesador actual, el sumador de enteros de cada núcleo es un sumador de prefijo paralelo de 64 bits, diseñado para terminar en una fracción de ciclo de reloj; los procesadores modernos tienen varias ALU por núcleo para ejecutar varias sumas a la vez (capítulo 10). Los multiplexores están por todas partes, eligiendo operandos y direcciones. Los decodificadores están en cada memoria, eligiendo filas. Y la misma ALU, con otro ancho, vive en los microcontroladores de los electrodomésticos y en las unidades vectoriales que suman muchos números de una sola vez para el aprendizaje automático (en [Computación paralela](https://aaramirez.github.io/computacion-paralela/temario.html)).

## La idea clave

Un circuito combinacional no tiene memoria: su salida depende solo de las entradas de ahora. El multiplexor elige una entrada, el decodificador activa una salida, y el sumador completo, con 5 compuertas, suma tres bits. Ocho sumadores en cascada suman dos bytes, pero el acarreo tiene que viajar de bit en bit: el retardo crece como $2n$. El acarreo anticipado calcula los acarreos directamente, en bloques o en árbol, y baja el retardo de 128 a 14 con 64 bits a cambio de más de tres veces las compuertas. Restar es sumar el complemento a dos, y la ALU del curso junta todo: con 4 bits de control hace AND, OR, suma, resta, slt y NOR, y entrega las banderas Z, N, C y V. Más compuertas pueden comprar menos tiempo: el diseño de hardware es un intercambio entre área y velocidad.

## Pruébate

### Pruébate

- **¿Qué tiene que pasar en las líneas de selección de un multiplexor de 4 a 1 para que la salida sea la entrada número 2?**
  Respuesta: Las dos líneas deben formar el número 2 en binario: $s_1 s_0 = 10$.
- **¿Por qué el acarreo de salida de un sumador completo es la función mayoría?**
  Respuesta: Porque $a + b + c_{in}$ es 2 o 3, y por lo tanto produce acarreo, exactamente cuando al menos dos de los tres bits valen 1.
- **¿Cuántos retardos de compuerta tarda un sumador en cascada de 16 bits en el peor caso, con el modelo del capítulo? ¿Y uno de prefijo paralelo?**
  Respuesta: $2 \cdot 16 = 32$ la cascada; $2 + 2 \log_2 16 = 10$ el árbol.
- **Calcula $9 - 7$ en 8 bits como suma con complemento a dos. ¿Qué vale el acarreo final?**
  Respuesta: $00001001 + 11111000 + 1 = 1\,00000010$: el resultado es 2 y el acarreo final es 1, porque $9 \ge 7$.
- **¿Qué código de control da la NOR en la ALU del curso y por qué funciona?**
  Respuesta: 1100: Ainvert y Bnegate invierten las dos entradas y Operation = 00 elige la AND, que da $a'b' = (a + b)'$ por De Morgan.
- **$100 + 50$ en 8 bits con signo, ¿activa la bandera V? ¿Y la C?**
  Respuesta: V sí: los dos son positivos y 150 no cabe en $[-128, 127]$; el resultado $10010110$ se lee como $-106$. C no: $150 < 256$, no sale acarreo del bit 7.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un sumador de selección de acarreo (*carry-select adder*) y qué intercambio de área por tiempo hace?
   Pista: busca «carry-select adder duplicate adders mux».
2. ¿Qué es un sumador con acarreo guardado (*carry-save adder*) y por qué los multiplicadores lo usan para sumar muchos números a la vez?
   Pista: busca «carry-save adder Wallace tree multiplier».
3. ¿Cómo multiplica un procesador dos enteros de 64 bits en tres o cuatro ciclos de reloj?
   Pista: busca «hardware multiplier Booth encoding Wallace tree latency».
4. ¿Qué hace una unidad de desplazamiento de barril (*barrel shifter*) y cómo usa multiplexores?
5. ¿Cómo sabe una instrucción de salto de x86 que tiene que saltar? ¿Qué banderas lee `jl` y cuáles `jb`?
   Pista: busca «x86 jl jb flags SF OF CF».

## Para saber más

### Para saber más

- [Simulador de circuitos de Falstad: sumador completo](https://www.falstad.com/circuit/e-fulladd.html) · el sumador completo en vivo en el navegador, en inglés
- [Nand2Tetris](https://www.nand2tetris.org/) · el proyecto 2 del curso construye un sumador y una ALU desde la NAND, en inglés
- [Build an 8-bit computer from scratch, de Ben Eater](https://eater.net/8bit) · la construcción en protoboard de un computador de 8 bits con su ALU, en videos, en inglés
- [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) · simulador libre para dibujar y probar circuitos digitales, en inglés
- [CircuitVerse](https://circuitverse.org/simulator) · simulador de circuitos digitales en línea, sin instalar nada, en inglés
