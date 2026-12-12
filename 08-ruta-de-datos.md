---
titulo: "La ruta de datos y la unidad de control"
curso: "Arquitectura del computador"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La ruta de datos y la unidad de control

*El computador del curso ya tiene unidad aritmético-lógica (ALU), registros, memoria y un idioma, RV32I. Falta conectarlos para que una instrucción se ejecute sola. Este capítulo arma la ruta de datos de un ciclo y la unidad de control que la gobierna, ejecuta con ellas las 33 instrucciones del programa de la lista y mide cuánto tarda con la ecuación de hierro del rendimiento. Al final queda claro por qué un procesador que hace todo en un ciclo es lento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El ciclo de instrucción: buscar, decodificar, ejecutar, acceder a memoria y escribir

El computador del curso tiene todas sus piezas sobre la mesa. La ALU (*arithmetic logic unit*, unidad aritmético-lógica) del [capítulo 4](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html) suma, resta y compara. Los registros y la memoria del [capítulo 5](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html) recuerdan, al ritmo de un reloj. Y el [capítulo 6](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html) le dio un idioma, RV32I (la base de enteros de RISC-V), con el programa que suma la lista escrito en ocho instrucciones. Lo que falta es el cableado: qué se conecta con qué para que una instrucción guardada en memoria se ejecute sin que nadie intervenga.

> **Imagínalo así.** Piensa en una cocina con una sola cocinera y un recetario. Para cada paso, la cocinera lee la línea que marca el señalador, entiende qué le piden («batir dos huevos»), saca los ingredientes del estante, hace la operación, a veces va a la despensa a buscar o guardar algo, deja el resultado en su lugar y mueve el señalador a la línea siguiente. El procesador hace exactamente eso, millones de veces por segundo, con instrucciones en lugar de recetas.

Esa rutina tiene nombre: el **ciclo de instrucción** (*instruction cycle*), también llamado ciclo de búsqueda y ejecución (*fetch-execute cycle*). En el computador del curso tiene cinco pasos, y cada uno tiene su sigla en inglés, que se usa en todos los libros:

1. **Buscar** (*instruction fetch*, IF): el **contador de programa** (*program counter*, PC), el registro que guarda la dirección de la instrucción actual, entrega esa dirección a la memoria, y la memoria devuelve los 32 bits de la instrucción.
2. **Decodificar** (*instruction decode*, ID): la **unidad de control** (*control unit*) mira el código de operación y decide qué tiene que pasar; al mismo tiempo se leen los registros que la instrucción nombra.
3. **Ejecutar** (*execute*, EX): la ALU hace la cuenta: una suma, una resta, una comparación o el cálculo de una dirección.
4. **Acceder a memoria** (*memory access*, MEM): las cargas leen un dato de la memoria y los almacenamientos lo escriben. Las demás instrucciones no hacen nada aquí.
5. **Escribir** (*write back*, WB): el resultado se guarda en el registro de destino.

Y, mientras tanto, el PC se prepara para la siguiente instrucción: avanza 4 bytes o, si la instrucción es un salto, toma la dirección de destino.

*Diagrama: **El ciclo de instrucción de `lw t0, 0(a0)`, paso a paso.** Seis participantes, de izquierda a derecha: el PC, la memoria de instrucciones, la unidad de control, el banco de registros, la ALU y la memoria de datos. El tiempo corre hacia abajo y cada flecha lleva su color de fase, con la fase a la derecha. ① El PC entrega la dirección `0x08`. ② La memoria devuelve `00052283`, una carga. ③ La unidad de control pide leer `a0`. ④ El banco entrega `0x100` a la ALU, y la unidad de control le pasa el inmediato 0 y la operación suma. ⑤ La ALU calcula la dirección `0x100`. ⑥ La memoria de datos devuelve el primer número de la lista, 3. ⑦ El banco guarda 3 en `t0`. ⑧ Al terminar el ciclo, el PC pasa a `0x0C`.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-diagrama-1))

La carga es la instrucción que más trabaja: usa los cinco pasos. Una suma como `add a2, a2, t0` no toca la memoria de datos, un `beq` no escribe ningún registro y `ebreak` solo se busca y se decodifica. Esa diferencia, que parece un detalle, es la que decide la velocidad del procesador en la última parte del capítulo.

