---
titulo: "Circuitos secuenciales: el reloj y la memoria"
curso: "Arquitectura del computador"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Circuitos secuenciales: el reloj y la memoria

*La unidad aritmético-lógica (ALU) del capítulo 4 sabe sumar, pero olvida el resultado en cuanto cambian sus entradas. Este capítulo le da memoria al computador del curso: un lazo de dos compuertas que guarda un bit, un reloj que pone a todo el circuito de acuerdo, registros, el contador que recorre el programa, una máquina de estados que controla el semáforo del cruce de Centro y las celdas de SRAM y DRAM con que se construyen las memorias reales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html.

El material de Computación está en proceso de curado: puede tener errores.

## Recordar con un lazo: el cerrojo SR

El programa de la lista suma 3, 7, 1, 9 y 5. La ALU (*arithmetic logic unit*, unidad aritmético-lógica) del capítulo 4 sabe hacer cada suma, pero no puede hacer el programa: cuando llega el 9, alguien tiene que recordar que el total iba en 11, y cuando sale el 20, alguien tiene que guardarlo para la vuelta siguiente. Un circuito combinacional no recuerda nada; su salida depende solo de las entradas de ahora. Hace falta otro tipo de circuito.

> **Imagínalo así.** Compara un timbre con un interruptor de luz. Mientras aprietas el timbre, suena; cuando lo sueltas, se calla: no recuerda que lo apretaste. El interruptor de luz, en cambio, lo empujas una vez y la luz **se queda** encendida hasta que lo empujes al otro lado. El interruptor tiene memoria: su estado depende de lo que le hiciste antes, no de lo que le estás haciendo ahora. Para que un circuito electrónico se comporte como el interruptor y no como el timbre, basta un truco: que su salida vuelva a entrar en él.

Un **circuito secuencial** (*sequential circuit*) es uno cuya salida depende de las entradas y también de su **estado** (*state*), lo que guarda de antes. El ingrediente que lo hace posible es la **realimentación** (*feedback*): un lazo en el que la salida de una compuerta vuelve, directa o indirectamente, a su propia entrada.

El circuito de memoria más simple es el **cerrojo SR** (*SR latch*), con dos compuertas NOR cruzadas: la salida de cada una es una de las entradas de la otra. Las entradas libres se llaman S, de *set* (poner en 1), y R, de *reset* (poner en 0), y las salidas son $Q$ y su negación $Q'$. Recuerda que una NOR da 1 solo si sus dos entradas son 0.

- **S = 1, R = 0**: la NOR de abajo recibe un 1 y da $Q' = 0$; ese 0 llega a la NOR de arriba, que con R = 0 tiene sus dos entradas en 0 y da $Q = 1$. El cerrojo queda en 1.
- **S = 0, R = 0**: es el caso interesante. Si $Q$ valía 1, entra a la NOR de abajo y la mantiene en 0, y ese 0 mantiene a la de arriba en 1. El lazo se sostiene solo: el cerrojo **guarda** el bit. Si valía 0, el mismo razonamiento lo mantiene en 0.
- **S = 0, R = 1**: la NOR de arriba da $Q = 0$ y el cerrojo queda en 0.
- **S = 1, R = 1**: las dos NOR dan 0, y $Q$ y $Q'$ dejan de ser opuestos. Peor: si después S y R vuelven a 0 al mismo tiempo, las dos compuertas intentan cambiar a la vez y el lazo puede **oscilar** o quedar un rato en un valor intermedio. Por eso esta combinación se considera prohibida.

*Diagrama: **El cerrojo SR con dos NOR.** A la izquierda, el circuito guardando un 1 después de un *set*: S = 0, R = 0, $Q = 1$ (cable azul) y $Q' = 0$. Los cables que cruzan en el medio son el lazo: $Q$ entra a la NOR de abajo y $Q'$ a la de arriba. A la derecha, la tabla: S = 1 pone $Q$ en 1, R = 1 lo pone en 0, los dos en 0 guardan el valor anterior y los dos en 1 están prohibidos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-diagrama-1))

El primer circuito de este tipo, con tubos de vacío, lo describieron William Eccles y F. W. Jordan en 1918, y por eso al cerrojo también se le llama ***flip-flop* de Eccles-Jordan**. Es la unidad mínima de memoria: un bit que se queda donde lo pusiste mientras haya energía.

