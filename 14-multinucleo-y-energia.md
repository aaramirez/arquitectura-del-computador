---
titulo: "Muchos núcleos, aceleradores y energía"
curso: "Arquitectura del computador"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Muchos núcleos, aceleradores y energía

*El computador del curso tiene un solo núcleo, segmentado y con caché. El chip de tu equipo tiene varios, de dos tamaños, junto a un procesador gráfico y quizás un acelerador de inteligencia artificial, y todos comparten un presupuesto de vatios que no se puede pasar. Este capítulo cuenta por qué los procesadores dejaron de subir de frecuencia hacia 2005, de dónde sale la potencia que consume un chip y cómo se reparte ese presupuesto entre núcleos grandes, núcleos pequeños y aceleradores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html.

El material de Computación está en proceso de curado: puede tener errores.

## La ley de Moore y el fin de la escala de Dennard: por qué la frecuencia dejó de subir

El computador del curso se armó desde una compuerta NAND hasta un procesador RV32I (la base de enteros de 32 bits de RISC-V, *RISC-V 32-bit Integer*) segmentado en cinco etapas y con caché. Le falta lo que distingue a un chip de hoy: no tiene uno sino varios núcleos, y lo que limita su diseño ya no es cuántos transistores caben, sino cuánta energía se puede gastar sin derretirlo.

> **Imagínalo así.** Una cocina de restaurante crece. Durante años, el dueño contrata a un solo cocinero cada vez más rápido, y cada nuevo cocinero gasta lo mismo en gas que el anterior aunque cocine el doble. Un día eso se acaba: el siguiente cocinero más rápido necesitaría tanto fuego que la cocina se recalienta. Desde entonces el dueño contrata más cocineros normales, uno por fogón, y algunos especialistas que solo hacen pan o solo hacen postres, mucho mejor que cualquiera. El límite ya no es el espacio de la cocina, sino cuánto calor aguanta.

La **ley de Moore** (*Moore's law*) del [capítulo 1](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html), los transistores por chip duplicándose cada dos años, explica de dónde salieron los transistores. Lo que no dice es cuánta energía gasta cada uno, y eso fue lo que cambió hacia 2005.

Lo que hizo valiosos a esos transistores fue otra regla, publicada en 1974 por Robert Dennard y sus colegas de IBM. La **escala de Dennard** (*Dennard scaling*) dice que si todas las dimensiones de un transistor se achican por un factor $k$ y el voltaje también baja por $k$, el transistor conmuta $k$ veces más rápido, gasta $1/k^2$ de la potencia y ocupa $1/k^2$ del área. En la misma superficie caben $k^2$ transistores más, cada uno más rápido, y **la potencia por milímetro cuadrado no cambia**. Durante treinta años, cada generación de fábrica trajo más transistores, más frecuencia y el mismo calor.

*Diagrama: **Cincuenta años de microprocesadores.** Cada punto es un procesador comercial, de 1971 a 2021, en escala logarítmica. Los transistores (morado, en miles) suben sin pausa, de unos pocos miles a decenas de miles de millones. El rendimiento de un solo hilo (azul) se mide con SPECint, la parte de enteros de la prueba de rendimiento de SPEC (*Standard Performance Evaluation Corporation*, la organización que la publica); sube rápido hasta mediados de los 2000 y después se aplana. La frecuencia (naranja, en MHz) sube de menos de 1 MHz a varios miles hasta 2005 y después se queda entre unos 2.000 y 5.000 MHz. La potencia (rosa, en vatios) deja de crecer al ritmo de antes: sube de menos de 1 W a unos 100 W y desde ahí se mueve entre decenas y pocos cientos de vatios. Los núcleos lógicos (verde) son 1 hasta 2005 y después se disparan. La franja vertical marca 2005, el fin de la escala de Dennard. Datos de Karl Rupp, con licencia CC BY 4.0.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-diagrama-1))

La escala de Dennard se rompió a mediados de los 2000 por un detalle de física. Para que un transistor funcione a menos voltaje hay que bajar también su **voltaje de umbral** (*threshold voltage*), el voltaje al que pasa de apagado a encendido. Pero un transistor con el umbral bajo no se apaga del todo: deja pasar una pequeña corriente aun en reposo, la **corriente de fuga** (*leakage current*), que crece muy rápido a medida que el umbral baja. Hacia 2005 el voltaje se quedó cerca de 1 V. Sin bajar el voltaje, achicar los transistores sigue dando más transistores por milímetro, pero cada uno gasta casi lo mismo que antes: la densidad de potencia crece como $k^2$ por generación.