## La ruta de datos de un ciclo: contador de programa, memoria, banco de registros y ALU

La **ruta de datos** (*datapath*) es el conjunto de piezas por donde viajan los datos de una instrucción: registros, memorias, la ALU, sumadores y los cables que los unen. El primer diseño del computador del curso es el más simple que existe: un **procesador de un ciclo** (*single-cycle processor*), que ejecuta cada instrucción completa, de la búsqueda a la escritura, dentro de un solo ciclo de reloj. En el flanco del reloj se actualizan el PC y el registro de destino, y durante el ciclo la señal atraviesa todo el circuito, como el agua que baja por una cascada.

Las piezas son siete, y todas salieron de capítulos anteriores:

- **El PC**, un registro de 32 bits ([capítulo 5](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html)).
- **La memoria de instrucciones** (*instruction memory*): recibe una dirección y devuelve una instrucción.
- **El banco de registros** (*register file*): los 32 registros de RV32I con **dos puertos de lectura**, para leer `rs1` y `rs2` a la vez, y **un puerto de escritura**, para `rd`. Con `x0` cableado a cero.
- **El generador de inmediatos** (*immediate generator*): junta los bits del inmediato, que cada formato reparte en lugares distintos, y les extiende el signo hasta 32 bits.
- **La ALU del curso**, con sus cuatro líneas de control: 0010 suma, 0110 resta, 0000 AND, 0001 OR, 0111 menor que y 1100 NOR, y la bandera cero.
- **La memoria de datos** (*data memory*), separada de la de instrucciones. En un solo ciclo no se puede leer una instrucción y un dato de la misma memoria a la vez, así que el diseño usa dos.
- **Dos sumadores** aparte de la ALU: uno calcula PC + 4 y el otro PC + inmediato, el destino de los saltos.

Entre las piezas hay **multiplexores** (*multiplexers*), los selectores del capítulo 4, que eligen de dónde sale cada dato. Hay tres, y cada uno tiene su señal: **ALUSrc** elige si el segundo operando de la ALU es un registro o el inmediato; **ResultSrc** elige qué se escribe en el registro de destino (el resultado de la ALU, el dato leído de memoria o PC + 4), y **PCSrc** elige si el próximo PC es PC + 4 o el destino del salto.

*Diagrama: **La ruta de datos de un ciclo del computador del curso.** Las cinco franjas de fondo son las cinco fases: buscar, decodificar, ejecutar, memoria y escribir. De izquierda a derecha: el PC con su multiplexor y el sumador de PC + 4; la memoria de instrucciones, cuya salida se reparte entre la unidad de control (el código de operación), el banco de registros (`rs1`, `rs2`, `rd`) y el generador de inmediatos; la ALU, con el multiplexor ALUSrc en su segunda entrada; la memoria de datos; y el multiplexor de resultado, que devuelve el dato al banco por la línea de abajo. Arriba, el sumador del salto, PC + inmediato, y las compuertas Y y O que, con la bandera cero, Branch y Jump, deciden PCSrc. Las líneas punteadas son las señales de la unidad de control, rotuladas donde llegan.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-diagrama-2))

Para leer la figura conviene seguir una instrucción. `add a2, a2, t0` sale de la memoria de instrucciones; sus campos `rs1` y `rs2` leen `a2` y `t0`; ALUSrc deja pasar el registro; la ALU suma; ResultSrc elige la ALU, y el resultado vuelve por la línea de abajo al puerto de escritura, a `a2`. `addi a0, a0, 4` hace el mismo camino, pero ALUSrc elige el inmediato 4. `lw` usa la ALU para calcular la dirección y ResultSrc elige el dato de la memoria. `beq` resta los dos registros y mira la bandera cero. `jal`, al que el ensamblador llama `j` cuando el destino es `x0`, suma PC + inmediato para saltar y escribe PC + 4 en `rd`: es la dirección de retorno de las llamadas a funciones del [capítulo 7](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html).

Fíjate en que la escritura en el banco de registros ocurre en el flanco del reloj, al final del ciclo. Durante el ciclo, el banco entrega los valores viejos; por eso `add a2, a2, t0` puede leer y escribir `a2` en la misma instrucción sin confundirse.

## La unidad de control: de la instrucción a las señales