> **Laboratorio interactivo: Cerrojo en cámara lenta: activa S y R y mira cómo el lazo retiene el bit**
>
> Activa S o R con los botones y avanza de a un retardo de compuerta con «Paso», o deja correr el tiempo. Cada compuerta recalcula su salida en cada paso con lo que había en sus entradas en el paso anterior. Mira el diagrama de tiempos de abajo: después de soltar S, $Q$ sigue en 1. Al final, prueba el caso prohibido: S y R en 1 y después los dos en 0 a la vez.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-lab-1

### Práctica (en el navegador): Un cerrojo hecho con NAND en el simulador de Falstad

El simulador de circuitos de Paul Falstad es gratuito y no pide registro. Abre su [cerrojo SR](https://www.falstad.com/circuit/e-nandff.html), que en lugar de dos NOR usa dos NAND.

1. Haz clic en la entrada *set* y mira las salidas.
2. Haz clic otra vez en *set* para soltarla y mira si $Q$ cambia.
3. Repite con la entrada *reset*.

**Qué observar:** con NAND las entradas funcionan al revés que con NOR: el cerrojo se pone en 1 cuando *set* baja a 0, y guarda cuando las dos entradas están en alto. Después de soltar *set*, $Q$ se queda en 1: el lazo recuerda. Es el mismo circuito de la figura con las compuertas cambiadas por De Morgan.

## El reloj: un pulso que pone a todos de acuerdo

Un cerrojo guarda un bit, pero en un procesador hay miles de cerrojos y miles de caminos combinacionales entre ellos, cada uno con su propio retardo. Si cada cerrojo cambiara cuando le llegan sus entradas, el circuito sería un caos: algunos usarían valores viejos, otros valores nuevos y otros valores a medio calcular.

> **Imagínalo así.** En un bote de remo con ocho remeros, cada uno podría remar a su propio ritmo, y el bote avanzaría en zigzag. Por eso hay un timonel que marca el compás: todos meten el remo en el agua al mismo tiempo. Entre un golpe y otro, cada remero se prepara a su manera; lo que importa es que el golpe sea simultáneo. El reloj de un procesador es ese timonel.

El **reloj** (*clock*) es una señal que sube y baja con un ritmo fijo. El tiempo de una subida a la siguiente es el **periodo** (*period*), y cuántos periodos caben en un segundo es la **frecuencia** (*frequency*), que se mide en hercios: un procesador de 3,4 GHz tiene un reloj que hace 3.400 millones de ciclos por segundo, con un periodo de $1 / (3{,}4 \times 10^9)$ segundos, unos 294 picosegundos. El reloj nace de un cristal de cuarzo que vibra a una frecuencia estable y relativamente baja, y un circuito llamado **PLL** (*phase-locked loop*, lazo de enganche de fase) la multiplica hasta la frecuencia del procesador.

La regla que impone orden es esta: **los elementos de memoria solo cambian en un instante preciso del reloj**, normalmente el **flanco de subida** (*rising edge*), cuando la señal pasa de 0 a 1. Entre un flanco y el siguiente, los circuitos combinacionales tienen tiempo de calcular; en el flanco, todos los registros copian a la vez lo que calcularon. Es el **diseño síncrono** (*synchronous design*), y casi todos los procesadores lo usan.

*Diagrama: **Un flip-flop D y su reloj.** Arriba, el reloj, con flechas en los flancos de subida. En el medio, la entrada D, que cambia cuando quiere. Abajo, la salida Q, que solo copia el valor de D en cada flanco y lo mantiene hasta el siguiente. Las franjas claras alrededor de cada flanco son la ventana en la que D no debe cambiar: el tiempo de preparación antes y el de mantenimiento después. En el recuadro, la regla del reloj más rápido posible, con el sumador de 64 bits del capítulo 4 como ejemplo.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-diagrama-2))

El reloj no puede ir tan rápido como se quiera. Entre dos flancos, la señal tiene que salir de un registro, atravesar el circuito combinacional más lento que haya hasta el registro siguiente y llegar con un margen antes del flanco, el **tiempo de preparación** (*setup time*); y no puede cambiar enseguida después del flanco, durante el **tiempo de mantenimiento** (*hold time*). Por eso:

$$
T_{\text{reloj}} \;\ge\; t_{\text{registro}} + t_{\text{camino más lento}} + t_{\text{preparación}}.
$$

