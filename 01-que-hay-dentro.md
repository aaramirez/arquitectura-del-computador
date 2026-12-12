---
titulo: "Qué hay dentro de un computador"
curso: "Arquitectura del computador"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué hay dentro de un computador

*Un programa de cuatro líneas suma la lista 3, 7, 1, 9 y 5 y da 25. Este capítulo abre la máquina que lo ejecuta: el procesador, la memoria, el almacenamiento y los buses, la idea de von Neumann de guardar el programa como un dato más, y la pila de capas por la que esas cuatro líneas bajan hasta convertirse en ceros y unos. Es el mapa del computador del curso, que se arma pieza por pieza en los capítulos siguientes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una cocina como analogía: el cocinero, la mesa, la despensa y el pasillo

Este curso recorre una sola máquina: **el computador del curso**. Empieza en el capítulo 3 como una compuerta lógica y nada más; gana un sumador y una unidad de cálculo en el capítulo 4, registros, memoria y reloj en el 5, y en el 8 ya es un procesador que ejecuta programas reales. Para tener algo que ejecutar, el curso usa siempre el mismo programa, **el programa de la lista**, que suma cinco números:

```
lista = [3, 7, 1, 9, 5]
total = 0
for x in lista:
    total += x        # total = 25
```

Cuatro líneas de Python. Las escribiste o las leíste en un curso de programación ([Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/temario.html) basta) y sabes qué hacen. La pregunta de este curso es otra: ¿qué pasa **dentro** de la máquina para que aparezca el 25?

> **Imagínalo así.** Piensa en la cocina de un restaurante. El **cocinero** es rápido, pero solo trabaja con lo que tiene en las manos y en la tabla de picar. Junto a él hay una **mesa** de trabajo, donde caben los ingredientes del pedido de hoy, al alcance de un brazo. Más lejos está la **despensa**, enorme, donde se guarda todo lo del mes, pero ir hasta allá toma tiempo. Un **pasillo** une la cocina con la despensa y con la puerta, por donde entran los pedidos y salen los platos. Y el cocinero sigue una **receta** escrita en un papel que también está sobre la mesa, junto a los ingredientes.

Cada pieza de la cocina tiene su pareja en el computador. El cocinero es el procesador; lo que tiene en las manos son sus registros; la mesa es la memoria principal; la despensa es el almacenamiento; el pasillo son los buses; la puerta son los dispositivos de entrada y salida. Y la receta sobre la mesa es el programa, guardado en la misma memoria que los datos: esa idea tiene nombre propio y fecha, 1945, y es la tercera sección.

La analogía también enseña lo que más importa de la arquitectura de hoy: **las distancias**. El cocinero pica en un segundo, pero ir a la despensa le toma minutos. El procesador hace una suma en un cuarto de nanosegundo, pero traer un dato de la memoria principal le toma unos sesenta: 246 veces más. Medio curso trata de cómo esconder esa diferencia.

## Las piezas: procesador, memoria principal, almacenamiento, buses y dispositivos

Abre un portátil o un teléfono y verás una placa con unos pocos chips grandes y muchos pequeños. Las piezas que importan son cinco.

El **procesador** o **CPU** (*Central Processing Unit*, unidad central de procesamiento) es el chip que ejecuta las instrucciones. Por dentro tiene varios **núcleos** (*cores*), cada uno un procesador completo; dentro de cada núcleo, unos pocos **registros** (*registers*), las celdas de trabajo donde están los números con los que se calcula en este instante, y la **ALU** (*Arithmetic Logic Unit*, unidad aritmético-lógica), el circuito que suma, resta y compara. Junto a los núcleos hay una o varias **memorias caché** (*cache*), pequeñas y rapidísimas, que guardan copias de lo que se usó hace poco.

La **memoria principal** o **RAM** (*Random Access Memory*, memoria de acceso aleatorio) guarda los programas que están corriendo y sus datos. Es mucho más grande que la caché (8, 16 o 32 GB en un portátil) y mucho más lenta. Y es **volátil**: al apagar el equipo se borra. «Acceso aleatorio» quiere decir que leer cualquier posición cuesta lo mismo, sin recorrer las anteriores.

El **almacenamiento** (*storage*) guarda los archivos cuando el equipo está apagado: hoy, casi siempre, un **SSD** (*Solid-State Drive*, unidad de estado sólido), hecho con memoria flash, y a veces todavía un **disco duro** (*hard disk drive*, HDD), con platos magnéticos que giran. Es enorme y barato por cada gigabyte, pero lento: el procesador nunca ejecuta un programa directamente desde ahí; primero lo copia a la RAM.