Las piezas solas no saben qué hacer. Alguien tiene que decirle a cada multiplexor qué elegir, a la memoria si debe leer o escribir y a la ALU qué operación hacer. Ese alguien es la unidad de control, y su trabajo se puede describir en una frase: recibe los 7 bits del **código de operación** (*opcode*) y produce las **señales de control** (*control signals*), un puñado de bits que mueven todo lo demás.

En el computador del curso son ocho:

- **RegWrite**: 1 si la instrucción escribe un registro.
- **ALUSrc**: 0 para usar el segundo registro, 1 para usar el inmediato.
- **ALUOp** (2 bits): qué clase de cuenta toca. 00 es sumar, para calcular direcciones; 01 es restar, para comparar; 10 es «mira el campo `funct3` y, solo si la instrucción es de formato R, también `funct7`», para las aritméticas.
- **MemRead** y **MemWrite**: si la memoria de datos lee o escribe.
- **ResultSrc** (2 bits): 00 para escribir el resultado de la ALU, 01 para el dato de memoria, 10 para PC + 4.
- **Branch** y **Jump**: si la instrucción es un salto condicional o incondicional.

Una segunda unidad pequeña, el **control de la ALU** (*ALU control*), traduce ALUOp y los campos `funct` a las cuatro líneas de la ALU del curso. Es la división en dos niveles que usan Patterson y Hennessy en su libro: la unidad principal no necesita saber de sumas y restas, solo de clases de instrucción.

Ojo con un detalle: `funct7` solo existe en el formato R. En el formato I, los bits 31 a 25 son la parte alta del inmediato, así que el control de la ALU mira también el bit 5 del código de operación, que vale 1 en las de formato R (`add` es `0110011`) y 0 en las de formato I (`addi` es `0010011`). Con ALUOp = 10 y `funct3` = 000, resta solo si ese bit 5 vale 1 y el bit 30 también (`sub`); en otro caso, suma. Sin esa precaución, `addi a1, a1, -1` (`FFF58593`) restaría: su inmediato −1 son doce unos, y el bit 30 vale 1. Para restar una constante, RISC-V no tiene una «resta con inmediato»: suma la constante negativa.

*Diagrama: **La unidad de control como tabla.** Una fila por cada instrucción del programa de la lista, con su código de operación, y una columna por señal. Los valores resaltados son los que hacen algo. `addi` y `add` escriben un registro con lo que calcula la ALU y en la unidad principal solo se diferencian en ALUSrc (el control de la ALU, además, mira `funct7` en `add` y no en `addi`, como explican las notas de abajo); `lw` suma para la dirección, lee la memoria y escribe el dato (ResultSrc = 01); `beq` resta (0110) y activa Branch; `jal` activa Jump y escribe PC + 4 (ResultSrc = 10); `ebreak` no activa nada. Las rayas son valores que no importan (*don't care*).* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-diagrama-3))

Si la miras de nuevo, la tabla es una **tabla de verdad**: siete bits de entrada y diez bits de salida. Y una tabla de verdad, como se vio en el [capítulo 3](https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html), se convierte en un circuito de compuertas Y y O. Eso es, literalmente, la unidad de control del computador del curso: un circuito combinacional, sin memoria, que en cada ciclo traduce el código de operación en señales.

La decisión del salto también es un circuito chico: **PCSrc = (Branch Y cero) O Jump**. Un `beq` salta solo si la resta dio cero; un `jal` salta siempre.

## Control cableado y control microprogramado

Hay dos maneras de construir una unidad de control, y la historia de los procesadores oscila entre ellas.

La que acabas de ver es el **control cableado** (*hardwired control*): la tabla se vuelve compuertas y las señales salen en el mismo ciclo. Es rápido y ocupa poco, pero tiene un costo: si se descubre un error en la tabla, o se quiere agregar una instrucción, hay que rediseñar y fabricar el chip otra vez.

La otra es el **control microprogramado** (*microprogrammed control*), que propuso Maurice Wilkes en 1951, en la Universidad de Cambridge. La idea es tratar la unidad de control como un pequeño computador dentro del computador. Las señales de cada paso se guardan como filas de una memoria, la **memoria de microprograma** (*control store*), y cada fila es una **microinstrucción** (*microinstruction*). Un **secuenciador** (*sequencer*), con su propio contador, el micro-PC, recorre las filas. Una instrucción compleja, como «copia este bloque de memoria», se vuelve un **microprograma** (*microprogram*) de muchas filas, y escribir la unidad de control se parece a programar.

*Diagrama: **Control cableado frente a control microprogramado.** A la izquierda, el código de operación entra a un bloque de compuertas Y y O, la tabla de la unidad de control de arriba hecha circuito, y salen las señales en el mismo ciclo. A la derecha, el código de operación le da una dirección a un secuenciador; el secuenciador lee una fila de la memoria de microprograma, cada fila son los bits de las señales de un paso, y la flecha punteada muestra cómo pasa a la fila siguiente. Debajo de cada lado, sus virtudes, sus costos y quién lo usa.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-diagrama-4))