Aquí se juntan los capítulos 3 y 4. Si cada compuerta tarda 20 picosegundos y el camino más lento de un procesador fuera su sumador de 64 bits, en cascada tardaría $128 \times 20 = 2.560$ ps y el reloj no podría pasar de unos 390 MHz; con el árbol de prefijos, $14 \times 20 = 280$ ps, el reloj podría acercarse a los 3,6 GHz (sin contar los tiempos del registro). La velocidad de todo el procesador la decide su camino más lento. El capítulo 8 vuelve sobre esta cuenta, y el 9 la usa para justificar la segmentación (*pipeline*), la línea de montaje de instrucciones.

Si una señal cambia justo dentro de la ventana prohibida, el flip-flop puede quedar un rato en un valor intermedio, ni 0 ni 1, antes de decidirse: se llama **metaestabilidad** (*metastability*). Pasa sobre todo con señales que vienen de afuera, como una tecla, que no conocen el reloj del procesador, y por eso esas señales se hacen pasar por dos flip-flops seguidos antes de usarlas.

## El flip-flop D y el registro

Al cerrojo SR le faltan dos cosas para ser útil: evitar la combinación prohibida y obedecer al reloj. Las dos se resuelven agregando dos AND.

El **cerrojo D** (*D latch*) tiene una sola entrada de dato, D, y la entrada del reloj. Las AND mandan $S = D \cdot \text{reloj}$ y $R = D' \cdot \text{reloj}$ al cerrojo SR. Mientras el reloj vale 1, el cerrojo es **transparente** (*transparent*): Q sigue a D. Cuando el reloj baja a 0, las dos AND dan 0 y el cerrojo guarda el último valor. Como S y R nunca valen 1 a la vez, la combinación prohibida desaparece.

Pero un cerrojo transparente tiene un problema dentro de un procesador. Imagina el registro donde se guarda el total de la lista, conectado a la entrada de la ALU que suma 5. Mientras el reloj está en 1, el total nuevo pasaría por el cerrojo, volvería a la ALU, se le sumaría 5 otra vez, volvería al cerrojo… El resultado dependería de cuánto dura el pulso del reloj.

La solución es el **flip-flop D** (*D flip-flop*), que cambia solo en el **instante** del flanco. La versión clásica es la **maestro-esclavo** (*master-slave*): dos cerrojos D en serie, el primero (maestro) transparente cuando el reloj vale 0 y el segundo (esclavo) cuando vale 1. Mientras el reloj está en 0, el maestro escucha a D y el esclavo guarda; cuando el reloj sube, el maestro se cierra con el valor que tenía y el esclavo lo copia. La salida cambia una sola vez por ciclo, en el flanco de subida.

Un **registro** (*register*) son varios flip-flops D que comparten el reloj: ocho para un registro de 8 bits, 32 para uno de 32. Casi siempre tiene además una entrada de **carga** (*load* o *enable*): con un multiplexor del capítulo 4 delante de cada flip-flop, si la carga vale 1 el registro toma el dato nuevo en el flanco, y si vale 0 vuelve a guardar el que ya tenía.

*Diagrama: **Del cerrojo D al registro.** ① El cerrojo D: dos AND dejan pasar D y su negación hacia un cerrojo SR solo mientras el reloj vale 1. ② El flip-flop D maestro-esclavo: dos cerrojos en serie con el reloj invertido para el maestro; la salida cambia solo en el flanco de subida. ③ Un registro de 8 bits: ocho flip-flops con el mismo reloj y una señal de carga. Abajo, por qué el registro del total necesita un flip-flop y no un cerrojo transparente.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-diagrama-3))

Con registros, el computador del curso ya puede hacer el programa de la lista: un registro guarda el total, la ALU le suma el número siguiente y, en el flanco, el registro toma el resultado. Cinco flancos, cinco sumas: 3, 10, 11, 20 y 25.

## Contadores y el contador de programa

Un **contador** (*counter*) es un registro con un sumador que le suma 1 a su propio valor: en cada flanco, el registro toma «lo que tenía más 1». Es la combinación más simple de las dos mitades del curso hasta ahora: un circuito combinacional (el sumador) y uno secuencial (el registro) en un lazo. Un contador de 8 bits cuenta de 0 a 255 y vuelve a 0, porque el sumador desborda: es la aritmética modular del capítulo 2 hecha circuito.

El contador más importante del computador es el **contador de programa** (*program counter*, **PC**), el registro que guarda la dirección de la instrucción que se está ejecutando. En RISC-V, el conjunto de instrucciones del curso (capítulo 6), cada instrucción ocupa 4 bytes, así que el PC no suma 1 sino 4: después de la instrucción de la dirección 0x08 viene la de 0x0C. Y no siempre cuenta: cuando una instrucción salta, el PC tiene que tomar la dirección de destino. Por eso delante del registro hay un multiplexor que elige entre $\text{PC} + 4$ y el destino del salto.