Los **buses** (*buses*) son los caminos por los que viajan los datos entre las piezas: el bus de memoria entre el procesador y la RAM, y **PCIe** (*Peripheral Component Interconnect Express*, interconexión exprés de componentes periféricos) y **USB** (*Universal Serial Bus*, bus serie universal) hacia los demás. Por un bus viajan tres cosas: la **dirección** (*address*) de lo que se pide, el **dato** y unas señales de **control** que dicen si se lee o se escribe.

Los **dispositivos de entrada y salida** (*input/output devices*, E/S) son todo lo demás: teclado, pantalla, tarjeta de red, cámara y la **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico), un procesador especializado en hacer la misma cuenta sobre millones de datos a la vez.

*Diagrama: **Las cinco piezas del computador y su pareja en la cocina.** A la izquierda, el procesador, con sus núcleos, sus registros, su ALU y la caché; en el centro, la memoria principal; a la derecha, el almacenamiento. Abajo, los dispositivos de entrada y salida. Las líneas son los buses: el bus de memoria, grueso, une el procesador con la RAM, y PCIe y USB llevan a los demás. Abajo, cuánto tarda cada memoria en responder y cuánto guarda: cuanto más lejos del núcleo, más grande y más lenta.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-diagrama-1))

Las cifras de la figura son las latencias de referencia del curso, medidas en un procesador de escritorio, un Intel Core i7-6700, a 4 GHz, su frecuencia turbo (la base es 3,4 GHz; el [capítulo 5](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html) explica el reloj): un registro responde en 0,25 ns (un **nanosegundo**, *nanosecond*, es una milmillonésima de segundo), la caché en 1 a 10,5 ns según el nivel, la RAM en 61,5 ns, un SSD en 75 µs (microsegundos, millonésimas de segundo) y un disco duro en unos 8 ms. Del registro al disco hay un factor de 32 millones. De dónde sale cada cifra está en el [capítulo 11](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html).

> **Laboratorio interactivo: Recorrido por una placa: toca cada pieza y mira qué hace, cuánto tarda en responder y cuánto guarda**
>
> Toca una pieza de la placa (o elígela en la lista) y lee qué hace, cuál es su pareja en la cocina, cuánto tarda en responder y cuánto guarda. Las dos barras de abajo comparan todas las memorias en escala logarítmica: cada marca es diez veces más que la anterior. Mueve la frecuencia del procesador y mira cuántos ciclos de reloj pierde el núcleo esperando a cada pieza: ¿cuántas sumas podría haber hecho mientras llega un dato de la RAM?
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-lab-1

## La máquina de von Neumann (1945): el programa también es un dato

Las primeras computadoras electrónicas se programaban con las manos. Para cambiar el cálculo que hacía la **ENIAC** (*Electronic Numerical Integrator and Computer*, integrador y computador numérico electrónico), la gran calculadora de tubos de vacío que la última sección presenta, había que desconectar y volver a conectar cables y mover interruptores, un trabajo de días. El programa estaba **en el cableado**, fuera de la memoria.

En junio de 1945, John von Neumann, matemático del Instituto de Estudios Avanzados de Princeton, escribió el *First Draft of a Report on the EDVAC*, un borrador sobre la **EDVAC** (*Electronic Discrete Variable Automatic Computer*, computador automático electrónico de variables discretas), la computadora que el equipo de la ENIAC, encabezado por J. Presper Eckert y John Mauchly, quería construir después. El borrador describía una máquina con cinco partes: una unidad aritmética, una unidad de control, una memoria, la entrada y la salida. Y proponía algo decisivo: guardar las **instrucciones en la misma memoria que los datos**, codificadas como números.

Esa es la **arquitectura de von Neumann** (*von Neumann architecture*), o máquina de **programa almacenado** (*stored-program computer*). Como el programa es un dato, cambiarlo es escribir en la memoria, no recablear. Un programa puede cargar otro desde el disco, un compilador puede escribir un programa como salida y el sistema operativo puede tener cien programas en memoria a la vez. El nombre es injusto: la idea salió del trabajo conjunto con Eckert y Mauchly, y Alan Turing ya la tenía en su máquina universal de 1936. La primera máquina que ejecutó un programa guardado en su memoria fue la Manchester Baby, en junio de 1948.