El microprograma ganó la década de 1960. IBM lo usó en casi todos los modelos de su familia System/360, anunciada en 1964: máquinas de precios y velocidades muy distintos ejecutaban el mismo conjunto de instrucciones porque cada modelo tenía su propio microprograma. Es la separación entre arquitectura y microarquitectura del [capítulo 1](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html), hecha posible por la memoria de control.

El movimiento RISC (*Reduced Instruction Set Computer*, computador de conjunto de instrucciones reducido) de los años ochenta volvió al control cableado: con instrucciones simples y regulares, la tabla es pequeña y no hace falta un intérprete. Los procesadores x86-64 de hoy usan las dos cosas. Sus decodificadores traducen las instrucciones comunes a **microoperaciones** (*micro-operations*, μops) con circuitos cableados, y las pocas instrucciones complejas salen de una memoria de **microcódigo** (*microcode*). Intel y AMD publican actualizaciones de ese microcódigo que el firmware (el programa grabado en la placa que arranca el equipo, como la BIOS o UEFI) o el sistema operativo cargan al arrancar, y así corrigen errores del procesador ya vendido, como pasó con las defensas contra Spectre en 2018 (el tema está en el [capítulo 10](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html)).

## Rendimiento: la ecuación de hierro (instrucciones × ciclos por instrucción × tiempo de ciclo)

Para saber si un diseño es mejor que otro hay que medir algo. La medida honesta es el tiempo que tarda un programa de verdad en terminar, y se descompone en tres factores:

$$
\text{tiempo} = \text{instrucciones} \times \frac{\text{ciclos}}{\text{instrucción}} \times \frac{\text{segundos}}{\text{ciclo}}
$$

Es la **ecuación de hierro del rendimiento** (*iron law of performance*), y sus tres factores dependen de cosas distintas:

- El **número de instrucciones** (*instruction count*, IC) depende del programa, del compilador y del conjunto de instrucciones (ISA, *Instruction Set Architecture*). El programa de la lista ejecuta 33.
- Los **ciclos por instrucción** (*cycles per instruction*, CPI) dependen de la microarquitectura: cuántos ciclos necesita, en promedio, cada instrucción. En el procesador de un ciclo, el CPI es exactamente 1.
- El **tiempo de ciclo** (*clock period*) es el inverso de la **frecuencia de reloj** (*clock rate*): un reloj de 1,25 GHz tiene ciclos de 0,8 ns, es decir, 800 picosegundos (ps). Depende de la tecnología de fabricación y de cuánto trabajo se mete en cada ciclo.

La ecuación enseña algo que el marketing esconde: ningún factor solo dice cuál procesador es más rápido. Un reloj más rápido no sirve si cada instrucción necesita el doble de ciclos, y un compilador que genera menos instrucciones no gana nada si son instrucciones más lentas. Mejorar un factor a costa de otro puede no ganar nada.

Un ejemplo. El procesador A corre un programa de 100 millones de instrucciones con CPI de 1,2 a 2 GHz: $10^8 \times 1{,}2 \times 0{,}5\ \text{ns} = 60$ ms. El procesador B tiene el doble de frecuencia, 4 GHz, pero un CPI de 2,5: $10^8 \times 2{,}5 \times 0{,}25\ \text{ns} = 62{,}5$ ms. B tiene el doble de gigahercios y tarda más.