*Diagrama: **La escala de Dennard y lo que pasó después.** Una tabla con lo que cambia cuando la fábrica achica el transistor por un factor $k$ (por ejemplo, $k = 1{,}4$ por generación). Con Dennard (1974 a 2005): dimensiones $1/k$, voltaje $1/k$, frecuencia $k$, potencia por transistor $1/k^2$, transistores por mm² $k^2$ y potencia por mm² 1, sin cambio. Después de 2005: dimensiones $1/k$, voltaje casi fijo, potencia por transistor casi 1 y potencia por mm² $k^2$, casi el doble en cada generación. Abajo, la fórmula de la potencia dinámica, $P = \alpha\,C\,V^2 f$, con cada factor señalado.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-diagrama-2))

## Energía y potencia: voltaje, frecuencia y el muro del calor

Conviene separar dos palabras. La **energía** (*energy*), en julios, es lo que cuesta hacer una tarea: decide cuánto dura la batería. La **potencia** (*power*), en vatios (julios por segundo), es la rapidez con que se gasta: decide cuánto se calienta el chip y qué ventilador necesita. Un procesador que termina una tarea en la mitad del tiempo con el doble de potencia gasta la misma energía, pero se calienta el doble mientras trabaja.

Un circuito CMOS (*Complementary Metal-Oxide-Semiconductor*, metal-óxido-semiconductor complementario) como los del capítulo 3 gasta energía sobre todo cuando sus transistores **conmutan**, porque cada cambio de 0 a 1 carga una pequeña capacitancia. La **potencia dinámica** (*dynamic power*) es

$$
P_{\text{dinámica}} = \alpha \, C \, V^2 f,
$$

donde $\alpha$ es la fracción de transistores que conmutan en cada ciclo, $C$ la capacitancia total que se carga, $V$ el voltaje y $f$ la frecuencia. A eso se suma la **potencia estática** (*static power*), la de la corriente de fuga, que se gasta aunque nada conmute y crece con la temperatura.

La fórmula esconde una trampa: para subir la frecuencia hay que subir el voltaje, porque los transistores conmutan más rápido con más voltaje. En el rango en que trabaja un procesador, $V$ crece más o menos en proporción a $f$, y entonces la potencia dinámica crece **como el cubo de la frecuencia**. Subir la frecuencia un 25 % cuesta casi el doble de potencia ($1{,}25^3 \approx 1{,}95$). Al revés, bajarla un 20 % deja la potencia en la mitad ($0{,}8^3 \approx 0{,}51$).

Todo procesador tiene un **TDP** (*Thermal Design Power*, potencia de diseño térmico): la potencia sostenida que su sistema de enfriamiento puede disipar. Pasarla un rato está permitido, porque el chip tarda segundos en calentarse; pasarla mucho, no. Por eso los procesadores ajustan voltaje y frecuencia miles de veces por segundo según la carga y la temperatura, lo que se llama **DVFS** (*Dynamic Voltage and Frequency Scaling*, escalado dinámico de voltaje y frecuencia). Los modos «turbo» suben la frecuencia por encima de la nominal mientras haya margen de temperatura, y la bajan cuando se acaba. Si aun así el chip se calienta demasiado, se **estrangula** (*thermal throttling*) y baja la frecuencia a la fuerza.

La consecuencia más fuerte del fin de Dennard tiene nombre propio: **silicio oscuro** (*dark silicon*). Un chip actual tiene más transistores de los que puede encender a la vez sin pasar su presupuesto de potencia. Una parte del chip tiene que estar apagada, o trabajando despacio, en cada momento. La pregunta del diseño cambió: ya no es qué hacer con tantos transistores, sino qué hacer con tantos transistores que no se pueden usar todos juntos.

### Práctica (en la terminal): Mira cómo cambia la frecuencia de tus núcleos

Vas a observar la frecuencia del procesador en reposo y mientras abres un programa pesado (un navegador con muchas pestañas, un editor de video, un juego). Son comandos de solo lectura; el de macOS pide la contraseña de administrador.

```
# Windows (PowerShell)
Get-CimInstance Win32_PerfFormattedData_Counters_ProcessorInformation -Filter "Name='_Total'" | Select-Object PercentProcessorPerformance, PercentProcessorTime
taskmgr

# macOS
sudo powermetrics --samplers cpu_power -n 1

# Linux
watch -n1 "grep MHz /proc/cpuinfo"
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq
```

1. Corre el comando con el equipo en reposo y anota la frecuencia (en Windows, `PercentProcessorPerformance` es la frecuencia actual como porcentaje de la nominal; en el Administrador de tareas, mira la pestaña «Rendimiento», «CPU»).
2. Abre el programa pesado y vuelve a mirar mientras carga.
3. Si tu equipo es portátil, repite con y sin el cargador.
4. En Linux, `watch` repite la lectura cada segundo y no termina solo: sal con Ctrl+C. En un procesador ARM, `/proc/cpuinfo` no trae los MHz: usa el segundo comando, que da la frecuencia de cada núcleo en kHz (córrelo de nuevo para ver el cambio).

