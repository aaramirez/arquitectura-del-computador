---
titulo: "La jerarquía de memoria"
curso: "Arquitectura del computador"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La jerarquía de memoria

*Hasta aquí el computador del curso leía la memoria en un ciclo. Es mentira: en un procesador de 4 GHz, traer un dato de la RAM (Random Access Memory, memoria de acceso aleatorio) cuesta unos 246 ciclos. Este capítulo mide esa distancia, explica por qué la memoria se organiza en niveles, del registro al disco, y fija las latencias de referencia que usa el resto del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html.

El material de Computación está en proceso de curado: puede tener errores.

## El muro de la memoria: el procesador se aceleró mucho más que la RAM

En los capítulos 8 a 10, el computador del curso ejecutó el programa de la lista con un supuesto cómodo: la memoria responde en un ciclo. El procesador de un ciclo del [capítulo 8](https://aaramirez.github.io/arquitectura-del-computador/08-ruta-de-datos.html) busca la instrucción, lee el dato con `lw` y escribe el resultado, todo antes del siguiente pulso de reloj, y el *pipeline* del [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html) dedica una etapa, MEM, a un acceso que nunca se demora. Este capítulo desmiente ese supuesto.

Recuerda el programa: suma la lista `[3, 7, 1, 9, 5]`, guardada desde la dirección `0x100`, y deja 25 en `a2`.

```
0x00  addi a2, x0, 0       # total = 0
0x04  beq  a1, x0, fin     # bucle: si no quedan, terminar
0x08  lw   t0, 0(a0)       # t0 = lista[i]
0x0C  add  a2, a2, t0      # total += t0
0x10  addi a0, a0, 4       # siguiente palabra
0x14  addi a1, a1, -1      # queda uno menos
0x18  j    bucle           # volver
0x1C  ebreak               # fin
```

Ejecuta 33 instrucciones. Cada una hay que leerla de la memoria, y las 5 `lw` leen además un dato: son **38 accesos a memoria**. Con la memoria de un ciclo, el programa entero cabe en unas pocas decenas de ciclos. Con una memoria real, cada acceso cuesta centenares.

La **latencia** (*latency*) de una memoria es el tiempo desde que se pide un dato hasta que llega. En un procesador Intel Core i7-6700 a 4 GHz, su frecuencia turbo (la base es 3,4 GHz, la del [capítulo 5](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html)), un ciclo dura 0,25 ns, y leer un dato de la memoria principal tarda unos 61,5 ns medidos: **246 ciclos**. No siempre fue así. En 1997, un Pentium MMX a 200 MHz esperaba unos 35 ciclos por la memoria; en 2002, un Celeron de la familia Pentium 4 a 2,2 GHz, unos 282.

*Diagrama: **El muro de la memoria, en cuatro procesadores.** Cada fila es un procesador medido por el sitio 7-cpu.com: su año, cuánto dura su ciclo y cuánto tarda en llegar un dato de la RAM, en nanosegundos. La barra es la misma espera contada en ciclos del procesador. En 24 años el ciclo se hizo 22 veces más corto (de 5 a 0,225 ns), pero la RAM solo pasó de 174 a unos 60 a 85 ns: la espera subió de 35 a 376 ciclos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-diagrama-1))

La causa es que las dos tecnologías mejoran a ritmos distintos. El procesador ganó velocidad con transistores más pequeños y con todo lo que viste en los capítulos 9 y 10: segmentar, emitir varias instrucciones, adelantarse. La memoria principal se hizo enorme y barata, pero una celda de DRAM sigue siendo un capacitor que hay que leer con cuidado, y eso tarda casi lo mismo que hace treinta años.

En 1995, William Wulf y Sally McKee bautizaron el problema en un artículo breve, *Hitting the Memory Wall: Implications of the Obvious*. Supusieron que el rendimiento del procesador crecía un 80 % por año y la velocidad de la DRAM un 7 %, y calcularon que el promedio de ciclos por acceso a memoria pasaría de 1,52 en 2000 a 8,25 en 2005 y a 98,8 en 2010. Desde entonces se habla del **muro de la memoria** (*memory wall*): un punto en que el procesador pasa casi todo su tiempo esperando datos.