*Diagrama: **El contador de programa del computador del curso.** A la izquierda, el circuito: el registro PC manda su valor a la memoria de instrucciones y a un sumador que calcula $\text{PC} + 4$; un multiplexor elige entre $\text{PC} + 4$ y el destino de un salto, y en el flanco siguiente el PC toma el valor elegido. A la derecha, el programa de la lista con sus direcciones, de 0x00 a 0x1C, y la vuelta de 0x04 a 0x18 que se repite cinco veces. Abajo, los valores del PC: 33 instrucciones en total, y 6 veces el multiplexor elige el destino.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-diagrama-4))

Siguiendo el PC se ve el programa entero. Empieza en 0x00 (`addi a2, x0, 0`, total = 0). Después recorre 0x04, 0x08, 0x0C, 0x10, 0x14 y 0x18 una vez por cada número de la lista; en 0x18, `j bucle` hace que el multiplexor elija el destino 0x04 en lugar de 0x1C. Después de la quinta vuelta, en 0x04, `beq` encuentra que no quedan números y salta a 0x1C, donde `ebreak` termina. En total: $1 + 5 \times 6 + 2 = 33$ instrucciones, y 6 veces el multiplexor elige el destino: los 5 `j` y el último `beq`. En el capítulo 8 cada una de esas 33 instrucciones dura un ciclo de reloj.

## Máquinas de estados finitos en hardware: Moore y Mealy (la teoría de autómatas está en Teoría de la computación)

Un registro y un circuito combinacional que calcula su siguiente valor forman, en general, una **máquina de estados finitos** (*finite state machine*, **FSM**): un sistema que en cada momento está en uno de un número finito de estados y que, en cada flanco del reloj, pasa a otro según una regla. El contador es una máquina de estados muy simple. El ejemplo del capítulo es otra más visible: el semáforo del cruce de Centro de Ciudad Ejemplo.

El cruce tiene dos direcciones, norte-sur (`ns`) y este-oeste (`eo`), y cada una tiene su luz: roja, amarilla o verde. La regla de seguridad es una sola: **nunca verde en las dos direcciones a la vez**. El curso de Lógica simbólica verifica este mismo semáforo en su [capítulo 12](https://aaramirez.github.io/logica-simbolica/12-verificacion-de-modelos.html), con un modelo de 5 estados alcanzables, porque ahí, desde rojo-rojo, el controlador puede abrir cualquiera de las dos direcciones. Un circuito no puede «elegir»: tiene que hacer siempre lo mismo, y para ser justo tiene que **alternar**. Por eso su versión determinista tiene **6 estados**, con dos rojo-rojo distintos según a quién le toca abrir:

| Estado | ns | eo | Siguiente |
|---|---|---|---|
| E0: rojo-rojo, abre ns | rojo | rojo | E1 |
| E1 | verde | rojo | E2 |
| E2 | amarillo | rojo | E3 |
| E3: rojo-rojo, abre eo | rojo | rojo | E4 |
| E4 | rojo | verde | E5 |
| E5 | rojo | amarillo | E0 |

Para llevar esto a hardware hay tres pasos. Primero, se **codifican** los estados en bits: seis estados caben en 3 bits, así que el registro de estado tiene 3 flip-flops, $q_2 q_1 q_0$, y en binario E0 es 000 y E5 es 101. Segundo, se escribe la **lógica de siguiente estado** como tablas de verdad de los tres bits y se simplifican con los métodos del capítulo 3, aprovechando que los códigos 110 y 111 nunca aparecen (son indiferentes). Con este código, la máquina resulta ser un contador módulo 6, y por ejemplo $q_0$ simplemente se invierte en cada ciclo: $q_0^{+} = q_0'$. Tercero, se escribe la **lógica de salida**: qué luces se encienden en cada estado. Con los indiferentes, la luz verde de este-oeste es $q_2 q_0'$ y la amarilla, $q_2 q_0$.

*Diagrama: **El semáforo del cruce de Centro como máquina de estados.** A la izquierda, los 6 estados en ciclo, cada uno con su código de 3 bits y sus dos luces: la de la izquierda es norte-sur y la de la derecha, este-oeste. E0 y E3 son los dos rojo-rojo: el primero abre norte-sur y el segundo, este-oeste. A la derecha, la tabla de códigos y luces, y el circuito de una máquina de Moore: la lógica de siguiente estado, el registro de 3 flip-flops con el reloj y la lógica de salida que enciende las luces.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-diagrama-5))