*Diagrama: **El programa de la lista dentro de una máquina de von Neumann.** A la izquierda, el procesador: la unidad de control con el **contador de programa** (*program counter*, PC), la ALU y los registros que usa el programa (`a0` con la dirección de la lista, `a1` con cuántos elementos quedan, `a2` con el total y `t0` para el número leído). A la derecha, una sola memoria. Arriba, desde la dirección 0x00, las ocho instrucciones del programa, cada una de 4 bytes; abajo, desde la 0x100, los cinco números de la lista. Para la memoria las dos zonas son iguales: números. El bus que las une lleva la dirección, el dato y el control.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-diagrama-2))

En el computador del curso el programa de la lista ocupa ocho palabras de memoria, desde la dirección 0x00 hasta la 0x1C, y la lista ocupa cinco palabras desde la 0x100. (El prefijo `0x` marca un número en **hexadecimal**, base 16; el [capítulo 2](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html) lo explica.) Para la memoria no hay diferencia entre una zona y otra: la palabra 0x0C guarda el número `00560633`, que el procesador interpreta como la instrucción «suma `t0` al total», y la palabra 0x108 guarda el número 1, que el programa interpreta como un elemento de la lista. Lo que separa una instrucción de un dato es cómo se usa.

¿Cómo ejecuta el procesador lo que hay en memoria? Con un ciclo que repite sin parar. El **contador de programa** (PC) es un registro que guarda la dirección de la próxima instrucción. En cada vuelta, el procesador:

1. **Busca** (*fetch*) la instrucción en la dirección que dice el PC.
2. La **decodifica** (*decode*): mira qué operación es y qué registros usa.
3. La **ejecuta** (*execute*): la ALU hace la cuenta.
4. **Accede a la memoria** (*memory access*) si la instrucción lee o escribe un dato.
5. **Escribe** el resultado en un registro (*write back*, escritura de vuelta), y el PC avanza a la siguiente instrucción, o salta a otra si la instrucción es un salto.

*Diagrama: **El ciclo de instrucción, con `lw t0, 0(a0)`.** Cuatro participantes: la unidad de control con el PC, la memoria, el banco de registros y la ALU. ① El PC, en 0x08, pide esa palabra a la memoria. ② La memoria devuelve `00052283`. ③ La unidad de control la decodifica: es una carga, el destino es `t0` y la dirección se calcula con `a0`. ④ El banco de registros entrega `a0` = 0x100. ⑤ La ALU suma 0x100 + 0. ⑥ La memoria devuelve lo que hay en 0x100: el 3, primer elemento de la lista. ⑦ El 3 se escribe en `t0` y el PC pasa a 0x0C. A la derecha, las cinco fases, con las siglas inglesas que el capítulo 8 usará: IF (*instruction fetch*, búsqueda), ID (*instruction decode*, decodificación), EX (*execute*, ejecución), MEM (*memory access*, acceso a memoria) y WB (*write back*, escritura).* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-diagrama-3))

El programa de la lista, ejecutado completo con cinco números, hace dar a este ciclo **33 vueltas**: 33 instrucciones, contando la última, que detiene la máquina. El [capítulo 8](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html) construye el circuito que da esas vueltas, y el [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html) lo convierte en una línea de montaje.

El diseño de von Neumann tiene un precio que se paga hasta hoy. Instrucciones y datos pasan por el mismo camino entre el procesador y la memoria, y ese camino es mucho más lento que el procesador. John Backus lo llamó en 1977 el **cuello de botella de von Neumann** (*von Neumann bottleneck*). Las cachés, que separan una para instrucciones y otra para datos, son la respuesta moderna, y la [parte 3](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html) del curso las estudia.

## Las capas de abstracción: de la app al lenguaje, al ensamblador, a la microarquitectura y al transistor

Nadie diseña un computador pensando en mil millones de transistores a la vez, ni escribe una hoja de cálculo pensando en electrones. Se trabaja por **capas de abstracción** (*abstraction layers*): cada capa ofrece a la de arriba un conjunto de operaciones y esconde cómo las cumple con la de abajo. Quien programa en Python no necesita saber cómo se suma en binario; quien diseña el sumador no necesita saber qué programa lo usa.