**Qué observar:** que la frecuencia no es fija. En reposo baja para ahorrar energía; con carga sube, a veces por encima de la nominal (más de 100 % en Windows), y si la carga dura y el equipo se calienta, vuelve a bajar. En Linux, cada núcleo puede estar a una frecuencia distinta; en macOS, `powermetrics` muestra la frecuencia y la potencia por grupo de núcleos. Es el DVFS trabajando frente a ti.

## Multinúcleo y multihilo: más núcleos en lugar de núcleos más rápidos (la programación paralela y la ley de Amdahl están en Computación paralela y GPU)

Si un núcleo más rápido cuesta el cubo, dos núcleos más lentos salen baratos. Un núcleo al 80 % de la frecuencia gasta la mitad de potencia; dos de ellos gastan casi lo mismo que uno a toda velocidad ($2 \times 0{,}51 = 1{,}02$) y, si el trabajo se puede repartir, hacen 1,6 veces más trabajo. Esa cuenta es la que llevó a la industria, hacia 2005, a poner varios núcleos en un chip.

*Diagrama: **Un núcleo rápido o varios lentos, con la misma potencia.** Barras con la potencia y el trabajo por segundo de cuatro diseños, suponiendo que la potencia crece como el cubo de la frecuencia. Un núcleo a frecuencia 1: potencia 1, trabajo 1. Un núcleo a 1,25: potencia 1,95, trabajo 1,25. Dos núcleos a 0,8: potencia 1,02, trabajo 1,6. Cuatro núcleos a 0,63: potencia 1,0, trabajo 2,52. La línea punteada marca el presupuesto de potencia 1. La nota recuerda la condición: los núcleos extra solo sirven si el programa tiene trabajo para todos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-diagrama-3))

Un **procesador multinúcleo** (*multicore processor*) tiene varios núcleos completos en el mismo chip, cada uno con su segmentación (*pipeline*), sus registros y sus cachés de nivel 1 y 2, y suelen compartir una caché de último nivel y el controlador de memoria. Cada núcleo es como el computador del curso, y se le puede dar un programa distinto. Para el sistema operativo, cada núcleo es un procesador más donde planificar hilos.

Que los núcleos compartan memoria trae el problema que el capítulo 12 dejó planteado: si dos núcleos tienen copia de la misma línea en sus cachés y uno escribe, el otro tiene que enterarse. Los protocolos de **coherencia** que lo resuelven, como MESI (por los cuatro estados en que puede estar una línea: *Modified*, *Exclusive*, *Shared* e *Invalid*; modificada, exclusiva, compartida e inválida), están en [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html).

El capítulo 10 presentó la otra manera de aprovechar el hardware: **SMT** (*Simultaneous Multithreading*, multihilo simultáneo), que Intel vende como *Hyper-Threading*. Un solo núcleo mantiene dos juegos de registros y mezcla en su segmentación instrucciones de dos hilos, para llenar las unidades que un solo hilo deja ociosas. Cuesta poca área y suele dar bastante menos que un segundo núcleo, según el programa. Por eso un procesador de 4 núcleos con SMT se presenta como 8 «procesadores lógicos».