Hay dos maneras de conectar las salidas, y llevan el nombre de quienes las describieron:

- En una **máquina de Moore** (*Moore machine*), propuesta por Edward Moore en 1956, las salidas dependen **solo del estado**. El semáforo es de Moore: mirando el estado se sabe qué luces están encendidas. Las salidas cambian únicamente en los flancos del reloj, lo que las hace estables.
- En una **máquina de Mealy** (*Mealy machine*), descrita por George Mealy en 1955, las salidas dependen del estado **y de las entradas** de ese momento. Si el cruce tuviera un botón para peatones y la luz «espere» se encendiera en cuanto alguien lo aprieta, sin esperar al siguiente flanco, esa salida sería de Mealy. Responde antes, pero si la entrada tiene ruido, la salida también.

Las dos tienen el mismo poder: cualquier máquina de Mealy se puede convertir en una de Moore, en general con más estados. La teoría de los autómatas finitos, qué lenguajes reconocen y cómo se minimizan, está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/temario.html). En hardware, las máquinas de estados están en todas partes: en la unidad de control del procesador (capítulo 8), en los controladores de memoria, en los protocolos de comunicación, como el USB (*Universal Serial Bus*, el de los cables de periféricos) o Ethernet (la red por cable), y en los microcontroladores de los [sistemas embebidos](https://aaramirez.github.io/sistemas-embebidos/temario.html).

> **Laboratorio interactivo: Un semáforo como máquina de estados: dibuja los estados y mira el circuito que resulta, ciclo a ciclo**
>
> Cada uno de los 6 estados tiene sus luces y su estado siguiente, y puedes cambiar los dos con las listas: así «dibujas» la máquina. Elige también la codificación de los estados. El laboratorio dibuja el diagrama, calcula las ecuaciones simplificadas del circuito y cuenta sus compuertas; con «Paso» avanzas un flanco del reloj y ves el semáforo cambiar. Si alguna combinación produce dos verdes o deja estados inalcanzables, te avisa. Prueba el error típico: que E2 salte directo a E4.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-lab-2

## Memoria: SRAM con seis transistores y DRAM con un capacitor que se descarga

Un flip-flop guarda un bit con unos veinte transistores o más. Para los registros del procesador, que son pocos, está bien. Pero una memoria de 16 GB tiene más de 137.000 millones de bits, y ahí cada transistor cuenta. Las memorias reales usan celdas mucho más pequeñas, de dos tipos.

La **SRAM** (*static random-access memory*, memoria estática de acceso aleatorio) guarda cada bit con **seis transistores**. Cuatro forman dos inversores CMOS (*complementary metal-oxide-semiconductor*, la tecnología de transistores complementarios de los chips actuales) cruzados: la salida de cada uno entra al otro, el mismo lazo del cerrojo, reducido al mínimo. Los otros dos son **transistores de acceso** (*access transistors*) que conectan la celda a dos **líneas de bit** (*bit lines*) cuando se activa la **línea de palabra** (*word line*) de su fila. Es «estática» porque mientras haya alimentación el lazo sostiene el bit sin que nadie haga nada. Es rápida, y por eso con ella se hacen los registros y las cachés del procesador (capítulo 12).

La **DRAM** (*dynamic random-access memory*, memoria dinámica) guarda cada bit con **un transistor y un capacitor**. El bit es la carga eléctrica del capacitor: cargado es 1, descargado es 0. El transistor es la puerta que lo conecta a la línea de bit cuando se activa la línea de palabra. La inventó Robert Dennard en IBM en 1966 (la patente es de 1968), y el primer chip comercial fue el Intel 1103, de 1970.

La celda de DRAM tiene dos problemas que la hacen «dinámica»:

- **La carga se escapa.** El capacitor es diminuto y pierde carga poco a poco por fugas; en unos milisegundos o segundos, un 1 se vuelve indistinguible de un 0. Por eso la DRAM se **refresca** (*refresh*): cada fila se lee y se reescribe periódicamente. La norma de JEDEC (*Joint Electron Device Engineering Council*), el organismo que estandariza las memorias DDR (*double data rate*, doble tasa de datos, porque transfieren en los dos flancos del reloj), pide refrescar todas las celdas cada **64 milisegundos** a temperatura normal; el controlador lo hace mandando un comando de refresco cada 7,8 microsegundos, y mientras dura, esa parte de la memoria no atiende al procesador.
- **Leer destruye el dato.** La carga del capacitor es tan pequeña que, al conectarlo a la línea de bit, se reparte y se pierde. Un **amplificador sensor** (*sense amplifier*) detecta la pequeña diferencia de voltaje, decide si era 0 o 1 y vuelve a escribir el valor.

*Diagrama: **Las celdas de SRAM y DRAM.** A la izquierda, la SRAM de 6 transistores: dos inversores cruzados forman el lazo que guarda el bit, y dos transistores de acceso (T) lo conectan a las líneas de bit BL y BL' cuando se activa la línea de palabra. A la derecha, la DRAM: un transistor y un capacitor; el bit es la carga, que se escapa y se refresca cada 64 ms. Abajo, la comparación: transistores por bit, cómo guarda el bit, refresco, velocidad y densidad, y dónde se usa cada una.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-diagrama-6))

El intercambio es el del capítulo 4, ahora con la memoria: la SRAM es rápida pero grande (seis transistores por bit); la DRAM es lenta y necesita refresco, pero cabe muchísimo más en el mismo silicio. Por eso un computador tiene unos pocos megabytes de SRAM en sus cachés y muchos gigabytes de DRAM en su memoria principal. Cuánto tarda cada una en responder lo mide el capítulo 11.

> **Laboratorio interactivo: La celda de DRAM: mira el capacitor perder la carga y el refresco que la salva**
>
> Una fila de 16 celdas de DRAM guarda un patrón de bits; cada barra es la carga de un capacitor, y la línea punteada es el umbral que usa el amplificador sensor para decidir si es un 1. Pulsa «Reproducir» y mira la carga escaparse. Mueve el intervalo de refresco y la temperatura: en este modelo, cada 10 °C la carga se escapa el doble de rápido. Busca el intervalo más largo que no pierde ningún bit a 85 °C, y compáralo con los 64 ms de la norma.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-lab-3

### Práctica (en la terminal): Mira el reloj y la memoria de tu equipo

Vas a preguntarle al sistema operativo la frecuencia de tu procesador y el tipo y la velocidad de tu memoria, que ya sabes que es DRAM. Son comandos de solo lectura.

```
# Windows (PowerShell)
Get-CimInstance Win32_Processor | Select-Object Name, MaxClockSpeed, CurrentClockSpeed, ExtClock
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed, ConfiguredClockSpeed, SMBIOSMemoryType

# macOS
sysctl -n machdep.cpu.brand_string
system_profiler SPMemoryDataType

# Linux
lscpu
grep MHz /proc/cpuinfo
free -h
```

**Qué observar:** la frecuencia del procesador, en megahercios. Un Intel Core i7-6700, por ejemplo, informa 3.408 MHz: 3,4 GHz es su frecuencia base, con un periodo de unos 0,29 ns; con turbo llega a 4,0 GHz, la que usa el capítulo 11. En Windows, `ExtClock` es el reloj base, típicamente 100 MHz: el PLL lo multiplica por 34 para llegar a 3.400 MHz. En Linux, si ejecutas `grep MHz /proc/cpuinfo` varias veces, verás que cada núcleo cambia de frecuencia según la carga. En la memoria, el tipo es DRAM: DDR4 o DDR5 en equipos de escritorio (en Windows, `SMBIOSMemoryType` 26 es DDR4 y 34 es DDR5) o LPDDR, la versión de bajo consumo (*low power*), en portátiles y equipos de Apple. La velocidad, como 2400 o 3200, son millones de transferencias por segundo. En Linux, `free -h` solo muestra el tamaño de la memoria: el tipo y la velocidad están en una tabla del firmware que sin permisos de administrador no se puede leer. En los Mac con procesador Apple, el sistema no informa la frecuencia del procesador.

## Cómo se direcciona una memoria: filas, columnas y el banco de registros

Una memoria de millones de celdas no puede tener un cable por celda. Se organiza como una **matriz** (*array*) de filas y columnas, y la **dirección** (*address*) se parte en dos: unos bits eligen la fila y otros, la columna.

Con una memoria de juguete de 256 bits en 16 filas por 16 columnas, la dirección tiene 8 bits: los 4 de arriba son la fila y los 4 de abajo, la columna. Para leer la dirección 0x5A, que es $0101\,1010$:

1. La dirección se parte: fila $0101 = 5$, columna $1010 = 10$.
2. Un **decodificador de filas** (*row decoder*), como el del capítulo 4, activa la línea de palabra de la fila 5.
3. Los 16 bits de esa fila pasan a la vez a los amplificadores sensores.
4. Un **multiplexor de columnas** (*column multiplexer*) elige el bit de la columna 10.
5. Ese bit sale de la memoria.
6. En una DRAM, los amplificadores reescriben la fila completa, porque leerla la descargó.

*Diagrama: **Cómo se lee una memoria y cómo es el banco de registros.** A la izquierda, una memoria de 16 por 16 leyendo la dirección 0x5A, con los pasos numerados: ① la dirección se parte en fila 5 y columna 10, ② el decodificador enciende la fila 5 (en azul), ③ la fila completa pasa a los amplificadores sensores, ④ el multiplexor elige la columna 10 (en rosa), ⑤ el dato sale y ⑥ en una DRAM la fila se reescribe. Abajo a la derecha, el banco de registros del procesador del curso: 32 registros de 32 bits, con x0 siempre en 0, dos puertos de lectura con multiplexores (rs1 y rs2) y un puerto de escritura con decodificador (rd).* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html#05-diagrama-7))

Esta organización explica algo que va a importar en la parte 3 del curso: como una fila entera llega a los amplificadores de una sola vez, leer otro bit de la **misma** fila es mucho más barato que abrir una fila nueva. Las memorias DDR aprovechan eso entregando varios datos seguidos de la fila abierta, y los programas que recorren la memoria en orden lo aprovechan sin saberlo (capítulo 11). En un chip DDR real, una fila tiene miles de bits y la memoria se divide además en varios **bancos** (*banks*) que trabajan en paralelo.

El procesador tiene su propia memoria pequeñísima y rapidísima: el **banco de registros** (*register file*). En el procesador RV32I del curso (la base de enteros de 32 bits de RISC-V) son 32 registros de 32 bits, de `x0` a `x31`, hechos con flip-flops o con celdas parecidas a las de SRAM. El registro `x0` es especial: siempre vale 0, y escribir en él no tiene efecto. Como una instrucción como `add a2, a2, t0` necesita leer dos registros y escribir uno, el banco tiene **dos puertos de lectura** y **uno de escritura**:

- Cada puerto de lectura es un multiplexor de 32 a 1, gobernado por un número de 5 bits que viene de la instrucción ($2^5 = 32$): `rs1` y `rs2`.
- El puerto de escritura es un decodificador de 5 a 32, gobernado por `rd`, que activa la carga de un solo registro; el dato se guarda en el flanco del reloj.

En los capítulos 3 a 5 el computador del curso usa 8 bits; desde el capítulo 8, este banco de registros de 32 bits es el que guarda `a0`, `a1`, `a2` y `t0` mientras corre el programa de la lista.

> **Un caso real.** **Rowhammer: cuando las celdas de DRAM se molestan.** En 2014, investigadores de la Universidad Carnegie Mellon y de Intel publicaron que, en muchos módulos DDR3 de la época, leer una fila de DRAM cientos de miles de veces seguidas, antes de que llegara el refresco, hacía que algunas celdas de las filas **vecinas** perdieran su carga y cambiaran de valor. La causa es física: las celdas son tan pequeñas y están tan juntas que abrir y cerrar una fila una y otra vez perturba a las de al lado. Al año siguiente, el Project Zero de Google mostró que el efecto, bautizado *Rowhammer*, permitía a un programa común cambiar bits de memoria que no le pertenecían y ganar privilegios en el sistema. Los fabricantes respondieron refrescando más a menudo y agregando circuitos que cuentan los accesos a cada fila. Es un recordatorio de que el bit de la DRAM es, en el fondo, una carga eléctrica que se escapa (la explotación está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html)).