> **Laboratorio interactivo: Calculadora de rendimiento: mueve frecuencia, CPI e instrucciones y compara dos procesadores**
>
> Empieza con el ejemplo «El curso»: el procesador de un ciclo de este capítulo frente al segmentado del capítulo 9, corriendo el programa de la lista un millón de veces. Mira cuántas veces gana B y cuál factor lo explica. Después prueba «Más gigahercios no siempre gana» y mueve el CPI de B hasta que empaten. ¿Cuánto tiene que bajar? En el tercer ejemplo, ¿qué conviene más: un compilador que ahorra instrucciones o uno que genera instrucciones más simples?
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-lab-2

### Práctica (en la terminal): Mira la frecuencia de tu procesador y calcula su tiempo de ciclo

Vas a leer la frecuencia nominal del procesador de tu equipo, el tercer factor de la ecuación, y a convertirla en picosegundos por ciclo. Los comandos solo leen información.

```
# Windows (PowerShell)
Get-CimInstance Win32_Processor | Select-Object Name, MaxClockSpeed, NumberOfCores

# macOS
sysctl -n machdep.cpu.brand_string
sysctl hw.cpufrequency

# Linux
lscpu
```

1. Anota la frecuencia. En Windows, `MaxClockSpeed` está en MHz; en Linux, busca las líneas `CPU max MHz` o `Model name`. En los Mac con chip Apple, `hw.cpufrequency` no existe y el comando avisa que no conoce esa clave: la frecuencia está en la ficha técnica del modelo.
2. Calcula el tiempo de ciclo: 1 dividido por la frecuencia. Con 3,4 GHz, $1 / (3{,}4 \times 10^9) \approx 0{,}29$ ns, unos 294 ps.
3. Compáralo con los 800 ps del procesador de un ciclo del curso.

**Qué observar:** un procesador de escritorio actual tiene ciclos de entre 200 y 400 ps, más cortos que los 800 del computador del curso, aunque cada ciclo de un chip real hace mucho menos trabajo que nuestro ciclo único. La frecuencia que muestra el comando es la nominal; el procesador la sube y la baja según la carga y la temperatura (capítulo 14). Y ningún comando te dice el número de instrucciones ni el CPI de un programa: esos dos factores hay que medirlos con contadores de hardware, que se ven en el [capítulo 14](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html).

## Por qué un ciclo único es lento: la instrucción más lenta marca el reloj

El procesador de un ciclo tiene CPI = 1, el mejor valor posible para una máquina que ejecuta una instrucción a la vez. Parece ideal. El problema está en el tercer factor.

El ciclo de reloj tiene que durar lo suficiente para que la instrucción **más lenta** termine, porque el reloj es uno solo y no sabe qué instrucción viene. Para calcularlo, el computador del curso usa las latencias del ejemplo clásico de Patterson y Hennessy: **200 ps** para leer o escribir cualquiera de las dos memorias, **200 ps** para la ALU y **100 ps** para leer o escribir el banco de registros. El resto (multiplexores, cables, el generador de inmediatos) se supone despreciable.

Con esos números, cada instrucción suma las fases que usa:

| Instrucción | Fases | Tiempo |
|---|---|---|
| `lw` | buscar, decodificar, ALU, memoria, escribir | 200 + 100 + 200 + 200 + 100 = **800 ps** |
| `add`, `addi` y `jal` | buscar, decodificar, ALU (o sumador), escribir | 600 ps |
| `beq` | buscar, decodificar, ALU | 500 ps |
| `ebreak` | buscar, decodificar | 300 ps |

La carga dicta el reloj: **800 ps**, una frecuencia de 1,25 GHz.

*Diagrama: **Por qué un ciclo único es lento.** Una barra por clase de instrucción, partida en las fases que usa, cada una con su color y su duración en picosegundos, y el número de veces que aparece en el programa de la lista. La línea vertical rosa es el reloj de 800 ps, que lo fija `lw`. Las demás instrucciones terminan antes y pasan el resto del ciclo esperando, en el tramo gris punteado: 200 ps cada `add`, `addi` y `j`, 300 ps cada `beq` y 500 ps el `ebreak`. Abajo, el total del programa: 26,4 ns con reloj fijo y 19,9 ns si cada instrucción tardara solo lo suyo.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-diagrama-5))