El límite está en el software. Un programa que no se puede repartir corre en un solo núcleo, y los demás miran. La **ley de Amdahl** (*Amdahl's law*) mide cuánto acelera un programa según la fracción que se puede paralelizar; cómo se escribe ese programa y cómo se mide su aceleración es el tema de [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html). En el laboratorio se usa solo para ver el efecto sobre el diseño del chip.

> **Laboratorio interactivo: Presupuesto de potencia: reparte vatios entre frecuencia y núcleos y mira el rendimiento y la temperatura de cada diseño**
>
> Elige el presupuesto del equipo (un portátil delgado, un escritorio o una estación de trabajo) y el tipo de programa, y mueve el número de núcleos y la frecuencia. Mira la potencia, la temperatura y el rendimiento, y qué pasa cuando el diseño se pasa del presupuesto. Después pulsa «Buscar el mejor diseño» para cada tipo de programa y compara: ¿cuándo gana un núcleo rápido y cuándo muchos lentos?
>
> Modelo de juguete con números inventados: voltaje = 0,6 V + 0,15 V por GHz; potencia por núcleo = 3,47 × V² × f + 1 W de fuga; frecuencia máxima 5 GHz; temperatura = 25 °C + potencia × (75 °C ÷ presupuesto), con un límite de 100 °C. El rendimiento se mide en «núcleos a 1 GHz» y sigue la ley de Amdahl con la fracción paralela del programa.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-lab-1

## Núcleos grandes y pequeños: big.LITTLE y los diseños híbridos

Un teléfono pasa la mayor parte del día casi sin hacer nada: revisa el correo, mueve una pantalla, espera. Para eso, un núcleo grande fuera de orden, como los del capítulo 10, es un desperdicio: gasta mucha energía en predicción, renombrado y especulación para tareas que un núcleo sencillo en orden hace casi igual de rápido. Pero cuando el usuario abre la cámara o un juego, hace falta toda la potencia.

La respuesta es poner **dos clases de núcleos en el mismo chip**. ARM la presentó en 2011 con el nombre **big.LITTLE**: núcleos grandes, rápidos y costosos en energía, junto a núcleos pequeños, lentos y muy eficientes, que comparten el mismo conjunto de instrucciones para que una tarea pueda pasar de unos a otros sin que el programa lo note. Apple usa la misma idea en sus chips: el M1 de 2020, según su anuncio público, tiene cuatro núcleos de alto rendimiento y cuatro de alta eficiencia. Intel la adoptó en los computadores personales (PC, *personal computer*) con sus núcleos P (*performance*) y E (*efficiency*) desde la generación Alder Lake, de 2021.

El hardware ofrece los núcleos y los sensores; la decisión de qué tarea va a qué núcleo y a qué frecuencia la toma el planificador del sistema operativo, con ayuda del hardware. Es un lazo de control que se repite muchas veces por segundo.

*Diagrama: **Dónde y a qué velocidad corre una tarea.** Cinco participantes con su línea de vida: la tarea, el planificador del sistema operativo, un núcleo pequeño, un núcleo grande y el controlador de energía del chip. ① La tarea se despierta. ② El planificador la pone en un núcleo pequeño, lo más barato primero. ③ Mide su carga, la ve alta y le pide al controlador de energía subir la frecuencia: primero sube el voltaje y después la frecuencia. ④ Sigue sin alcanzar: el planificador la migra al núcleo grande. ⑤ El sensor de temperatura llega al límite y el controlador baja la frecuencia del núcleo grande. ⑥ La tarea termina y el núcleo grande se apaga para no gastar en fuga. A la derecha, las fases: elegir núcleo, ajustar frecuencia, proteger la temperatura.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-diagrama-4))

En Linux, el planificador que hace esto en teléfonos y portátiles se llama *Energy Aware Scheduling* (planificación consciente de la energía): usa un modelo de cuánta energía gasta cada núcleo a cada frecuencia para elegir el lugar más barato que cumpla. Intel agrega un circuito, *Thread Director*, que mide qué tipo de instrucciones ejecuta cada hilo y se lo cuenta al sistema operativo.

### Práctica (en la terminal): Mira si tu procesador tiene núcleos de dos tamaños

Vas a ver si los núcleos de tu procesador son todos iguales o de dos clases, y a qué frecuencia máxima llega cada uno. Cuántos núcleos físicos y procesadores lógicos tiene, y qué es el SMT, ya lo viste en la práctica del [capítulo 10](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html).

```
# Windows (PowerShell)
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed

# macOS
sysctl hw.nperflevels
sysctl hw.perflevel0.name hw.perflevel0.physicalcpu
sysctl hw.perflevel1.name hw.perflevel1.physicalcpu

# Linux
lscpu --extended
cat /sys/devices/system/cpu/cpu*/cpufreq/cpuinfo_max_freq
```

1. En Windows, compara `NumberOfCores` con `NumberOfLogicalProcessors`. Si los lógicos son el doble, todos los núcleos tienen SMT; si quedan en medio (por ejemplo, 12 núcleos y 16 lógicos), el chip es híbrido: los núcleos P tienen dos hilos y los E, uno (4 × 2 + 8 × 1 = 16).
2. En macOS con un chip Apple, `hw.nperflevels` vale 2: `hw.perflevel0` son los núcleos de rendimiento y `hw.perflevel1`, los de eficiencia. En un Mac con Intel esas claves no existen y el comando avisa.
3. En Linux, mira la columna `MAXMHZ` de `lscpu --extended`, o la frecuencia máxima en kHz que da el segundo comando: en un procesador híbrido, los núcleos grandes y los pequeños llegan a frecuencias máximas distintas. En un teléfono o una placa ARM, `lscpu` muestra además un bloque por cada modelo de núcleo.