> **En la práctica.** **Dónde viven los circuitos secuenciales.** Cada núcleo de un procesador actual tiene decenas de miles de flip-flops en sus registros y en las etapas de su *pipeline*, todos gobernados por el mismo reloj, que se distribuye por el chip con una red de cables diseñada para que el flanco llegue a todas partes casi al mismo tiempo. Los fabricantes publican la capacidad de las cachés de SRAM de cada modelo, y los módulos de memoria llevan su tipo de DRAM (DDR4, DDR5, LPDDR5) y su velocidad en millones de transferencias por segundo. Los controladores de memoria del procesador, que deciden cuándo refrescar y qué filas abrir, son máquinas de estados como la del semáforo, con muchos más estados.

## La idea clave

Dos NOR cruzadas forman un cerrojo que guarda un bit. Con dos AND más el cerrojo obedece a una entrada de dato, y con dos cerrojos en serie se obtiene un flip-flop D que cambia solo en el flanco del reloj. Varios flip-flops forman un registro; un registro y un sumador, un contador como el PC, que en el programa de la lista recorre 33 instrucciones; un registro y lógica combinacional, una máquina de estados como el semáforo del cruce de Centro, con 6 estados y nunca dos verdes. El reloj pone a todos de acuerdo, y su periodo lo fija el camino combinacional más lento. Las memorias grandes usan celdas mínimas: SRAM de 6 transistores, rápida, y DRAM de un transistor y un capacitor, densa pero con una carga que se escapa y se refresca cada 64 ms. Un lazo de realimentación convierte un circuito que calcula en uno que recuerda; el reloj decide cuándo.