El programa de la lista ejecuta 33 instrucciones, así que tarda $33 \times 1 \times 800\ \text{ps} = 26{,}4$ ns. Solo 5 de esas 33 instrucciones son cargas. Si cada instrucción pudiera durar lo que necesita, el programa tardaría 19,9 ns, un 25 % menos; las otras 28 pierden tiempo esperando un reloj pensado para la peor.

Y el ejemplo es benigno. Una instrucción de punto flotante o una multiplicación tardan mucho más que una suma; si estuvieran en el repertorio, el reloj de todo el procesador se alargaría para esperarlas. Además, el diseño desperdicia hardware: cada pieza trabaja una fracción del ciclo y descansa el resto. Mientras la ALU calcula, la memoria de instrucciones ya entregó su dato y no hace nada.

Hay dos salidas. La primera es el **procesador multiciclo** (*multicycle processor*): partir cada instrucción en pasos de un ciclo corto, de modo que una suma use 4 ciclos y una carga 5, y reutilizar la misma ALU en varios pasos. Baja el tiempo de ciclo, pero sube el CPI a entre 4 y 5, y el producto mejora poco. La segunda es la que usan todos los procesadores modernos: partir la instrucción en etapas y **solaparlas**, de modo que mientras una instrucción usa la ALU, la siguiente ya se esté decodificando. Es el *pipeline* del [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html).

## El computador del curso ejecuta su primer programa completo

Con la ruta de datos y la unidad de control, el computador del curso ya es un procesador: un procesador RV32I de un ciclo que entiende las instrucciones del programa de la lista. Antes de arrancar, `a0` tiene la dirección de la lista, `0x100`, y `a1` la cantidad de elementos, 5. El PC empieza en `0x00`.

Ciclo a ciclo, el procesador repite lo mismo. Busca la instrucción que señala el PC, la unidad de control la decodifica, las piezas hacen su parte y, en el flanco del reloj, se escriben el registro de destino y el nuevo PC. En el ciclo 3, `lw` lee el 3 de `0x100`; en el 4, `add` deja `a2` en 3; en el 7, `j bucle` devuelve el PC a `0x04`. Cinco vueltas después, en el ciclo 32, el `beq` encuentra `a1` en cero y salta a `ebreak`, que detiene el reloj en el ciclo 33 con `a2` = 25.

*Diagrama: **El programa de la lista en el procesador de un ciclo.** Una fila por ciclo: el número de ciclo, el PC, la instrucción, los valores de `a0`, `a1`, `a2` y `t0` al terminar el ciclo, el próximo PC y qué pasó. Se ven los ciclos 1 a 7, la primera vuelta, y 26 a 33, la última y el final. El registro que cambió en cada ciclo está resaltado: `t0` recibe cada número de la lista, `a2` acumula 3, 10, 11, 20 y 25, `a0` avanza de 4 en 4 y `a1` baja hasta 0. Los próximos PC en negrita son los saltos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-diagrama-6))

> **Laboratorio interactivo: Procesador de un ciclo: ejecuta el programa de la lista instrucción por instrucción y mira qué cables se encienden**
>
> Pulsa «Ciclo» y sigue la ruta de datos: los cables azules son los que usa la instrucción actual, los bloques que no trabaja se apagan y cada señal de control muestra su valor. Compara qué se enciende con `add` y con `addi` (¿qué cambia, ALUSrc?), con `lw` (¿cuál es el único que usa la memoria de datos?) y con un `beq` que no salta y otro que sí. Después cambia la lista: ¿cuántos ciclos tarda una lista vacía, y cuántos una de ocho números?
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html#08-lab-1

Si cambias el largo de la lista, la cuenta es siempre la misma: el programa ejecuta $6n + 3$ instrucciones para $n$ números (una inicial, seis por vuelta, el último `beq` y el `ebreak`), y el procesador de un ciclo tarda exactamente esos ciclos. Con la lista vacía son 3; con ocho números, 51.

### Práctica (en el navegador): El programa de la lista en un simulador RISC-V con la ruta de datos a la vista

Vas a usar QtRvSim, un simulador educativo de RISC-V de la Universidad Técnica Checa en Praga, que corre en el navegador sin instalar nada ni registrarse y dibuja la ruta de datos mientras ejecuta.