*Diagrama: **La línea `total += x` en cada capa.** De arriba abajo: la aplicación (una hoja de cálculo que suma una columna); el lenguaje de alto nivel (`total += x`); el código de bytes de Python (cuatro instrucciones de una máquina virtual); la arquitectura del conjunto de instrucciones (`add a2, a2, t0`) y su código de máquina (`00560633`, 32 bits); la microarquitectura (el banco de registros, la ALU con la operación suma y el camino de vuelta); los circuitos lógicos (un sumador hecho de compuertas), y los transistores. A la derecha, el capítulo del curso donde se estudia cada capa.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-diagrama-4))

Sigue la línea `total += x` hacia abajo.

**Lenguaje de alto nivel.** En Python, `total += x` dice qué se quiere sin decir dónde están los números ni cómo se suman. Es la capa donde trabaja la mayoría de quienes programan.

**Código de bytes.** Python no le habla al procesador directamente. CPython, el intérprete que se descarga de python.org, traduce primero el programa a **código de bytes** (*bytecode*), las instrucciones de una máquina virtual inventada para Python. `total += x` se vuelve cuatro: cargar `total`, cargar `x`, sumar y guardar en `total`. Después, un programa escrito en C y ya traducido a código de máquina, el intérprete, ejecuta esas instrucciones una por una.

**Arquitectura del conjunto de instrucciones.** Un compilador de un lenguaje como C traduciría la misma suma, en cambio, a una instrucción del procesador: `add a2, a2, t0`, «suma los registros `a2` y `t0` y deja el resultado en `a2`». Esa forma escrita para personas es el **lenguaje ensamblador** (*assembly language*), y el conjunto de instrucciones que un procesador entiende es su **ISA** (*Instruction Set Architecture*, arquitectura del conjunto de instrucciones). El curso usa **RV32I**, la base de 32 bits de **RISC-V**, una ISA abierta de tipo RISC (*Reduced Instruction Set Computer*, computador con conjunto de instrucciones reducido: pocas instrucciones, simples y del mismo tamaño) que nació en la Universidad de California en Berkeley en 2010.

**Código de máquina.** El ensamblador convierte cada instrucción en un número de 32 bits: `add a2, a2, t0` es `00560633` en hexadecimal, y en binario `0000000 00101 01100 000 01100 0110011`. Cada grupo de bits es un campo: qué operación, qué registros. Es lo que de verdad está en la memoria, en la dirección 0x0C.

**Microarquitectura.** El procesador lee esos bits y enciende los caminos que hacen falta: saca `a2` y `t0` del banco de registros, le dice a la ALU que sume (con el código de control `0010`, el de la suma en la ALU del curso) y escribe el resultado de vuelta en `a2`.

**Circuitos lógicos y transistores.** La ALU suma con un sumador de 32 bits, hecho de compuertas lógicas, y cada compuerta, de unos pocos transistores que funcionan como interruptores. Ahí termina la bajada: un transistor deja pasar la corriente o no, y eso es un 1 o un 0.

> **Laboratorio interactivo: Baja de capa: una línea de Python vista como código de bytes, como ensamblador y como bits**
>
> Toca una línea del programa de Python y mira qué instrucciones de código de bytes y de ensamblador RV32I le corresponden. Después toca una instrucción de ensamblador para ver sus 32 bits partidos en campos, cada uno con su color y su significado. Cambia entre binario y hexadecimal. ¿Qué línea de Python produce más instrucciones de máquina? ¿Dónde aparece el −1 de `addi a1, a1, -1` en los bits?
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-lab-2