## Pruébate

### Pruébate

- **En un cerrojo SR con NOR, ¿qué pasa con Q si S y R valen 0?**
  Respuesta: Q conserva el valor que tenía: el lazo entre las dos compuertas lo sostiene.
- **¿Qué diferencia hay entre un cerrojo D y un flip-flop D?**
  Respuesta: El cerrojo es transparente mientras el reloj vale 1 (Q sigue a D todo ese tiempo); el flip-flop copia D solo en el instante del flanco de subida.
- **Un procesador funciona a 2,5 GHz. ¿Cuánto dura su ciclo de reloj?**
  Respuesta: $1 / (2{,}5 \times 10^9)$ s = 0,4 ns = 400 ps.
- **Si el camino combinacional más lento de un circuito tarda 500 ps y el registro y el tiempo de preparación suman 100 ps, ¿cuál es la frecuencia máxima?**
  Respuesta: El periodo mínimo es 600 ps, así que la frecuencia máxima es $1 / 600\text{ ps} \approx 1{,}67$ GHz.
- **¿Por qué el semáforo del circuito tiene 6 estados y el modelo de Lógica simbólica 5?**
  Respuesta: Porque el circuito es determinista y tiene que alternar las direcciones: necesita distinguir el rojo-rojo que abre norte-sur del que abre este-oeste. El modelo de Lógica simbólica permite elegir cualquiera de las dos desde un solo rojo-rojo.