**Qué observar:** si tu chip es híbrido o no. En una máquina de prueba con Windows y un procesador de escritorio de 2015, salieron 4 núcleos, 8 lógicos y una sola frecuencia máxima: todos los núcleos iguales, con SMT. En un procesador híbrido, los núcleos no son iguales, y un programa que reparte el trabajo en partes iguales espera a los más lentos.

## Sistemas en un chip: procesadores, aceleradores y memoria unificada

Un **sistema en un chip** (*System on a Chip*, SoC) reúne en una misma pieza de silicio casi todo lo que antes eran chips separados en la placa. Un SoC de teléfono o de portátil típico tiene:

- los núcleos de **CPU** (*Central Processing Unit*, unidad central de procesamiento), grandes y pequeños;
- una **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico), con muchas unidades sencillas que hacen la misma operación sobre muchos datos: cientos en un teléfono, miles en una tarjeta gráfica;
- una **NPU** (*Neural Processing Unit*, unidad de procesamiento neuronal), un acelerador para las multiplicaciones de matrices de las redes neuronales, la base de la inteligencia artificial (IA, *artificial intelligence*) actual;
- un **ISP** (*Image Signal Processor*, procesador de señal de imagen), que convierte lo que capta el sensor de la cámara en una foto;
- codificadores y decodificadores de video, el controlador de pantalla, los controladores de memoria, de USB (*Universal Serial Bus*, bus serie universal) y de PCIe (*PCI Express*, el enlace rápido de las tarjetas de expansión), y un enclave de seguridad que guarda las llaves.

Es el mismo razonamiento del silicio oscuro llevado al extremo: si no se pueden encender todos los transistores a la vez, conviene que cada bloque sea un especialista que hace su tarea con mucha menos energía que un núcleo general, y que esté apagado el resto del tiempo. Ver una película no enciende la CPU grande: la decodifica un bloque dedicado.

Otra decisión importante es la **memoria unificada** (*unified memory*). En un PC con tarjeta gráfica, la GPU tiene su propia memoria, y los datos tienen que copiarse por PCIe antes de que la GPU los use. En un SoC, la CPU, la GPU y la NPU leen y escriben la misma memoria física: no hay copia. El M1 de Apple, por ejemplo, se anunció como un SoC de 16.000 millones de transistores en un proceso de 5 nanómetros, con memoria unificada y un motor neuronal de 16 núcleos capaz de 11 billones de operaciones por segundo. El precio de unificar es que todos compiten por el mismo ancho de banda de memoria.

*Diagrama: **Dos maneras de juntar CPU y GPU.** A la izquierda, un PC con tarjeta gráfica: la CPU con su memoria DDR (*Double Data Rate*, doble tasa de datos) en la placa y, al otro lado de un enlace PCIe x16, la GPU con su propia memoria GDDR (*Graphics DDR*, la variante para gráficos). Para que la GPU trabaje sobre una imagen, la imagen cruza el enlace (flecha naranja) y el resultado vuelve. A la derecha, un SoC con memoria unificada: CPU grande, CPU pequeña, GPU, NPU, ISP y video en el mismo chip, unidos por una red interna a una caché compartida y a una sola memoria LPDDR (*Low-Power DDR*, la de bajo consumo), fuera del chip aunque a menudo en el mismo encapsulado, que todos leen sin copiar.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-diagrama-5))

> **Laboratorio interactivo: Un chip por dentro: recorre un sistema en un chip y compara el área de cada bloque con su función**
>
> Toca cada bloque del chip de ejemplo para ver qué hace y qué parte del área ocupa. Después elige una tarea, como una videollamada, un juego o un modelo de IA, y mira qué bloques se encienden, cuáles quedan apagados y qué parte del chip queda como silicio oscuro.
>
> El chip de ejemplo es inventado: sus bloques y sus áreas son ilustrativos y no corresponden a ningún producto. Las fotos anotadas de chips reales que publican los analistas muestran la misma idea: la CPU es solo una parte del chip.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-lab-2

## Aceleradores: GPU, TPU y circuitos a medida (la GPU por dentro está en Computación paralela y GPU)

Un **acelerador** (*accelerator*) es un circuito diseñado para una familia de tareas, que la hace con mucho menos energía por operación que un núcleo de uso general. La ganancia sale de lo que el acelerador **no** tiene: no predice saltos, no reordena, no especula y casi no decodifica instrucciones. En un núcleo fuera de orden, la mayor parte de la energía de una suma se va en buscar, decodificar, renombrar y planificar la instrucción, no en la suma misma.

Hay un espectro entre flexibilidad y eficiencia:

- **CPU**: hace cualquier cosa; la menos eficiente por operación.
- **GPU**: cientos o miles de unidades sencillas que ejecutan la misma instrucción sobre muchos datos. Nació para dibujar píxeles y resultó ideal para el álgebra lineal de la IA. Cómo está organizada por dentro y cómo se programa es tema de [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html).
- **FPGA** (*Field-Programmable Gate Array*, arreglo de compuertas programable en campo): un chip de bloques lógicos y conexiones que se configuran después de fabricado. Sirve para prototipos y para volúmenes chicos.
- **ASIC** (*Application-Specific Integrated Circuit*, circuito integrado de aplicación específica): un circuito a medida para una sola tarea, como los decodificadores de video o los mineros de criptomonedas. El más eficiente y el menos flexible: si la tarea cambia, sirve poco.

El caso más citado es la **TPU** (*Tensor Processing Unit*, unidad de procesamiento de tensores) de Google, un ASIC para la inferencia de redes neuronales que la empresa usa en sus centros de datos desde 2015. El artículo de 2017 que la describe (Jouppi y colegas) cuenta que su corazón es una matriz de 65.536 unidades de **multiplicar y acumular** (*multiply-accumulate*, MAC) de 8 bits, con un pico de 92 billones de operaciones por segundo y 28 MiB de memoria en el chip manejada por software, y que en sus cargas de trabajo era entre 15 y 30 veces más rápida que la CPU y la GPU de su época, con entre 30 y 80 veces más operaciones por vatio.

*Diagrama: **Una matriz sistólica, el corazón de un acelerador de IA.** Una cuadrícula de 4 × 4 unidades de multiplicar y acumular (la de la TPU es de 256 × 256). Los pesos de la red quedan fijos, uno en cada unidad. Los datos de entrada entran por la izquierda, desfasados un ciclo por fila, y avanzan una unidad por ciclo hacia la derecha; las sumas parciales bajan una unidad por ciclo. Cada unidad multiplica el dato que pasa por su peso y lo suma a lo que viene de arriba. Abajo salen los resultados de la multiplicación de matrices. Ningún dato se lee de la memoria más de una vez: pasa de vecino a vecino, como un latido, de ahí el nombre. A la derecha, el espectro de flexibilidad y eficiencia: CPU, GPU, FPGA, ASIC.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html#14-diagrama-6))

La **matriz sistólica** (*systolic array*) de la figura explica también otra palanca de los aceleradores de IA: la **precisión reducida** (*reduced precision*). Un multiplicador de enteros de 8 bits ocupa una fracción del área y de la energía de uno de punto flotante de 32 bits como los del capítulo 2, y para muchas redes neuronales la pérdida de exactitud no se nota. Cómo se entrena un modelo repartido en muchos aceleradores está en el capítulo de paralelismo en la IA de [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html).

## RISC-V y el hardware abierto

Para fabricar un procesador ARM hay que pagar una licencia; para fabricar uno x86, en la práctica, hay que ser Intel o AMD. **RISC-V**, el conjunto de instrucciones de todo este curso, nació en 2010 como un proyecto de investigación en la Universidad de California en Berkeley con otra regla: la especificación es **abierta** y sin regalías. Cualquiera puede diseñar, fabricar y vender un procesador RISC-V sin pedir permiso ni pagar. La organización que mantiene el estándar se fundó en 2015 como RISC-V Foundation y hoy es RISC-V International, con sede en Suiza.

Abierto no quiere decir gratis en todos los sentidos. La **ISA** (*Instruction Set Architecture*, arquitectura del conjunto de instrucciones) es abierta; cada **implementación** puede ser abierta o cerrada. Hay núcleos de código abierto, como Rocket y BOOM, de Berkeley, o CVA6, del grupo OpenHW, y hay núcleos comerciales de empresas que venden su diseño, como pasa con ARM. Lo que cambia es que todos cumplen el mismo contrato, y el software escrito para uno corre en los demás.

La otra idea de RISC-V es la **modularidad**. La base, RV32I o RV64I, es pequeña y no cambia; encima se suman **extensiones** con letra: M para multiplicar y dividir, A para operaciones atómicas, F y D para punto flotante, C para instrucciones comprimidas de 16 bits, V para vectores. Un microcontrolador lleva la base y poco más; un procesador de servidor lleva casi todas. Y quien diseña un acelerador puede agregar sus propias instrucciones en el espacio que la especificación reserva para eso, sin romper la compatibilidad. Esa libertad es la que hizo de RISC-V una base frecuente para microcontroladores, controladores dentro de otros chips y aceleradores, y también para la enseñanza.

## Medir el rendimiento: *benchmarks*, contadores de hardware y por qué un solo número engaña