Hay dos medidas que no hay que confundir. La latencia dice cuánto tarda **un** dato. El **ancho de banda** (*bandwidth*) dice cuántos bytes por segundo llegan cuando se piden muchos seguidos. La DRAM moderna mejoró mucho en ancho de banda y poco en latencia: es como una autopista a la que le agregan carriles, pero cuya distancia no se acorta.

## La biblioteca como analogía: el escritorio, el estante y el depósito

> **Imagínalo así.** Estudias en una biblioteca. El libro que lees está abierto sobre el escritorio: lo consultas en un segundo. Los que usaste esta semana están en el estante junto a tu mesa, a unos pasos. El resto de la colección está en el depósito del sótano: un bibliotecario baja a buscarlo y vuelve en unos minutos. Y lo que la biblioteca no tiene se pide a otra sede, en otra ciudad, y llega en días. Nadie pone toda la colección en el escritorio, porque no cabe; pero si cada vez que necesitas un libro lo tuvieras que pedir al sótano, no terminarías nunca. El truco es que, casi siempre, el libro que necesitas ya está en tu escritorio o en tu estante.

La **jerarquía de memoria** (*memory hierarchy*) es esa biblioteca: varios niveles de memoria, cada uno más grande, más barato por byte y más lento que el de arriba. El procesador trabaja con el nivel más cercano, y cada nivel guarda copias de una parte del siguiente. Si el dato está en un nivel, es un **acierto** (*hit*); si no está y hay que bajar al siguiente, es un **fallo** (*miss*).

*Diagrama: **La biblioteca y la jerarquía.** Cada lugar de la biblioteca se empareja con un nivel de la memoria y con el tiempo que tardaría en llegar un dato si un ciclo del procesador durara un segundo: el escritorio son los registros (1 s) y la caché L1, la memoria pequeña y rápida más cercana al procesador (4 s); el estante junto a la mesa, la L2 (12 s); la estantería de la sala, la L3 (42 s); el depósito del sótano, la RAM (unos 4 minutos); otra sede de la biblioteca, el SSD (*Solid State Drive*, unidad de estado sólido; 3,5 días), y el archivo histórico, el disco (algo más de un año).* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-diagrama-2))

Con esta organización, el procesador ve una memoria casi tan rápida como la de arriba y casi tan grande como la de abajo. Que lo consiga depende de una sola propiedad de los programas: la localidad.

## Localidad temporal y espacial

Los programas no leen la memoria al azar. Tienen dos hábitos, que juntos se llaman el **principio de localidad** (*principle of locality*), estudiado por Peter Denning a fines de los años sesenta:

- **Localidad temporal** (*temporal locality*): lo que se usó hace poco se volverá a usar pronto. Un bucle lee las mismas instrucciones en cada vuelta; una variable como `total` se lee y se escribe una y otra vez.
- **Localidad espacial** (*spatial locality*): si se usó una dirección, pronto se usarán las de al lado. Las instrucciones se ejecutan en orden, una tras otra, y los arreglos se recorren elemento por elemento.

El programa de la lista tiene las dos. Sus 33 lecturas de instrucción tocan solo 8 direcciones distintas, de `0x00` a `0x1C`, y las 6 del bucle se repiten cinco veces: localidad temporal. Sus 5 lecturas de datos van a `0x100`, `0x104`, `0x108`, `0x10C` y `0x110`, cada una a 4 bytes de la anterior: localidad espacial.

*Diagrama: **Los 38 accesos del programa de la lista, en el tiempo.** El eje horizontal es el orden de los accesos, del 1 al 38; el vertical, la dirección. Arriba, en morado, las lecturas de instrucción: el mismo dibujo se repite cinco veces porque el bucle vuelve a `0x04` (localidad temporal). Abajo, en azul, las cinco lecturas de la lista: suben de 4 en 4 bytes, de `0x100` a `0x110` (localidad espacial). Todo el programa toca 32 bytes de código y 20 de datos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-diagrama-3))

La jerarquía explota cada hábito de una manera. Para la localidad temporal, guarda en el nivel rápido lo que se acaba de usar. Para la espacial, no trae un byte suelto sino un bloque entero con sus vecinos, la **línea de caché** (*cache line*), de 64 bytes en casi todos los procesadores actuales. Cuando el programa pide `lista[0]`, la caché trae también `lista[1]` a `lista[4]`, y las cuatro lecturas siguientes son aciertos. El [capítulo 12](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html) cuenta cómo.