Dos detalles de la bajada merecen atención. El primero: el ensamblador del curso no es lo que hace CPython. CPython interpreta el código de bytes, y cada instrucción de bytes le cuesta al procesador decenas de instrucciones de máquina. La traducción directa a RV32I es la que haría un compilador; por eso Python es cómodo y C es rápido, y las dos formas de llegar a la máquina, compilar e interpretar, se estudian en [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

El segundo: entre la aplicación y el procesador hay otra capa que la figura deja al costado, el **sistema operativo** (*operating system*), que reparte el procesador y la memoria entre los programas y habla con los dispositivos. El hardware le da las herramientas para hacerlo (capítulo 13), y el resto está en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

### Práctica (en la terminal): Mira el código de bytes del programa de la lista

Vas a guardar el programa de la lista en un archivo y a pedirle a Python que muestre su código de bytes con el módulo `dis`, que viene incluido. Necesitas Python 3 instalado.

1. En una carpeta cualquiera, guarda estas líneas como `lista.py`:

```
lista = [3, 7, 1, 9, 5]
total = 0
for x in lista:
    total += x        # total = 25
print(total)
```

2. En una terminal abierta en esa carpeta, ejecútalo y después desensámblalo:

```
# Windows (PowerShell)
python lista.py
python -m dis lista.py

# macOS y Linux
python3 lista.py
python3 -m dis lista.py
```

**Qué observar:** el programa imprime 25. En el código de bytes, el número de la izquierda es la línea de Python de la que sale cada instrucción. Busca la línea 4: son las cuatro instrucciones de `total += x`, `LOAD_NAME` (total), `LOAD_NAME` (x), `BINARY_OP` con `+=` y `STORE_NAME` (total), más el `JUMP_BACKWARD` que vuelve al `for` (a `FOR_ITER`); el laboratorio cuenta las cinco. La segunda columna es la posición de cada instrucción en bytes. Con otra versión de Python los nombres pueden cambiar (estos son los de 3.12): el código de bytes no es un contrato público, la ISA sí. Desde Python 3.13, `dis` muestra etiquetas de salto en lugar de posiciones; para verlas, agrega `--show-offsets` (`python -m dis --show-offsets lista.py`).

## Arquitectura frente a microarquitectura: el contrato y la implementación

En 1964, IBM presentó el System/360, una familia de computadoras de tamaños y precios muy distintos que podían ejecutar **los mismos programas**. Para lograrlo, Gene Amdahl, Gerrit Blaauw y Frederick Brooks separaron dos cosas que hasta entonces iban juntas, y llamaron **arquitectura** a la primera: lo que el programador ve.

- La **arquitectura**, o ISA, es el **contrato**: qué instrucciones hay, qué hace cada una, cuántos registros, cómo se codifican, cómo se direcciona la memoria. Un programa escrito para una ISA funciona en cualquier procesador que la cumpla.
- La **microarquitectura** (*microarchitecture*) es la **implementación**: cuántas etapas tiene la línea de montaje, cuántas instrucciones se ejecutan a la vez, de qué tamaño es la caché, cómo se predicen los saltos. Dos procesadores con la misma ISA pueden tener microarquitecturas muy distintas, y uno puede ser diez veces más rápido que el otro.

> **Imagínalo así.** Un enchufe es un contrato: la forma de las patas, el voltaje y la frecuencia. Cualquier aparato que lo cumpla funciona en cualquier pared, y a nadie le importa si la electricidad viene de una represa o de paneles solares. La ISA es el enchufe; la microarquitectura es la central.

Hoy hay tres familias de ISA que importan. **x86-64**, la de casi todos los computadores de escritorio y los servidores, la implementan Intel (sus procesadores Core y Xeon) y AMD (los Ryzen y EPYC, de la microarquitectura Zen). **ARM** de 64 bits (ARMv8-A y ARMv9-A), la de casi todos los teléfonos, la implementan Apple en sus chips de la serie M y A, Qualcomm en los Snapdragon y la propia Arm en sus diseños Cortex. Y **RISC-V**, abierta y sin licencias, la implementan empresas como SiFive y cada vez más microcontroladores y aceleradores. El computador del curso también la implementa: su contrato es RV32I, y su microarquitectura cambia del capítulo 8 al 9 y al 12 sin que el programa de la lista cambie un solo bit.

*Diagrama: **Tres contratos, muchas implementaciones.** Arriba, en azul, tres ISA: x86-64, ARM de 64 bits y RISC-V. Debajo de cada una, procesadores reales que la cumplen, con microarquitecturas distintas. A la derecha, el computador del curso: un solo contrato, RV32I, y tres implementaciones que el curso construye, de un ciclo (capítulo 8), segmentada (capítulo 9) y con caché (capítulo 12). Una línea separa lo que ve el programa, arriba, de lo que solo ve quien diseña el chip, abajo.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-diagrama-5))

La separación funciona en los dos sentidos. Un programa compilado para x86-64 en 2005 todavía corre en un procesador de 2026, mucho más rápido y con otra microarquitectura. Y cuando Apple pasó sus Mac de x86-64 a ARM, en 2020, tuvo que traducir los programas viejos, porque cambiar de ISA rompe el contrato. El [capítulo 6](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html) estudia la ISA a fondo, y los [capítulos 8 a 10](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html), la microarquitectura.

## Historia breve: ENIAC, el transistor, el circuito integrado, el microprocesador 4004 y la ley de Moore