Con tantos núcleos, frecuencias y aceleradores, ¿cómo se compara un chip con otro? La ecuación de hierro del capítulo 8 sigue valiendo: el tiempo es instrucciones por ciclos por instrucción por tiempo de ciclo. Ninguno de los tres factores basta solo, y por eso **la frecuencia no es el rendimiento**: un procesador a 3 GHz que hace 4 instrucciones por ciclo le gana a uno de 4 GHz que hace 2.

Un ***benchmark*** (prueba de rendimiento) es un conjunto fijo de programas que se ejecutan y se cronometran en las mismas condiciones. Los más conocidos:

- **SPEC CPU 2017**, de la organización SPEC de la primera figura, con 43 programas reales (compiladores, compresores, simuladores) agrupados en dos medidas: *SPECspeed*, cuánto tarda una copia, y *SPECrate*, cuántas copias por unidad de tiempo con todos los núcleos.
- **MLPerf**, de MLCommons, para entrenamiento e inferencia de IA.
- *Benchmarks* de consumo, como Geekbench, que combinan pruebas cortas para teléfonos y PC.

Para entender **por qué** un programa tarda lo que tarda, el procesador trae **contadores de hardware** (*hardware performance counters*): registros que cuentan ciclos, instrucciones terminadas, fallos de caché, fallos de TLB (*Translation Lookaside Buffer*, la caché que guarda las traducciones de direcciones virtuales), saltos mal predichos. Con ellos se calcula, por ejemplo, el **IPC** (*instructions per cycle*, instrucciones por ciclo), el inverso del CPI (*cycles per instruction*, ciclos por instrucción) del capítulo 8. En RISC-V, `cycle` e `instret` son CSR (*Control and Status Registers*, registros de control y estado, los del capítulo 13) que cualquier modo puede leer si el modo M lo permite. En Linux, la herramienta `perf stat` los lee para cualquier programa; en Windows y macOS hay herramientas de los fabricantes.

Un solo número engaña por varias razones:

- **Un hilo o todos.** Un chip con muchos núcleos pequeños gana en *SPECrate* y puede perder en *SPECspeed*.
- **Pico o sostenido.** Los TOPS (*tera operations per second*, billones de operaciones por segundo) de una NPU o los TFLOPS (*tera floating-point operations per second*, billones de operaciones de punto flotante por segundo) de una GPU son el máximo teórico, con todas las unidades ocupadas; un programa real usa una fracción. Y un portátil delgado mide bien los primeros segundos, antes de calentarse y estrangularse.
- **Qué programas.** Un *benchmark* mide sus programas, no los tuyos. Si el tuyo depende de la memoria, la frecuencia importa poco.
- **El promedio.** SPEC resume con la **media geométrica** (*geometric mean*) de las razones de cada programa contra una máquina de referencia, porque la media aritmética deja que un solo programa muy favorable domine el resultado.

La regla del capítulo 1 de [Algoritmos](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html) vale aquí también: analizar primero, medir después con tu propia carga, y explicar la diferencia.

> **Un caso real.** En mayo de 2004, Intel canceló el sucesor de su Pentium 4, con nombre en clave Tejas, que debía seguir subiendo la frecuencia, y anunció que su camino serían los procesadores de dos núcleos. Unos meses después también canceló el Pentium 4 de 4 GHz que había prometido: el modelo más rápido que llegó a vender fue de 3,8 GHz. La arquitectura del Pentium 4 se había diseñado para frecuencias muy altas, con una segmentación de más de 20 etapas como los del capítulo 9, y chocó de frente con el muro de la potencia: más frecuencia significaba más calor del que un PC de escritorio podía sacar. En 2005 llegaron los primeros procesadores de escritorio de dos núcleos de Intel y de AMD, y la carrera de los gigahercios se convirtió en la carrera de los núcleos, como muestran los datos de la primera figura del capítulo.

> **En la práctica.** **La batería del teléfono.** Cuando un teléfono anuncia «todo el día de batería», lo que hay detrás es este capítulo entero: núcleos pequeños para la mayor parte del tiempo, núcleos grandes encendidos por ráfagas cortas, decodificación de video y procesamiento de la cámara en bloques dedicados, un planificador que conoce cuánta energía gasta cada núcleo a cada frecuencia y bloques apagados todo lo posible para no perder en fuga. Las mismas ideas llegaron a los portátiles y a los servidores, donde la factura de electricidad y el enfriamiento de un centro de datos pesan tanto como el precio de los chips.

## La idea clave