Un programa sin localidad, que salta por la memoria al azar, anula la jerarquía: cada acceso es un fallo y el procesador espera a la RAM todo el tiempo. El curso Algoritmos lo mide en su [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html): sumar los mismos números en orden o en orden aleatorio hace las mismas operaciones, pero el recorrido al azar tarda unas cuatro veces más.

## La pirámide: tamaño, latencia y costo de cada nivel

Cada nivel usa una tecnología distinta, y esa tecnología fija su tamaño, su velocidad y su precio:

- Los **registros** (*registers*) son biestables (*flip-flops*) dentro del procesador ([capítulo 5](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html)): RV32I tiene 32 de 32 bits, 128 bytes en total. Se leen dentro del mismo ciclo.
- Las **cachés** (*caches*) L1, L2 y L3 son **SRAM** (*Static Random Access Memory*, memoria estática de acceso aleatorio): seis transistores por bit, en el mismo chip que el procesador. Son rápidas y caras en área. La L1 está pegada a cada núcleo y viene en dos: una de instrucciones y otra de datos. La L2 suele ser de cada núcleo; la L3, compartida por todos.
- La **memoria principal** (*main memory*) es **DRAM** (*Dynamic Random Access Memory*, memoria dinámica de acceso aleatorio): un transistor y un capacitor por bit, en módulos fuera del procesador. Es densa y barata, pero lenta y hay que refrescarla.
- El **almacenamiento** (*storage*), el SSD o el disco, guarda los datos aunque se apague el equipo. Es miles de veces más lento que la RAM.

*Diagrama: **La pirámide de la memoria.** Cada franja es un nivel, del más pequeño y rápido arriba al más grande y lento abajo. A la izquierda, el tamaño típico en un equipo de escritorio como el Core i7-6700 (32 KB de L1 de datos por núcleo, 256 KB de L2, 8 MB de L3 compartida, y gigabytes de RAM y terabytes de SSD o disco). A la derecha, la latencia de referencia del curso. La flecha de la izquierda resume el intercambio: hacia arriba, más rápido y más caro por byte; hacia abajo, más grande y más barato.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-diagrama-4))

Las proporciones importan más que los números exactos. De un nivel de caché al siguiente, el tamaño crece unas 8 a 32 veces y la latencia unas 3 a 4 veces. Entre la L3 y la RAM la latencia salta 6 veces; entre la RAM y el SSD, más de mil, y entre el SSD y el disco, unas cien.