- **¿Por qué la DRAM necesita refresco y la SRAM no?**
  Respuesta: La DRAM guarda el bit como carga en un capacitor, que se escapa por fugas; la SRAM lo guarda en un lazo de dos inversores que se sostiene solo mientras haya alimentación.
- **¿Cuántos bits de selección necesita cada puerto de lectura de un banco de 32 registros?**
  Respuesta: 5, porque $2^5 = 32$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el desplazamiento del reloj (*clock skew*) y por qué el flanco no llega a todos los flip-flops de un chip al mismo tiempo?
   Pista: busca «clock skew clock tree H-tree».
2. ¿Qué es el *clock gating* y cuánta energía ahorra apagar el reloj de las partes del chip que no se usan?
   Pista: busca «clock gating dynamic power».
3. ¿Cómo funciona un sincronizador de dos flip-flops y por qué reduce, pero no elimina, la metaestabilidad?
4. ¿Qué significan las cifras de latencia de un módulo DDR, como CL16, y cómo se convierten a nanosegundos?
   Pista: busca «CAS latency CL nanoseconds DDR4 3200».
5. ¿Qué es la memoria flash y en qué se parece y se diferencia de una celda de DRAM?
   Pista: busca «floating gate transistor flash memory cell».
6. ¿Qué es la codificación *one-hot* de una máquina de estados y por qué se usa tanto en los FPGA?

## Para saber más

### Para saber más

- [Simulador de circuitos de Falstad: cerrojo SR](https://www.falstad.com/circuit/e-nandff.html) · el cerrojo con dos NAND, en vivo en el navegador, en inglés
- [Simulador de circuitos de Falstad: contador](https://www.falstad.com/circuit/e-counter.html) · un contador de 4 bits hecho con flip-flops, en inglés
- [La DRAM en la historia de IBM](https://www.ibm.com/history/dram) · cómo Robert Dennard inventó la celda de un transistor, en inglés
- [Nand2Tetris](https://www.nand2tetris.org/) · el proyecto 3 del curso construye registros, memoria y el contador de programa desde un flip-flop, en inglés
- [Build an 8-bit computer from scratch, de Ben Eater](https://eater.net/8bit) · registros, reloj y contador de programa armados en protoboard, en videos, en inglés