La ley de Moore siguió dando transistores, pero la **escala de Dennard** dejó de hacerlos baratos en energía hacia 2005: sin poder bajar el voltaje, subir la frecuencia cuesta potencia que crece como su cubo, y el calor puso un techo. La industria cambió la frecuencia por el **paralelismo**: varios **núcleos**, **SMT**, núcleos **grandes y pequeños** que se reparten el trabajo según la carga, y **aceleradores** como la GPU y la NPU, que gastan mucha menos energía por operación porque solo saben hacer una cosa. El **sistema en un chip** los junta con memoria unificada, y el **DVFS** ajusta voltaje y frecuencia según el presupuesto. Medir todo esto con un solo número engaña: hay que saber qué mide cada *benchmark* y qué cuentan los contadores. Hoy el límite no son los transistores sino la energía: el diseño gana rendimiento repartiendo el trabajo entre muchos núcleos y aceleradores.

## Pruébate

### Pruébate

- **¿Qué decía la escala de Dennard y por qué dejó de cumplirse?**
  Respuesta: Que al achicar el transistor por $k$ y bajar el voltaje por $k$, la potencia por milímetro cuadrado no cambia. Dejó de cumplirse porque el voltaje no pudo seguir bajando: un umbral más bajo dispara la corriente de fuga.
- **Si un procesador baja su frecuencia un 20 % y su voltaje en la misma proporción, ¿cuánto baja su potencia dinámica?**
  Respuesta: A $0{,}8^3 \approx 0{,}51$ de la original, casi la mitad, porque $P = \alpha C V^2 f$ y bajan a la vez $V$ y $f$.
- **¿Por qué dos núcleos a 0,8 de la frecuencia pueden hacer más trabajo que uno a toda velocidad con la misma potencia?**
  Respuesta: Porque cada uno gasta 0,51 de la potencia de un núcleo a toda velocidad, y juntos 1,02. Si el programa reparte el trabajo, hacen 1,6 veces más; si no se puede repartir, el segundo núcleo no sirve.
- **¿Qué diferencia hay entre energía y potencia, y cuál decide la duración de la batería?**
  Respuesta: La energía (julios) es lo que cuesta una tarea; la potencia (vatios) es la rapidez con que se gasta. La batería la decide la energía; el calor y el ventilador, la potencia.
- **¿Por qué un acelerador gasta menos energía por operación que un núcleo de CPU?**
  Respuesta: Porque no gasta energía en buscar, decodificar, renombrar, predecir y especular cada instrucción: dedica casi todos sus transistores a la operación misma, y en una matriz sistólica cada dato pasa de vecino a vecino sin volver a leerse de la memoria.
- **¿Por qué un procesador a 4 GHz puede ser más lento que uno a 3 GHz?**
  Respuesta: Porque el tiempo depende también de cuántas instrucciones ejecuta por ciclo y de cuántas necesita el programa. Uno a 3 GHz con IPC 4 hace 12.000 millones de instrucciones por segundo; uno a 4 GHz con IPC 2, solo 8.000 millones.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un nanómetro en el nombre de un proceso de fabricación («5 nm», «3 nm») y por qué ya no corresponde a ninguna medida real del transistor?
   Pista: busca «process node naming marketing gate pitch».
2. ¿Qué son los transistores FinFET y GAA (*gate-all-around*) y qué problema de la fuga atacan?
   Pista: busca «FinFET gate-all-around leakage short channel».
3. ¿Qué fracción del chip predijeron Esmaeilzadeh y colegas (2011) como silicio oscuro, y para qué nodo de fabricación?
   Pista: busca «Dark Silicon and the End of Multicore Scaling».
4. ¿Qué son los *chiplets* y por qué los fabricantes empezaron a armar procesadores con varias piezas de silicio en lugar de una?
   Pista: busca «chiplets UCIe yield».
5. ¿Qué es la ley de Gustafson y en qué se diferencia de la de Amdahl?
   Pista: busca «Gustafson's law weak scaling».
6. ¿Qué formatos numéricos como bfloat16 o FP8 usan los aceleradores de IA y qué sacrifican?
   Pista: busca «bfloat16 FP8 E4M3 exponent mantissa».

## Para saber más

### Para saber más

- [Microprocessor Trend Data, de Karl Rupp](https://github.com/karlrupp/microprocessor-trend-data) · los datos de cincuenta años de procesadores que usa la primera figura, con licencia CC BY 4.0, en inglés
- [In-Datacenter Performance Analysis of a Tensor Processing Unit](https://arxiv.org/abs/1704.04760) · el artículo de 2017 que describe la primera TPU de Google, en inglés
- [Energy Aware Scheduling, documentación del núcleo Linux](https://docs.kernel.org/scheduler/sched-energy.html) · cómo el planificador de Linux elige núcleo con un modelo de energía, en inglés
- [Acerca de RISC-V International](https://riscv.org/about/) · la historia y la organización del estándar abierto, en inglés