**ENIAC (1945).** La ENIAC, de la Universidad de Pensilvania, fue terminada a fines de 1945 y presentada en febrero de 1946. Tenía unos 17.500 tubos de vacío, pesaba unas 30 toneladas y hacía 5.000 sumas por segundo. La programaban, recableándola, seis matemáticas: Kay McNulty, Betty Jennings, Betty Snyder, Marlyn Wescoff, Fran Bilas y Ruth Lichterman. Los tubos de vacío funcionaban como interruptores, pero eran grandes, calientes y se quemaban seguido.

**El transistor (1947).** En diciembre de 1947, John Bardeen y Walter Brattain, del grupo de William Shockley en los Laboratorios Bell, mostraron el primer **transistor** (*transistor*), un interruptor de material semiconductor, sin vacío ni filamento. Los tres recibieron el premio Nobel de Física en 1956. El transistor que se usa hoy, el transistor MOS o **MOSFET** (*metal-oxide-semiconductor field-effect transistor*, transistor de efecto de campo de metal, óxido y semiconductor), es de 1959, también de los Laboratorios Bell. El capítulo 3 lo abre.

**El circuito integrado (1958).** En 1958, Jack Kilby, en Texas Instruments, fabricó varios componentes en un solo trozo de semiconductor: el **circuito integrado** (*integrated circuit*). En 1959, Robert Noyce, en Fairchild, lo hizo en silicio y plano, de una forma que se podía fabricar en serie. Desde entonces los transistores se «imprimen» por miles de millones, con luz, sobre obleas de silicio.

**El microprocesador (1971).** En noviembre de 1971, Intel puso a la venta el **4004**, el primer **microprocesador** (*microprocessor*) comercial: un procesador completo en un solo chip, de 4 bits, con unos 2.300 transistores y un reloj de 740 kHz. Lo diseñaron Federico Faggin, Ted Hoff, Stanley Mazor y Masatoshi Shima para una calculadora de la empresa japonesa Busicom.

**La ley de Moore (1965).** En 1965, Gordon Moore, que después fundaría Intel con Noyce, observó en la revista *Electronics* que el número de componentes que convenía poner en un chip se duplicaba cada año, y predijo que seguiría así por una década. En 1975 corrigió el ritmo a cada dos años. No es una ley de la naturaleza, sino una tendencia que la industria convirtió en meta, y se cumplió por medio siglo: de los 2.300 transistores del 4004 a los 134.000 millones del Apple M2 Ultra, de 2023, hay un factor de casi 60 millones, unas 26 duplicaciones en 52 años.

*Diagrama: **La ley de Moore en ocho procesadores.** El eje horizontal son los años, de 1970 a 2025, y el vertical, el número de transistores en **escala logarítmica**: cada línea horizontal es diez veces la anterior. Los puntos son el Intel 4004 (1971), el 8086 (1978), el 80386 (1985), el 80486 (1989), el Pentium (1993), el Pentium 4 (2000), el Apple M1 (2020) y el Apple M2 Ultra (2023). La línea punteada duplica cada dos años desde el 4004: los puntos la siguen de cerca durante cincuenta años.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html#01-diagrama-6))

Durante décadas, más transistores trajeron también más velocidad: los relojes subieron de kilohercios a megahercios y a gigahercios. Hacia 2005 la frecuencia dejó de subir, por el calor, y los transistores de sobra se usaron para poner varios núcleos en un chip. Por qué pasó eso es el tema del [capítulo 14](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html).

## Leer la ficha técnica de un equipo: núcleos, gigahercios, caché, RAM y SSD

Con estas piezas ya se puede leer la ficha de un portátil. Una típica dice algo así: «Procesador de 8 núcleos (4 de rendimiento y 4 de eficiencia), hasta 4,5 GHz, 16 MB de caché; 16 GB de RAM DDR5; SSD NVMe de 512 GB». Cada dato es una pieza de la figura del principio.