¿Quién decide qué va en cada nivel? Depende del nivel. Los registros los reparte el compilador ([Compiladores](https://aaramirez.github.io/compiladores/temario.html)). Las cachés las maneja el hardware solo, sin que el programa lo sepa: por eso se dice que son **transparentes** (*transparent*). Entre la RAM y el disco manda el sistema operativo, con la memoria virtual ([Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html)).

### Práctica (en la terminal): Mira los tamaños de caché de tu procesador

Vas a preguntarle al sistema cuántas cachés tiene tu procesador, de qué nivel y de qué tamaño. Es una consulta de solo lectura.

```
# Windows (PowerShell)
Get-CimInstance Win32_CacheMemory | Select-Object Purpose, InstalledSize, Associativity, CacheType
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, L2CacheSize, L3CacheSize

# macOS
sysctl hw.l1icachesize hw.l1dcachesize hw.l2cachesize hw.cachelinesize

# Linux
lscpu --caches
```

1. Anota el tamaño de cada nivel. En Windows, `InstalledSize` viene en KB y suma las cachés de todos los núcleos: en un Core i7-6700 de 4 núcleos aparecen dos L1 de 128 KB (`CacheType` 3 es de instrucciones y 4 de datos), una L2 de 1.024 KB y una L3 de 8.192 KB. Divide L1 y L2 entre el número de núcleos.
2. En macOS, los valores vienen en bytes. En los procesadores Apple con núcleos de rendimiento y de eficiencia, `sysctl hw.perflevel0` muestra los de los primeros.
3. En Linux, `lscpu --caches` muestra una fila por caché, con `ONE-SIZE` (el tamaño de una) y `ALL-SIZE` (la suma de todas).

**Qué observar:** cuántas veces más grande es cada nivel que el anterior. En el i7-6700, la L2 de un núcleo (256 KB) es 8 veces la L1 de datos (32 KB), y la L3 (8 MB) es 32 veces la L2. Tu procesador puede tener otros tamaños, pero el escalón se repite: cada nivel varias veces mayor que el de arriba. Guarda estos números: el laboratorio de la montaña de la memoria los muestra como escalones.

## DRAM por dentro: bancos, filas abiertas y DDR

Viste en el [capítulo 5](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html) que una celda de DRAM es un capacitor que se descarga y que hay que refrescar cada 64 ms. Lo que importa ahora es cómo se organizan miles de millones de esas celdas, porque esa organización explica por qué la latencia es tan alta y por qué no siempre es la misma.

Un chip de DRAM está dividido en **bancos** (*banks*): matrices independientes de filas y columnas. Un chip DDR4 (*Double Data Rate*, doble tasa de datos, en su cuarta generación) de los más comunes tiene 16 bancos, agrupados en 4 grupos. Para leer, el chip no puede tomar un bit suelto de la matriz: primero copia una **fila** (*row*) completa, de 512 bytes a 2 KB según el chip, a un **búfer de fila** (*row buffer*) hecho de amplificadores. Esa lectura descarga los capacitores, así que la fila hay que reescribirla al cerrarla. Después se eligen las columnas que se quieren dentro del búfer.

El que da las órdenes es el **controlador de memoria** (*memory controller*), que hoy vive dentro del procesador. Habla con el chip con tres comandos principales:

1. **ACTIVATE**: abre una fila del banco y la copia al búfer. Tarda $t_{RCD}$ (*RAS to CAS delay*), el retardo entre la señal que elige la fila (RAS, *Row Address Strobe*) y la que elige la columna (CAS, *Column Address Strobe*).
2. **READ**: elige una columna del búfer y la envía. Los datos empiezan a salir después de la **latencia CAS**, $t_{CL}$ (*CAS latency*).
3. **PRECHARGE**: cierra la fila, la devuelve a la matriz y deja el banco listo para abrir otra. Tarda $t_{RP}$ (*row precharge time*).

*Diagrama: **Una lectura de DRAM, comando por comando.** A la izquierda, el controlador de memoria del procesador; a la derecha, un banco de un chip DDR4-2400 con tiempos 15-15-15. ① ACTIVATE copia la fila 37 al búfer de fila (12,5 ns). ② READ pide una columna y, tras la latencia CAS (12,5 ns), ③ llega la ráfaga de 64 bytes. ④ Una segunda lectura en la misma fila, ya abierta, solo paga la latencia CAS. ⑤ Para leer otra fila hay que cerrar la actual con PRECHARGE (12,5 ns) y ⑥ abrir la nueva. A la derecha, el costo de cada caso: fila abierta 12,5 ns, banco cerrado 25 ns, otra fila abierta 37,5 ns.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-diagrama-5))

Las cifras salen de la etiqueta del módulo. Un módulo **DDR4-2400 15-15-15** transfiere 2.400 millones de datos por segundo con un reloj de 1.200 MHz: **DDR** quiere decir que envía un dato en cada flanco del reloj, el de subida y el de bajada. Los tres 15 son $t_{CL}$, $t_{RCD}$ y $t_{RP}$ contados en ciclos de ese reloj: 15 ciclos de 0,833 ns son 12,5 ns cada uno. Entonces:

- si la fila ya está abierta (**acierto de fila**, *row hit*), el dato tarda 12,5 ns;
- si el banco está cerrado, 12,5 + 12,5 = 25 ns;
- si hay otra fila abierta (**conflicto de fila**, *row conflict*), 37,5 ns.

A eso se suma el viaje por el procesador: pasar por las cachés, que fallen todas y llegar al controlador. Por eso la latencia total medida es de unos 60 ns aunque el chip responda en 12,5. Y cada lectura entrega una **ráfaga** (*burst*) de 8 transferencias de 8 bytes, 64 bytes: justo una línea de caché, en 3,3 ns. Un canal da 2.400 millones × 8 bytes = 19,2 GB/s de ancho de banda; un equipo con dos canales, el doble. El recorrido completo de una lectura, de la caché a la memoria principal y de vuelta, tiene su diagrama de flujo en el [capítulo 12](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html).