1. Abre [QtRvSim en línea](https://comparch.edu.cvut.cz/qtrvsim/app/). En la ventana inicial elige el ajuste *No pipeline no cache* y pulsa *Start empty*.
2. Crea un archivo de código nuevo (menú *File*, *New source*) y pega el programa. Las dos primeras líneas reemplazan lo que en el curso llega ya cargado: la dirección de la lista en `a0` y la cantidad en `a1`.

```
_start:
    la   a0, lista        # a0 = dirección de la lista
    li   a1, 5            # a1 = cantidad de elementos
    addi a2, x0, 0
bucle:
    beq  a1, x0, fin
    lw   t0, 0(a0)
    add  a2, a2, t0
    addi a0, a0, 4
    addi a1, a1, -1
    j    bucle
fin:
    ebreak
lista:
    .word 3, 7, 1, 9, 5
```

3. Compílalo con *Compile Source* (el botón de la barra de herramientas que dice *Compile source and update memory*) y, si no se ve el dibujo del procesador, ábrelo desde el menú *Windows*, *Core View*.
4. Avanza de a un paso (*Step*) y mira los cables y los valores en la ruta de datos, y los registros a la derecha.

**Qué observar:** cada paso ejecuta una instrucción completa, como en el procesador del curso, y el dibujo tiene las mismas piezas: PC, memoria de instrucciones, banco de registros, generador de inmediatos, ALU, memoria de datos y los multiplexores. Al llegar a `ebreak`, el registro `a2` (x12) vale `0x19`, que es 25. El contador *Cycles* avanza uno por instrucción: termina cerca de 36, las 33 del curso más las 3 del preámbulo (`la` se traduce en dos instrucciones y `li` en una). La dirección de la lista no es `0x100`, porque el simulador ubica el programa donde quiere; por eso se usa `la`.

El computador del curso funciona. Pero es lento por diseño: 800 ps por instrucción, aunque la mayoría termine antes. El próximo capítulo lo acelera sin cambiar el programa: lo convierte en una línea de montaje.

> **Un caso real.** El Intel 4004 de 1971, el primer microprocesador comercial ([capítulo 1](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html)), ya separaba la ruta de datos de la unidad de control, pero ejecutaba cada instrucción en 8 o 16 ciclos de reloj: su CPI era de 8 o más. Los primeros RISC de los años ochenta, el RISC I de Berkeley (1982) y el MIPS de Stanford, cambiaron la apuesta: instrucciones simples, de un solo largo y con control cableado, para acercar el CPI a 1. Patterson y Hennessy, que dirigieron esos dos proyectos, recibieron el Premio Turing en 2017 por haber creado «un enfoque sistemático y cuantitativo para diseñar y evaluar arquitecturas de computadores», es decir, por medir con la ecuación de este capítulo en lugar de opinar.

> **En la práctica.** **Los simuladores de ruta de datos en la enseñanza y en la industria.** Los cursos universitarios de arquitectura usan simuladores como QtRvSim, Ripes o Venus para ver la ruta de datos ciclo a ciclo, y luego describen el mismo procesador en un lenguaje de descripción de hardware, como Verilog o VHDL, para cargarlo en una FPGA (*field-programmable gate array*, matriz de compuertas programable en el campo), un chip que se reconfigura. En la industria, los equipos que diseñan procesadores escriben primero un modelo en software, que ejecuta los programas instrucción por instrucción como el laboratorio de este capítulo, y lo usan como referencia para comprobar que el chip real da los mismos resultados. Para RISC-V, ese modelo de referencia es público: Spike, el simulador de la ISA que mantiene la comunidad de RISC-V, y un modelo formal escrito en el lenguaje Sail.

## La idea clave

Un procesador repite un ciclo de cinco pasos: **buscar** la instrucción que señala el PC, **decodificarla**, **ejecutarla** en la ALU, **acceder a memoria** si hace falta y **escribir** el resultado. La **ruta de datos** son las piezas por donde viajan los datos: PC, memorias, banco de registros, ALU, sumadores y multiplexores. La **unidad de control** es una tabla de verdad que convierte el código de operación en señales, hecha con compuertas (**control cableado**) o con una memoria de microinstrucciones (**control microprogramado**). El tiempo de un programa sigue la **ecuación de hierro**: instrucciones × CPI × tiempo de ciclo. El procesador de un ciclo logra CPI = 1, pero su reloj de 800 ps lo dicta la instrucción más lenta, `lw`, y el programa de la lista tarda 33 × 800 ps = 26,4 ns. El rendimiento es el producto de tres factores; mejorar uno a costa de otro puede no ganar nada.

## Pruébate

### Pruébate

- **¿Qué instrucciones del programa de la lista usan la memoria de datos, y cuáles el sumador de PC + inmediato?**
  Respuesta: Solo `lw` usa la memoria de datos (ResultSrc = 01). El sumador de PC + inmediato lo usan `beq`, que calcula el destino aunque no salte, y `jal`.
- **¿Qué cambia en las señales de control entre `add a2, a2, t0` y `addi a0, a0, 4`?**
  Respuesta: En la unidad principal, solo ALUSrc: 0 en `add`, para tomar el segundo operando del banco de registros, y 1 en `addi`, para tomar el inmediato. Las dos llevan ALUOp = 10 y escriben un registro con el resultado de la ALU. La diferencia que queda está en el control de la ALU: en `add` mira `funct7` (formato R), y en `addi` no, porque ahí esos bits son del inmediato.
- **¿Por qué el procesador de un ciclo necesita dos memorias, una de instrucciones y otra de datos?**
  Respuesta: Porque `lw` tiene que leer su instrucción y su dato dentro del mismo ciclo, y una memoria con un solo puerto no puede atender dos lecturas a la vez.
- **Si se agregara una instrucción de multiplicación que necesita 600 ps en la ALU, ¿cuánto duraría el ciclo y cuánto tardaría el programa de la lista, que no la usa?**
  Respuesta: La multiplicación sumaría 200 + 100 + 600 + 100 = 1.000 ps, más que `lw`, así que el reloj subiría a 1.000 ps y el programa tardaría 33 × 1.000 ps = 33 ns, aunque no multiplique nada.
- **Un procesador corre un programa de 50 millones de instrucciones con CPI de 2 a 2,5 GHz. ¿Cuánto tarda?**
  Respuesta: $5 \times 10^7 \times 2 \times 0{,}4\ \text{ns} = 40$ ms.
- **¿Cuántos ciclos tarda el procesador de un ciclo con una lista de 10 números?**
  Respuesta: $6 \times 10 + 3 = 63$ instrucciones, y con CPI = 1, 63 ciclos: 50,4 ns con el reloj de 800 ps.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un picosegundo y cuánto avanza la luz en 800 ps? ¿Por qué el tamaño del chip limita la frecuencia del reloj?
   Pista: busca «clock skew» y «propagation delay on chip wires».
2. En el formato B de `beq`, los bits del inmediato aparecen desordenados (el bit 11 va en la posición 7 y el 12 en la 31). ¿Cómo los reordena el generador de inmediatos y por qué RISC-V prefirió ese desorden a uno más legible?
   Pista: busca «RISC-V B-type immediate encoding sign bit always bit 31».
3. ¿En qué se diferencia una FPGA de un chip fabricado a medida, un ASIC (*application-specific integrated circuit*), en velocidad, consumo y costo, y por qué un equipo de diseño prueba primero en FPGA?
   Pista: busca «FPGA vs ASIC lookup table».
4. ¿Qué hacía la EDSAC 2 de Cambridge (1958) y por qué se la considera la primera computadora microprogramada?
5. ¿Qué es el benchmark SPEC CPU y por qué se usa una media geométrica para resumir sus resultados?
   Pista: busca «SPEC CPU geometric mean SPECratio».

## Para saber más

### Para saber más

- [QtRvSim en línea](https://comparch.edu.cvut.cz/qtrvsim/app/) · el simulador RISC-V de la Universidad Técnica Checa, con la ruta de datos de un ciclo y segmentada, en el navegador
- [Código y documentación de QtRvSim](https://github.com/cvut/qtrvsim) · el proyecto abierto del simulador, con su manual, en inglés
- [MIT 6.004, Computation Structures](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/) · el curso del MIT que construye un procesador desde las compuertas, con videos y apuntes, en inglés
- [Especificaciones ratificadas de RISC-V](https://riscv.org/specifications/ratified/) · el manual oficial de la ISA que ejecuta el computador del curso, en inglés