- **Núcleos e hilos.** Cada núcleo ejecuta un programa por su cuenta. Muchos procesadores muestran dos **hilos** (*threads*) por núcleo, porque un núcleo puede alternar entre dos programas para no quedarse quieto mientras espera a la memoria (capítulo 10). Los diseños híbridos mezclan núcleos grandes y rápidos con núcleos pequeños que gastan poca energía (capítulo 14).
- **Gigahercios.** La **frecuencia de reloj** (*clock rate*) dice cuántos pulsos da el reloj del procesador por segundo: 4,5 GHz son 4.500 millones. No dice cuántas instrucciones hace: eso depende también de la microarquitectura, y el capítulo 8 lo convierte en una ecuación. Por eso un procesador de 3 GHz puede ganarle a uno de 4 GHz. El «hasta» importa: es la frecuencia máxima por un rato, con pocos núcleos trabajando.
- **Caché.** Los megabytes que anuncia la ficha suelen ser la caché más grande, la de nivel 3, que comparten los núcleos; cada núcleo tiene además las suyas, más pequeñas y rápidas (capítulos 11 y 12).
- **RAM.** Cuántos gigabytes de memoria principal hay y de qué generación: **DDR** (*Double Data Rate*, doble tasa de datos) 4 o 5. Si los programas abiertos no caben, el sistema usa el SSD como memoria de reserva y todo se vuelve lento.
- **SSD.** Cuánto se guarda y por qué bus se conecta: **NVMe** (*Non-Volatile Memory Express*, memoria no volátil exprés) va por PCIe y es varias veces más rápido que uno **SATA** (*Serial ATA*, ATA serie), la conexión heredada de los discos duros; ATA es *AT Attachment*, la conexión de discos del IBM PC AT.
- **Arquitectura.** Muchas fichas no lo dicen, pero importa: x86-64 o ARM. Decide qué programas corren sin traducción.

### Práctica (en la terminal): Mira qué procesador y cuánta memoria tiene tu equipo

Vas a preguntarle al sistema operativo por el procesador, la memoria y el almacenamiento de tu propio equipo. Todos los comandos son de solo lectura.

```
# Windows (PowerShell)
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed, L2CacheSize, L3CacheSize
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, BusType, Size
$env:PROCESSOR_ARCHITECTURE

# macOS
sysctl -n machdep.cpu.brand_string hw.memsize
sysctl hw.physicalcpu hw.logicalcpu
system_profiler SPHardwareDataType SPStorageDataType
uname -m

# Linux
lscpu
free -h
lsblk -d -o NAME,ROTA,SIZE,MODEL
uname -m
```

1. Anota el modelo del procesador, cuántos núcleos físicos y cuántos lógicos (hilos) tiene, y su frecuencia.
2. Anota cuánta RAM hay (en Windows, `Capacity` está en bytes, por módulo; en macOS, `hw.memsize` también está en bytes) y qué almacenamiento.
3. Compara con la ficha técnica de la sección: ¿qué dato de la ficha no aparece en tu equipo, o aparece con otro nombre?

**Qué observar:** el número de núcleos, la frecuencia y la arquitectura. Si los núcleos lógicos son el doble que los físicos, tu procesador ejecuta dos hilos por núcleo. La arquitectura aparece como `AMD64` o `x86_64` (las dos son x86-64) o como `ARM64`, `arm64` o `aarch64` (ARM de 64 bits). En Windows, `MaxClockSpeed` está en megahercios y los tamaños de caché, en kilobytes; en Linux, `ROTA` vale 1 si el disco gira (un disco duro) y 0 si es un SSD. En un Mac con chip Apple, `machdep.cpu.brand_string` dice solo el nombre del chip, por ejemplo «Apple M1».

> **Un caso real.** En 2020 Apple anunció que sus Mac dejarían los procesadores Intel, de ISA x86-64, por chips propios de ISA ARM. Los programas ya instalados no podían correr tal cual: sus instrucciones eran de otro contrato. La solución fue Rosetta 2, un traductor que convierte el código de máquina x86-64 en código ARM la primera vez que se abre un programa y guarda la traducción. Para la persona que usa el Mac, la app se abría igual; por debajo, una capa nueva tapaba el cambio de ISA. Es la idea de este capítulo vista en el mercado: mientras el contrato de arriba se mantenga, la de abajo se puede cambiar entera.

> **En la práctica.** **Dónde viven estas capas en tu trabajo.** Cuando un equipo de desarrollo elige una imagen de servidor en la nube, elige una ISA: las instancias con procesadores ARM, como las Graviton de AWS (*Amazon Web Services*, la nube de Amazon), suelen costar menos por la misma potencia, pero exigen programas compilados para ARM. Cuando un programa en Python va lento, la primera pregunta es en qué capa se pierde el tiempo: en el intérprete, que ejecuta muchas instrucciones de máquina por cada instrucción de bytes, o en la memoria, esperando datos. Bibliotecas como NumPy son rápidas porque bajan el trabajo a código de máquina compilado y recorren la memoria en orden. Medir eso es la última práctica del [capítulo 1 de Algoritmos](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html).