Dos ideas se desprenden. La primera: la latencia de la DRAM depende del orden de los accesos. Recorrer la memoria en orden mantiene la fila abierta y encadena aciertos de fila; saltar al azar provoca conflictos. La segunda: los fabricantes suben la tasa de datos en cada generación (DDR5 llega a 6.400 millones por segundo y más, con 32 bancos por chip), pero los tiempos en nanosegundos casi no bajan, porque los números de la etiqueta suben al mismo ritmo que el reloj. Es el muro de la memoria visto desde el chip.

## Almacenamiento: disco magnético y memoria flash (el SSD visto por el sistema operativo está en Sistemas operativos)

Debajo de la RAM está el almacenamiento, que no se borra al apagar. Hay dos tecnologías, y las dos son mucho más lentas que la DRAM por razones distintas.

El **disco duro** (*hard disk drive*, HDD) guarda los bits como zonas magnetizadas en platos que giran. Una cabeza montada en un brazo lee y escribe. Para leer un sector, el brazo tiene que moverse hasta la pista correcta, la **búsqueda** (*seek*), y después esperar a que el sector pase por debajo, la **latencia rotacional** (*rotational latency*). Un disco de 7.200 revoluciones por minuto da una vuelta cada 8,33 ms, así que en promedio espera media vuelta: 4,17 ms. Sumando la búsqueda, leer un bloque en una posición nueva del disco cuesta del orden de **8 ms**. Una vez que la cabeza está en su lugar, leer en orden es rápido; saltar es carísimo. El primer disco comercial, el IBM 350 del sistema RAMAC (1956), guardaba unos 5 millones de caracteres en 50 platos.

La **memoria flash** (*flash memory*) no tiene partes móviles: guarda carga eléctrica en transistores con una compuerta aislada, que la retienen sin energía. Un **SSD** junta muchos chips flash con un controlador. La flash NAND se lee y se escribe por **páginas** (*pages*) de unos kilobytes, pero solo se borra por **bloques** (*blocks*) de cientos de páginas, y cada bloque aguanta un número limitado de borrados. Por eso el controlador del SSD lleva su propio software, que decide dónde escribir y reparte el desgaste.

*Diagrama: **Disco magnético y memoria flash.** A la izquierda, el disco visto desde arriba: el plato con sus pistas, la cabeza sobre el brazo y las dos esperas de una lectura, la búsqueda (mover el brazo a la pista) y la latencia rotacional (esperar el sector; media vuelta a 7.200 rpm son 4,17 ms). A la derecha, un bloque de flash dividido en páginas: se lee y se escribe una página, pero para reescribir hay que borrar el bloque entero. Abajo, las latencias de referencia: unos 8 ms para el disco y 75 µs para leer 4 KB de un SSD NVMe (*Non-Volatile Memory Express*, la conexión rápida de los SSD actuales) de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-diagrama-6))

Un SSD actual con interfaz NVMe, como el Seagate Nytro 5550 de su hoja de datos pública, lee 4 KB en **75 µs** de promedio cuando recibe un pedido a la vez. Escribe más rápido, 12 µs, porque el dato queda primero en un búfer interno y el controlador lo pasa a la flash después. Es unas cien veces más rápido que el disco, pero sigue a más de mil veces de la RAM. Cómo los usa el sistema operativo (colas, planificación de la entrada y salida, nivelación del desgaste y el aviso TRIM, con que el sistema le dice al SSD qué bloques ya no usa) es tema de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

## Los números que todo programador debería conocer

En 2001, Peter Norvig incluyó en su ensayo *Teach Yourself Programming in Ten Years* una tabla de tiempos aproximados de un PC: leer de la L1, 0,5 ns; de la L2, 7 ns; de la memoria principal, 100 ns; buscar una posición nueva en el disco, 8 ms. Años después, Jeff Dean, de Google, la popularizó en sus charlas, y circula desde entonces como «los números que todo programador debería conocer» (*latency numbers every programmer should know*). Los valores exactos envejecieron, pero las proporciones siguen valiendo, y conocerlas permite estimar sin medir.

El curso fija sus propias latencias de referencia con fuentes públicas: el Intel Core i7-6700 (Skylake) a 4 GHz, su frecuencia turbo, medido por 7-cpu.com para los niveles del procesador, la hoja de datos del SSD Seagate Nytro 5550 y la cifra de Norvig para el disco. Los demás capítulos usan estos mismos valores.

| Nivel | Latencia | Ciclos a 4 GHz | Si un ciclo durara 1 segundo |
|---|---|---|---|
| Registro | 0,25 ns | 1 | 1 segundo |
| Caché L1 | 1 ns | 4 | 4 segundos |
| Caché L2 | 3 ns | 12 | 12 segundos |
| Caché L3 | 10,5 ns | 42 | 42 segundos |
| DRAM | 61,5 ns | 246 | 4 minutos |
| SSD (lectura de 4 KB) | 75 µs | 300.000 | 3,5 días |
| Disco (posición nueva) | 8 ms | 32 millones | algo más de un año |

En 7-cpu.com, la DRAM aparece como 42 ciclos más 51 ns: los 42 ciclos son el camino por dentro del procesador, que se acorta si el reloj sube, y los 51 ns son la memoria, que no. Por eso un procesador más rápido espera **más ciclos** por el mismo dato. El laboratorio lo deja comprobar.

> **Laboratorio interactivo: Escala humana: si un ciclo durara un segundo, cuánto tardaría cada nivel de la jerarquía**
>
> Elige un nivel y mira cuánto tarda en ciclos y en tiempo humano. Después mueve la frecuencia del procesador: los niveles de caché, que van al ritmo del reloj, no cambian en ciclos; la RAM, el SSD y el disco cuestan cada vez más ciclos.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-lab-1

Los números de la tabla salen de mediciones como la del segundo laboratorio. La técnica es la **persecución de punteros** (*pointer chasing*): se arma una cadena en un arreglo, donde cada elemento guarda la posición del siguiente en orden aleatorio, y se recorre. Cada lectura depende de la anterior, así que el procesador no puede adelantarse, y el tiempo por paso es la latencia del nivel donde cabe el arreglo. Si el arreglo cabe en la L1, cada paso es rápido; cuando deja de caber, el tiempo sube de escalón.

> **Laboratorio interactivo: La montaña de la memoria: recorre arreglos de 1 KB a 1 GB en tu navegador y mira los escalones de latencia donde se acaba cada nivel de caché**
>
> Elige el tamaño máximo y pulsa «Medir en mi navegador». Tu navegador recorre cadenas de punteros en arreglos cada vez más grandes y dibuja el tiempo por acceso. La línea punteada es la escalera que predice la tabla de referencia; las marcas verticales son los tamaños de L1, L2 y L3 del i7-6700. Compara tus escalones con los tamaños que encontraste en la práctica.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html#11-lab-2

Tu curva no será tan limpia como la de referencia. JavaScript agrega su propio costo por paso, el navegador mide el tiempo con una precisión reducida a propósito, y en los arreglos grandes aparece un costo extra: la traducción de direcciones virtuales, que tiene su propia caché, la TLB (*Translation Lookaside Buffer*, búfer de traducción de direcciones; [capítulo 13](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html)). Pero los escalones suelen verse, y su altura relativa se parece a la de la tabla.

> **Un caso real.** Wulf y McKee predijeron en 1995 que hacia 2010 un procesador gastaría en promedio casi 100 ciclos por acceso a memoria. No pasó, y no porque la DRAM se haya acelerado: la latencia en nanosegundos apenas bajó. Lo que cambió fue el resto de la jerarquía. Las cachés crecieron de unos pocos kilobytes a decenas de megabytes de L3; los procesadores aprendieron a ejecutar fuera de orden ([capítulo 10](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html)) y a seguir trabajando mientras esperan un fallo; y los **precargadores** (*prefetchers*) del hardware detectan recorridos regulares y piden las líneas antes de que el programa las necesite. El muro sigue ahí, como muestra la figura del comienzo, pero la jerarquía lo esconde para los programas con buena localidad. Los que saltan por la memoria lo siguen sintiendo entero: en muchos servidores de bases de datos y de análisis, buena parte de los ciclos se pierden esperando a la RAM.

## La idea clave

El procesador se aceleró mucho más que la memoria: hoy un dato de la RAM cuesta unos 246 ciclos, el **muro de la memoria**. La **jerarquía de memoria** lo esconde con varios niveles, cada uno más grande y más lento que el anterior: registros (0,25 ns), L1 (1 ns), L2 (3 ns), L3 (10,5 ns), DRAM (61,5 ns), SSD (75 µs) y disco (8 ms). Funciona porque los programas tienen **localidad temporal**, reusan lo que acaban de tocar, y **localidad espacial**, usan lo que está al lado. El programa de la lista hace 38 accesos pero solo toca 8 instrucciones y 5 palabras vecinas: si esas pocas líneas están cerca del procesador, casi todos los accesos son aciertos. El siguiente capítulo construye esa caché.