## La idea clave

Un computador tiene cinco piezas: el **procesador**, que ejecuta instrucciones con sus registros y su ALU; la **memoria principal**, rápida y volátil; el **almacenamiento**, grande y lento; los **buses**, que las unen, y los **dispositivos** de entrada y salida. Desde 1945 el programa se guarda en la misma memoria que los datos, y el procesador lo ejecuta con un ciclo sin fin: buscar, decodificar, ejecutar, acceder a memoria y escribir. Entre la línea `total += x` y los transistores hay capas: el lenguaje, el código de bytes o el compilador, la **ISA** (`add a2, a2, t0`, el número `00560633`), la **microarquitectura**, las compuertas y los transistores. El computador es una pila de abstracciones: cada capa ofrece un contrato a la de arriba y esconde cómo lo cumple.

## Pruébate

### Pruébate

- **En la analogía de la cocina, ¿qué son la mesa, la despensa y el pasillo?**
  Respuesta: La mesa es la memoria principal (RAM), la despensa es el almacenamiento (SSD o disco) y el pasillo son los buses. El cocinero es el procesador, y lo que tiene en las manos, sus registros.
- **¿Qué cambió la idea del programa almacenado de 1945?**
  Respuesta: Que las instrucciones se guardan en la misma memoria que los datos, como números. Cambiar de programa pasó a ser escribir en memoria, no recablear, y un programa pudo cargar, crear o traducir otros programas.
- **¿Qué guarda el contador de programa y qué le pasa al final de cada instrucción?**
  Respuesta: La dirección de la próxima instrucción. Al terminar, avanza a la siguiente (4 bytes más en RV32I) o, si la instrucción es un salto tomado, pasa a la dirección de destino.
- **¿En qué capa está `add a2, a2, t0`, y en cuál `00560633`?**
  Respuesta: Las dos son la misma instrucción de la ISA RV32I: la primera, escrita en lenguaje ensamblador, para personas; la segunda, su código de máquina de 32 bits en hexadecimal, lo que de verdad está en la memoria.
- **Dos procesadores ejecutan los mismos programas, pero uno es mucho más rápido. ¿Qué comparten y en qué se diferencian?**
  Respuesta: Comparten la arquitectura (la ISA, el contrato) y se diferencian en la microarquitectura (la implementación): la línea de montaje, la caché, cuántas instrucciones ejecutan a la vez.
- **Si la RAM responde en 61,5 ns, ¿cuántos ciclos espera un procesador de 4 GHz por un dato que no está en ninguna caché?**
  Respuesta: 246: a 4 GHz un ciclo dura 0,25 ns, y 61,5 / 0,25 = 246. En ese tiempo el núcleo podría haber hecho cientos de sumas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la frecuencia turbo de un procesador no se sostiene mucho tiempo, y qué tiene que ver con su TDP (*thermal design power*, potencia de diseño térmico)?
   Pista: busca «turbo boost power limits PL1 PL2».
2. ¿Qué diferencia hay entre la arquitectura de von Neumann y la arquitectura Harvard, y dónde se usa todavía la segunda?
   Pista: busca «Harvard architecture microcontroller».
3. ¿Qué se mide en los «nanómetros» de un proceso de fabricación (por ejemplo, «3 nm»), y por qué hoy ya no es el largo de ninguna pieza del transistor?
   Pista: busca «process node naming marketing».
4. ¿Qué es la memoria flash NAND y por qué un SSD se desgasta con las escrituras?
   Pista: busca «NAND flash program erase cycles».
5. ¿Qué programa ejecutó la Manchester Baby en junio de 1948, y cómo guardaba los bits su memoria, el tubo de Williams?
   Pista: busca «Manchester Baby first program Williams tube».

## Para saber más

### Para saber más

- [First Draft of a Report on the EDVAC](https://web.mit.edu/sts.035/www/PDFs/edvac.pdf) · el borrador de von Neumann de 1945, en inglés
- [The Silicon Engine](https://www.computerhistory.org/siliconengine/) · la historia del transistor, el circuito integrado y el microprocesador, año por año, del Computer History Museum, en inglés
- [Transistores por microprocesador](https://ourworldindata.org/grapher/transistors-per-microprocessor) · el gráfico interactivo de la ley de Moore de Our World in Data, en inglés
- [Especificaciones de RISC-V](https://riscv.org/specifications/ratified/) · los manuales oficiales de la ISA que usa el computador del curso, en inglés