## Pruébate

### Pruébate

- **¿Por qué el procesador de un ciclo del capítulo 8 no podría funcionar con una memoria real a 4 GHz?**
  Respuesta: Porque supone que la memoria responde dentro del ciclo, y una lectura de DRAM tarda unos 61,5 ns, 246 ciclos de 0,25 ns. El ciclo tendría que durar 246 veces más, o el procesador tendría que esperar.
- **¿Qué localidad aprovecha una caché al traer una línea de 64 bytes en lugar de 4? ¿Y al guardar lo que se acaba de usar?**
  Respuesta: La línea entera aprovecha la localidad espacial (los vecinos se usarán pronto); guardar lo reciente aprovecha la localidad temporal (se volverá a usar).
- **En el programa de la lista, ¿cuántos accesos a memoria hay y cuántas direcciones distintas tocan?**
  Respuesta: 38 accesos (33 lecturas de instrucción y 5 de datos) sobre 8 direcciones de código y 5 de datos.
- **Un módulo DDR4-3200 tiene tiempos 22-22-22. ¿Cuánto tarda un acierto de fila?**
  Respuesta: Su reloj es de 1.600 MHz (la mitad de 3.200 millones de transferencias), así que un ciclo dura 0,625 ns, y 22 ciclos son 13,75 ns: casi lo mismo que el DDR4-2400 15-15-15 (12,5 ns), aunque su etiqueta parezca más lenta.
- **Si el reloj del procesador sube de 4 a 5 GHz, ¿cuántos ciclos cuesta la DRAM de la tabla?**
  Respuesta: 42 ciclos más 51 ns × 5 GHz = 42 + 255 = 297 ciclos, frente a 246 a 4 GHz. La memoria cuesta más ciclos cuanto más rápido es el procesador.
- **¿Por qué un disco magnético castiga tanto los accesos al azar?**
  Respuesta: Porque cada salto exige mover el brazo a otra pista y esperar a que el sector pase por debajo de la cabeza: unos 8 ms entre búsqueda y rotación. Leer en orden evita casi todas esas esperas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la memoria HBM (*High Bandwidth Memory*) y por qué la usan las GPU y los aceleradores de IA en lugar de módulos DDR?
   Pista: busca «HBM stacked DRAM through-silicon via bandwidth».
2. ¿Qué diferencia hay entre una memoria flash SLC, MLC, TLC y QLC, y cómo cambia su durabilidad?
   Pista: busca «NAND bits per cell endurance program erase cycles».
3. ¿Qué es la memoria persistente que ofrecía Intel Optane y por qué se dejó de fabricar?
4. ¿Qué es un módulo de memoria con ECC (*Error-Correcting Code*) y qué errores corrige?
   Pista: busca «ECC memory SECDED Hamming».
5. ¿Cómo reparte el controlador las direcciones entre canales, rangos (*ranks*) y bancos, lo que se llama entrelazado (*interleaving*), y por qué un módulo de dos rangos puede rendir más que uno de un rango?
   Pista: busca «DRAM address mapping channel rank bank interleaving».

## Para saber más

### Para saber más

- [What Every Programmer Should Know About Memory](https://akkadia.org/drepper/cpumemory.pdf) · el informe de Ulrich Drepper (2007) sobre la DRAM, las cachés y cómo programar para ellas, en inglés
- [Intel Skylake en 7-cpu.com](https://www.7-cpu.com/cpu/Skylake.html) · las latencias medidas del procesador de referencia del curso, en inglés
- [Teach Yourself Programming in Ten Years](https://norvig.com/21-days.html) · el ensayo de Peter Norvig con la tabla de latencias, en inglés
- [Latency numbers every programmer should know](https://colin-scott.github.io/personal_website/research/interactive_latency.html) · la lista de latencias con un deslizador por año, en inglés
- [Hard Disk Drives, en Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/file-disks.pdf) · el capítulo gratuito de Remzi y Andrea Arpaci-Dusseau sobre el disco, en inglés
