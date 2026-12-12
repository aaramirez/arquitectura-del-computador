# Arquitectura del computador

> De la compuerta lógica al procesador, la memoria y el conjunto de instrucciones, hasta donde empieza el sistema operativo, con un computador que se arma en la página desde la compuerta NAND.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/arquitectura-del-computador/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Del bit a la compuerta

Qué hay dentro del computador, cómo se escribe todo con ceros y unos y cómo unos interruptores bastan para calcular y para recordar.

### 01. Qué hay dentro de un computador

Procesador, memoria, almacenamiento y buses, la máquina de von Neumann y las capas que separan una app del transistor.

- Una cocina como analogía: el cocinero, la mesa, la despensa y el pasillo
- Las piezas: procesador, memoria principal, almacenamiento, buses y dispositivos
- La máquina de von Neumann (1945): el programa también es un dato
- Las capas de abstracción: de la app al lenguaje, al ensamblador, a la microarquitectura y al transistor
- Arquitectura frente a microarquitectura: el contrato y la implementación
- Historia breve: ENIAC, el transistor, el circuito integrado, el microprocesador 4004 y la ley de Moore
- Leer la ficha técnica de un equipo: núcleos, gigahercios, caché, RAM y SSD

**Laboratorios**

- Recorrido por una placa: toca cada pieza y mira qué hace, cuánto tarda en responder y cuánto guarda
- Baja de capa: una línea de Python vista como código de bytes, como ensamblador y como bits

**Prácticas**

- Mira qué procesador y cuánta memoria tiene tu equipo: `lscpu` y `free -h` en Linux, `sysctl -n machdep.cpu.brand_string hw.memsize` en macOS, `Get-CimInstance Win32_Processor` en PowerShell. Qué observar: el número de núcleos, la frecuencia y la arquitectura (x86-64 o ARM)

**La idea clave:** El computador es una pila de abstracciones: cada capa ofrece un contrato a la de arriba y esconde cómo lo cumple.

### 02. Representar información con bits

Binario y hexadecimal, enteros con y sin signo, complemento a dos, punto flotante IEEE 754 y texto en UTF-8.

- Un bit, un byte y por qué dos estados bastan
- Contar en binario y en hexadecimal
- Enteros sin signo, desbordamiento y aritmética modular
- Enteros con signo: magnitud y signo, complemento a uno y complemento a dos
- Punto flotante IEEE 754: signo, exponente y mantisa, y por qué 0,1 + 0,2 no da 0,3
- Texto: ASCII, Unicode y UTF-8
- Orden de los bytes: *little endian* y *big endian*

**Laboratorios**

- Conversor de bits: prende y apaga los 8 bits de un byte y mira el valor sin signo, con signo, en hexadecimal y como carácter
- El reloj del complemento a dos: suma hasta desbordar y mira dónde cae el número
- Disecciona un flotante: escribe un número y mira sus 32 bits, el error de redondeo y el siguiente número representable

**Prácticas**

- Pregunta el orden de bytes de tu equipo: `python3 -c "import sys; print(sys.byteorder)"` (en Windows, `python` en lugar de `python3`). Qué observar: que casi todos los equipos actuales responden *little*

**La idea clave:** Los bits no significan nada por sí solos: el significado lo pone la interpretación que acordamos.

### 03. Compuertas lógicas y álgebra de Boole

Del transistor como interruptor a las compuertas, la NAND universal y la simplificación de circuitos.

- El transistor como interruptor que se controla con electricidad
- CMOS: dos transistores que se complementan y por qué casi no consumen en reposo
- Las compuertas NOT, AND, OR, XOR, NAND y NOR y sus tablas de verdad
- Álgebra de Boole: leyes, De Morgan y formas canónicas (el álgebra como retículo está en Matemáticas discretas)
- La NAND es universal: todo circuito se arma con una sola compuerta
- Simplificar: mapas de Karnaugh y el retardo de propagación
- El computador del curso arranca: una compuerta NAND y nada más

**Laboratorios**

- Simulador de compuertas: conecta interruptores, compuertas y luces, y mira la tabla de verdad que se arma sola
- Solo con NAND: construye NOT, AND y OR y cuenta cuántas compuertas usó cada una
- Mapa de Karnaugh: marca los unos de una función y mira el circuito simplificado

**La idea clave:** Una sola compuerta, repetida y conectada, basta para construir cualquier función lógica.

### 04. Circuitos combinacionales: sumar y elegir

Multiplexores, decodificadores, sumadores y la ALU que hace las cuentas del procesador.

- Circuitos sin memoria: la salida depende solo de la entrada
- Multiplexor y decodificador: elegir y direccionar
- El medio sumador y el sumador completo
- Sumador con acarreo en cascada y su retardo
- Acarreo anticipado: sumar más rápido con más compuertas
- Restar con el mismo sumador gracias al complemento a dos
- La ALU: suma, resta, AND, OR, comparaciones y las banderas cero, signo y desbordamiento

**Laboratorios**

- Sumador de 8 bits: escribe dos números y mira el acarreo viajar de bit en bit, con el tiempo que tarda
- Cascada frente a acarreo anticipado: mueve el ancho de 4 a 64 bits y compara retardo y número de compuertas
- La ALU del curso: elige la operación con las líneas de control y mira el resultado y las banderas

**La idea clave:** Más compuertas pueden comprar menos tiempo: el diseño de hardware es un intercambio entre área y velocidad.

### 05. Circuitos secuenciales: el reloj y la memoria

Cerrojos, flip-flops, registros, contadores, máquinas de estados y las celdas de SRAM y DRAM.

- Recordar con un lazo: el cerrojo SR
- El reloj: un pulso que pone a todos de acuerdo
- El flip-flop D y el registro
- Contadores y el contador de programa
- Máquinas de estados finitos en hardware: Moore y Mealy (la teoría de autómatas está en Teoría de la computación)
- Memoria: SRAM con seis transistores y DRAM con un capacitor que se descarga
- Cómo se direcciona una memoria: filas, columnas y el banco de registros

**Laboratorios**

- Cerrojo en cámara lenta: activa S y R y mira cómo el lazo retiene el bit
- Un semáforo como máquina de estados: dibuja los estados y mira el circuito que resulta, ciclo a ciclo
- La celda de DRAM: mira el capacitor perder la carga y el refresco que la salva

**La idea clave:** Un lazo de realimentación convierte un circuito que calcula en uno que recuerda; el reloj decide cuándo.

## Parte 2 · El procesador

El contrato entre el software y el hardware, cómo se ejecuta una instrucción y cómo se ejecutan muchas a la vez.

### 06. El conjunto de instrucciones

El idioma del procesador: registros, formatos, modos de direccionamiento y el ensamblador de RISC-V.

- La ISA como contrato: lo que el programador ve y lo que el hardware promete
- Registros, memoria e instrucciones de carga y almacenamiento
- Formatos de instrucción y su codificación en 32 bits
- Modos de direccionamiento: inmediato, registro, base más desplazamiento
- Saltos y bifurcaciones: cómo se escribe un `if` y un `while`
- RISC frente a CISC: RISC-V, ARM y x86-64
- El programa del curso, sumar una lista, en ensamblador de RISC-V

**Laboratorios**

- Ensamblador en vivo: escribe instrucciones RV32I y mira su codificación en bits y su efecto en los registros
- La misma suma en RISC-V y en x86-64: cuenta instrucciones, bytes y accesos a memoria

**Prácticas**

- Abre Compiler Explorer (godbolt.org) y compila una función de C que suma un arreglo para RISC-V, ARM y x86-64. Qué observar: cuántas instrucciones produce cada uno y cuáles leen memoria

**La idea clave:** La ISA separa el software del hardware: el mismo programa corre en procesadores muy distintos que cumplen el mismo contrato.

### 07. Funciones, la pila y el montículo

Cómo se llama a una función en lenguaje de máquina: convención de llamada, marco de pila y el mapa de memoria de un programa.

- Del C al ensamblador: variables, expresiones y ciclos (la traducción completa está en Compiladores)
- Llamar y volver: la dirección de retorno
- La convención de llamada: argumentos, valor de retorno y registros que se guardan
- El marco de pila: variables locales, puntero de marco y dirección de retorno
- Recursión vista desde la pila
- El mapa de memoria de un programa: código, datos, montículo y pila
- Por qué escribir fuera de un arreglo es peligroso (la explotación está en Seguridad informática)

**Laboratorios**

- La pila en vivo: ejecuta una función recursiva paso a paso y mira los marcos apilarse y desapilarse
- Mapa de memoria: declara variables globales, locales y dinámicas y mira en qué región cae cada una

**Prácticas**

- En Compiler Explorer, compila una función recursiva con y sin optimización. Qué observar: las instrucciones que guardan la dirección de retorno y cómo el optimizador a veces quita la recursión

**La idea clave:** Cada llamada a función deja un marco en la pila; la convención de llamada es el acuerdo que permite combinar código de distintos autores.

### 08. La ruta de datos y la unidad de control

Buscar, decodificar y ejecutar: el procesador del curso ejecuta una instrucción por ciclo.

- El ciclo de instrucción: buscar, decodificar, ejecutar, acceder a memoria y escribir
- La ruta de datos de un ciclo: contador de programa, memoria, banco de registros y ALU
- La unidad de control: de la instrucción a las señales
- Control cableado y control microprogramado
- Rendimiento: la ecuación de hierro (instrucciones × ciclos por instrucción × tiempo de ciclo)
- Por qué un ciclo único es lento: la instrucción más lenta marca el reloj
- El computador del curso ejecuta su primer programa completo

**Laboratorios**

- Procesador de un ciclo: ejecuta el programa de la lista instrucción por instrucción y mira qué cables se encienden
- Calculadora de rendimiento: mueve frecuencia, CPI e instrucciones y compara dos procesadores

**La idea clave:** El rendimiento es el producto de tres factores; mejorar uno a costa de otro puede no ganar nada.

### 09. Segmentación: el *pipeline*

Una línea de montaje de instrucciones, sus riesgos y las técnicas que los resuelven.

- La lavandería como analogía: lavar, secar y doblar a la vez
- Las cinco etapas del *pipeline* clásico
- Riesgos estructurales, de datos y de control
- Adelantamiento (*forwarding*) y burbujas
- Saltos: predicción estática, dinámica y el búfer de destinos
- Cuánto se gana de verdad: CPI con riesgos
- El computador del curso se segmenta

**Laboratorios**

- Diagrama del *pipeline*: ejecuta el programa de la lista y mira las burbujas aparecer; activa el adelantamiento y mira cuántas desaparecen
- Predictor de saltos: elige un predictor de 1 o 2 bits y mira su tasa de aciertos en un ciclo `for` y en datos al azar

**La idea clave:** Segmentar no acelera una instrucción: acelera el flujo de instrucciones, siempre que los riesgos no lo detengan.

### 10. Paralelismo a nivel de instrucción

Superescalares, ejecución fuera de orden, el algoritmo de Tomasulo, renombrado de registros y especulación.

- Emitir varias instrucciones por ciclo: superescalar y VLIW
- Dependencias verdaderas, falsas y de salida
- Renombrado de registros
- Ejecución fuera de orden: el algoritmo de Tomasulo y el búfer de reordenamiento
- Especulación: ejecutar antes de saber si hacía falta
- Spectre y Meltdown: cuando la especulación deja rastros (los ataques están en Seguridad informática)
- Hilos simultáneos (SMT o *hyper-threading*)

**Laboratorios**

- Tomasulo paso a paso: mira las estaciones de reserva, el renombrado y el orden en que terminan las instrucciones
- Mueve el ancho de emisión de 1 a 8 y mira cuánto paralelismo hay de verdad en un programa

**La idea clave:** El procesador moderno reordena tu programa por dentro y te devuelve los resultados como si lo hubiera ejecutado en orden.

## Parte 3 · La memoria

El procesador es rápido y la memoria es lenta: la jerarquía y la caché esconden la diferencia.

### 11. La jerarquía de memoria

Registros, cachés, RAM, SSD y disco: localidad, latencias y por qué la memoria es el cuello de botella.

- El muro de la memoria: el procesador se aceleró mucho más que la RAM
- La biblioteca como analogía: el escritorio, el estante y el depósito
- Localidad temporal y espacial
- La pirámide: tamaño, latencia y costo de cada nivel
- DRAM por dentro: bancos, filas abiertas y DDR
- Almacenamiento: disco magnético y memoria flash (el SSD visto por el sistema operativo está en Sistemas operativos)
- Los números que todo programador debería conocer

**Laboratorios**

- Escala humana: si un ciclo durara un segundo, cuánto tardaría cada nivel de la jerarquía
- La montaña de la memoria: recorre arreglos de 1 KB a 1 GB en tu navegador y mira los escalones de latencia donde se acaba cada nivel de caché

**Prácticas**

- Mira los tamaños de caché de tu procesador: `lscpu --caches` en Linux, `sysctl hw.l1dcachesize hw.l2cachesize` en macOS, `Get-CimInstance Win32_CacheMemory` en PowerShell. Qué observar: cuántas veces más grande es cada nivel que el anterior

**La idea clave:** La jerarquía funciona porque los programas reusan lo que acaban de tocar y lo que está al lado.

### 12. La caché por dentro

Líneas, etiquetas, correspondencia directa y asociativa, reemplazo, escritura y el tiempo medio de acceso.

- Una línea de caché: etiqueta, índice y desplazamiento
- Correspondencia directa, asociativa por conjuntos y totalmente asociativa
- Políticas de reemplazo: LRU, aleatoria y sus aproximaciones
- Escritura inmediata y escritura diferida
- Las tres C de los fallos: obligatorios, de capacidad y de conflicto
- Tiempo medio de acceso y cachés de varios niveles
- Escribir código que respeta la caché
- Varios núcleos con su propia caché: el problema de la coherencia (MESI está en Computación paralela y GPU)

**Laboratorios**

- Simulador de caché: elige tamaño, asociatividad y tamaño de línea, ejecuta un patrón de accesos y mira aciertos y fallos
- Clasifica fallos: el mismo programa con caché directa y asociativa, y cuántos fallos de conflicto desaparecen
- El computador del curso gana una caché: mira cuánto baja el tiempo del programa de la lista

**La idea clave:** La caché adivina qué vas a usar; el código que recorre la memoria en orden la hace acertar.

## Parte 4 · La frontera y el chip de hoy

Lo que el hardware ofrece para que exista un sistema operativo, y el procesador de hoy: muchos núcleos con un presupuesto de energía.

### 13. Entrada y salida, interrupciones y privilegios

Lo que el hardware pone para que exista un sistema operativo: E/S mapeada en memoria, interrupciones, DMA, modos de privilegio, la MMU y el arranque.

- Buses y registros de dispositivo: del bus compartido a PCIe y USB, y la E/S mapeada en memoria
- Sondeo, interrupciones y DMA vistos desde el hardware (cómo los usa el núcleo está en Sistemas operativos)
- Excepciones, trampas e interrupciones: el vector, guardar el estado y saltar al manejador
- Por qué un programa no puede apagar el computador: modo usuario y modo supervisor, anillos de x86 y niveles de excepción de ARM y RISC-V
- La instrucción de llamada al sistema y el regreso (qué hace el núcleo con ella está en Sistemas operativos)
- La MMU y la TLB: traducir direcciones en hardware (la memoria virtual y las tablas de páginas están en Sistemas operativos)
- Encender el equipo: el vector de reinicio, el firmware y el primer código que corre; la virtualización asistida por hardware, en una línea
- El teclado del computador del curso: una tecla de punta a punta

**Laboratorios**

- Una tecla en cámara lenta: del dispositivo a la interrupción, al manejador y de vuelta al programa
- Sondeo, interrupción o DMA: mueve la velocidad del dispositivo y mira cuántos ciclos gasta el procesador en cada caso
- Cruce de privilegio: un programa intenta una instrucción prohibida y mira la excepción, el cambio de modo y el regreso

**Prácticas**

- Lista los dispositivos conectados al bus PCIe y USB: `lspci` y `lsusb` en Linux, `system_profiler SPPCIDataType SPUSBDataType` en macOS, `Get-PnpDevice -PresentOnly` en PowerShell. Qué observar: cuántos controladores hay que nunca has visto por fuera

**La idea clave:** El sistema operativo solo puede proteger lo que el hardware le permite: modos de privilegio, interrupciones y la MMU son su punto de apoyo.

### 14. Muchos núcleos, aceleradores y energía

El fin de la escala de Dennard, los multinúcleos, los SoC, las GPU y el presupuesto de energía que manda en el diseño actual.

- La ley de Moore y el fin de la escala de Dennard: por qué la frecuencia dejó de subir
- Energía y potencia: voltaje, frecuencia y el muro del calor
- Multinúcleo y SMT: más núcleos en lugar de núcleos más rápidos (la programación paralela y la ley de Amdahl están en Computación paralela y GPU)
- Núcleos grandes y pequeños: big.LITTLE y los diseños híbridos
- Sistemas en un chip: CPU, GPU, NPU y memoria unificada
- Aceleradores: GPU, TPU y circuitos a medida (la GPU por dentro está en Computación paralela y GPU)
- RISC-V y el hardware abierto
- Medir el rendimiento: *benchmarks*, contadores de hardware y por qué un solo número engaña

**Laboratorios**

- Presupuesto de potencia: reparte vatios entre frecuencia y núcleos y mira el rendimiento y la temperatura de cada diseño
- Un chip por dentro: recorre un sistema en un chip y compara el área de cada bloque con su función

**Prácticas**

- Mide la frecuencia y la carga de tus núcleos mientras abres un programa pesado: `watch -n1 "grep MHz /proc/cpuinfo"` en Linux, `sudo powermetrics --samplers cpu_power -n 1` en macOS (requiere permisos), el Administrador de tareas en Windows. Qué observar: cómo cambia la frecuencia con la carga y cuántos núcleos trabajan

**La idea clave:** Hoy el límite no son los transistores sino la energía: el diseño gana rendimiento repartiendo el trabajo entre muchos núcleos y aceleradores.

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

---

# Representar información con bits

*En la memoria del computador del curso, la palabra de la dirección 0x0C guarda 00560633 y la de 0x10C guarda un 9. Son números, y también pueden ser una instrucción, un precio, una letra o un color: depende de cómo se lean. Este capítulo enseña las lecturas que se usan en todos los computadores de hoy: binario y hexadecimal, enteros con y sin signo, el complemento a dos, el punto flotante IEEE 754, el texto en UTF-8 y el orden de los bytes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un bit, un byte y por qué dos estados bastan

> **Imagínalo así.** Imagina que tienes que mandar mensajes a un barco lejano con una linterna. Podrías acordar diez intensidades de luz, una para cada dígito, pero con niebla y a dos kilómetros nadie distingue la intensidad 6 de la 7. En cambio, «prendida» o «apagada» se distingue siempre. Si el mensaje es largo, mandas más destellos, pero cada destello llega bien.

Los computadores hacen lo mismo. Dentro del chip, un valor es un voltaje en un cable, y los voltajes tiemblan: hay ruido, interferencia de los cables vecinos, variaciones de temperatura. Si cada cable tuviera que distinguir diez niveles, un pequeño temblor cambiaría un 6 por un 7. Con dos niveles, alto y bajo, el margen es enorme. En la lógica de 3,3 V que se usa en muchos circuitos, cualquier voltaje por debajo de 0,8 V se lee como 0 y cualquiera por encima de 2,0 V se lee como 1. Entre los dos hay una zona prohibida que el circuito atraviesa rápido y nunca usa para leer.

*Diagrama: **Dos estados resisten el ruido.** Una señal real en un cable durante ocho intervalos de tiempo, con su temblor. Abajo, la franja de 0 a 0,8 V, donde el circuito lee 0; arriba, la franja de 2,0 a 3,3 V, donde lee 1; en el medio, la zona prohibida. Aunque la señal nunca está quieta, cada intervalo cae con holgura en una de las dos franjas, y la lectura es 0 0 0 1 1 0 0 1. Debajo, la misma secuencia leída como número: 25.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-diagrama-1))

Cada uno de esos valores es un **bit** (*binary digit*, dígito binario): la unidad mínima de información, un 0 o un 1. La palabra la inventó el estadístico John Tukey en 1947 y la publicó Claude Shannon en 1948, en el artículo que fundó la teoría de la información. Con un bit hay dos posibilidades; con dos bits, cuatro (00, 01, 10, 11), y con $n$ bits, $2^n$. Con 8 bits hay 256 combinaciones; con 32, más de 4.000 millones.

Los bits se agrupan. Un **byte** (*byte*) son 8 bits, la unidad con que se miden la memoria y los archivos; la palabra es de Werner Buchholz, de IBM, en 1956, y el tamaño de 8 bits lo fijó el IBM System/360 en 1964. Medio byte, 4 bits, es un **nibble**. Y una **palabra** (*word*) es el tamaño con que el procesador trabaja de una vez: en el computador del curso, que usa RV32I, la ISA (el conjunto de instrucciones) que presentó el capítulo 1, una palabra son 32 bits, 4 bytes. Por eso el programa de la lista avanza de 4 en 4: cada instrucción y cada número de la lista ocupan una palabra.

Lo importante de este capítulo cabe en una frase: **los bits no traen etiqueta**. La palabra `00560633` de la dirección 0x0C es una instrucción porque el procesador la busca como instrucción; si un programa la leyera como número, sería el 5.637.683. El resto del capítulo son las lecturas que se han acordado.

## Contar en binario y en hexadecimal

Contamos en **base 10**: en 25, el 2 vale dos decenas y el 5, cinco unidades. Cada posición vale diez veces la de su derecha. El **binario** (*binary*) es lo mismo con base 2: cada posición vale el doble de la de su derecha, y solo hay dos cifras, 0 y 1. De derecha a izquierda, las posiciones de un byte valen 1, 2, 4, 8, 16, 32, 64 y 128.

El total del programa de la lista, 25, en binario es `11001`: $16 + 8 + 1 = 25$. En un byte se completa con ceros a la izquierda: `00011001`. Para pasar de decimal a binario se divide por 2 una y otra vez, anotando los restos; los restos leídos de abajo arriba son el número en binario.

*Diagrama: **El 25 en binario y en hexadecimal.** A la izquierda, el método de las divisiones: 25 entre 2 da 12 y resto 1; 12 entre 2, 6 y resto 0; luego 3 y resto 0, 1 y resto 1, 0 y resto 1. Los restos, leídos de abajo arriba, dan 11001. A la derecha, el byte 00011001 con el peso de cada posición, de 128 a 1: los unos están en 16, 8 y 1, y suman 25. Abajo, el byte partido en dos grupos de 4 bits: 0001 es 1 y 1001 es 9, así que en hexadecimal es 0x19.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-diagrama-2))

Escribir 32 ceros y unos es incómodo y fácil de equivocar. Por eso se usa el **hexadecimal** (*hexadecimal*), base 16: las cifras van de 0 a 9 y siguen con A (10), B (11), C (12), D (13), E (14) y F (15). Su ventaja es que **cada cifra hexadecimal son exactamente 4 bits**: para traducir, se parte el binario en grupos de 4 desde la derecha y se reemplaza cada grupo. `0001 1001` es `19`, y la instrucción `0000 0000 0101 0110 0000 0110 0011 0011` es `00560633`. Para no confundir el hexadecimal con el decimal, se le pone el prefijo `0x`: 0x19 es 25, y 19 es diecinueve.

Las direcciones de memoria, los colores de una página web (`#FF0000` es rojo puro: 255 de rojo, 0 de verde y 0 de azul), las direcciones físicas de las tarjetas de red y los códigos de error de muchos sistemas se escriben en hexadecimal por la misma razón: es binario abreviado.

## Enteros sin signo, desbordamiento y aritmética modular

La lectura más simple de un grupo de bits es como **entero sin signo** (*unsigned integer*): la suma de los pesos de las posiciones que tienen un 1. Con $n$ bits se representan los números de 0 a $2^n - 1$: con 8 bits, de 0 a 255; con 32 bits, de 0 a 4.294.967.295. Las direcciones IPv4 (las de la versión 4 del protocolo de Internet, *Internet Protocol*) son eso, enteros sin signo de 32 bits, y por eso hay unos 4.300 millones.

¿Qué pasa si una suma no cabe? En 8 bits, 200 + 100 debería dar 300, pero 300 necesita 9 bits (`1 0010 1100`). El sumador calcula los 8 bits de abajo, `0010 1100`, que valen 44, y el noveno bit, el **acarreo** (*carry*), queda afuera. Eso es un **desbordamiento** (*overflow*): el resultado guardado no es el resultado verdadero.

> **Imagínalo así.** El cuentakilómetros de un auto viejo tiene cinco ruedas. Después de 99.999 kilómetros no marca 100.000: vuelve a 00000. No está roto; solo tiene cinco cifras. Un registro de 8 bits es un cuentakilómetros binario de ocho ruedas.

El desbordamiento sin signo no es un error del sumador: es **aritmética modular** (*modular arithmetic*). Un registro de $n$ bits guarda el resultado módulo $2^n$, el resto de dividir por $2^n$: $300 \bmod 256 = 44$. Es la misma aritmética de las congruencias de [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/13-congruencias.html), y muchos programas la usan a propósito: las sumas de verificación, los generadores de números pseudoaleatorios y los relojes que dan la vuelta. El problema es cuando nadie la esperaba. La **ALU** (*Arithmetic Logic Unit*, unidad aritmético-lógica), el circuito del procesador que hace las cuentas, avisa con una **bandera** (*flag*): la de acarreo, **C** (*carry*), se enciende cuando una suma sin signo se desborda. El [capítulo 4](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html) la construye.

## Enteros con signo: magnitud y signo, complemento a uno y complemento a dos

Los bits no tienen un signo menos. Para escribir números negativos hay que acordar una lectura, y en la historia se probaron tres.

**Magnitud y signo** (*sign and magnitude*). La más obvia: el bit de la izquierda es el signo (0 positivo, 1 negativo) y el resto, el valor. En 8 bits, +5 es `0000 0101` y −5 es `1000 0101`. Tiene dos defectos: hay dos ceros, `0000 0000` (+0) y `1000 0000` (−0), y el sumador tiene que mirar los signos, comparar magnitudes y decidir si suma o resta.

**Complemento a uno** (*ones' complement*). Un negativo se escribe invirtiendo todos los bits del positivo: −5 es `1111 1010`. Restar se vuelve casi sumar, pero sigue habiendo dos ceros (`0000 0000` y `1111 1111`) y la suma necesita un arreglo: si sale un acarreo por la izquierda, hay que sumarlo de vuelta por la derecha. Computadoras como la CDC 6600, de 1964, lo usaban. Sobrevive en un lugar: la suma de verificación de los encabezados de IP, TCP y UDP (*Transmission Control Protocol* y *User Datagram Protocol*, los dos protocolos de transporte de Internet) se calcula en complemento a uno, según el [RFC 1071](https://www.rfc-editor.org/rfc/rfc1071) (*Request for Comments*, las normas públicas de Internet).

**Complemento a dos** (*two's complement*). Es la que ganó: la usan todos los procesadores de hoy. La regla es que el bit de la izquierda **pesa negativo**: en 8 bits, en lugar de valer +128, vale −128. Así, `1111 1011` es $-128 + 64 + 32 + 16 + 8 + 2 + 1 = -5$. Para cambiarle el signo a un número se invierten todos los bits y se suma 1: 5 es `0000 0101`; invertido, `1111 1010`; más 1, `1111 1011`, que es −5.

*Diagrama: **Las 16 combinaciones de 4 bits leídas de cuatro maneras.** Cada fila es un patrón de bits, de 0000 a 1111. Las columnas dan su valor sin signo (de 0 a 15), en magnitud y signo, en complemento a uno y en complemento a dos. En naranja, los ceros repetidos: magnitud y signo y complemento a uno tienen dos, +0 y −0. El complemento a dos tiene uno solo y aprovecha la combinación sobrante para un negativo más: va de −8 a 7. Las filas de 0000 a 0111 valen lo mismo en las cuatro lecturas.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-diagrama-3))

El complemento a dos ganó por tres razones. Tiene un solo cero. Su rango, con $n$ bits, va de $-2^{n-1}$ a $2^{n-1} - 1$: de −128 a 127 con 8 bits y de −2.147.483.648 a 2.147.483.647 con 32. Y, sobre todo, **el mismo sumador sirve para números con y sin signo**: sumar `1111 1011` y `0000 0111` da `0000 0010` (con un acarreo que se descarta), que es 251 + 7 = 2 en módulo 256 y también −5 + 7 = 2. El circuito no sabe cuál de las dos lecturas tiene en mente el programa, y no necesita saberlo. La resta tampoco necesita un circuito propio: $a - b$ es $a$ más el complemento a dos de $b$, y el capítulo 4 la arma así.

Los negativos aparecen en el programa de la lista. La instrucción `addi a1, a1, -1` lleva el −1 dentro de sus bits, en un campo de 12: `1111 1111 1111`, la cifra FFF del principio de `FFF58593`. Para sumarlo a un registro de 32 bits, el procesador **extiende el signo** (*sign extension*): copia el bit de la izquierda hacia arriba hasta completar 32 bits, `0xFFFFFFFF`, que sigue siendo −1. El salto `j bucle`, que vuelve 20 bytes atrás, guarda −20 de la misma manera.

> **Laboratorio interactivo: Conversor de bits: prende y apaga los 8 bits de un byte y mira el valor sin signo, con signo, en hexadecimal y como carácter**
>
> Toca los bits para prenderlos y apagarlos, o usa los botones. Arriba de cada bit está su peso: mira cómo cambia el del bit de la izquierda entre la lectura sin signo (+128) y la con signo (−128). Prueba «Negar» varias veces con distintos números: ¿hay algún número que al negarlo quede igual? La última lectura es el carácter ASCII; la sección de texto la explica.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-lab-1

Con signo también hay desbordamiento, pero en otro lugar. En 8 bits, 100 + 100 = 200 no cabe en el rango de −128 a 127: el sumador da `1100 1000`, que en complemento a dos es −56. Dos positivos sumaron un negativo. La regla para detectarlo es justamente esa: si los dos sumandos tienen el mismo signo y el resultado tiene el otro, hubo desbordamiento. La ALU del curso lo avisa con la bandera **V** (*overflow*, desbordamiento), distinta de C. En la suma 251 + 7 de arriba se encendía C y no V: sin signo hubo desbordamiento; con signo, −5 + 7 = 2 es correcto.

> **Laboratorio interactivo: El reloj del complemento a dos: suma hasta desbordar y mira dónde cae el número**
>
> Los números de 4 u 8 bits están dispuestos en una rueda, como las horas de un reloj: afuera, su valor sin signo; adentro, con signo. Elige cuánto sumar y pulsa «Sumar»: la aguja avanza ese número de pasos. Cuando cruza la línea entre el máximo y el 0 se enciende C; cuando cruza la línea entre el mayor positivo y el menor negativo, se enciende V. Busca una suma que encienda las dos a la vez.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-lab-2

Los desbordamientos con signo tienen historia. En diciembre de 2014, el contador de reproducciones de YouTube se quedó corto con el video *Gangnam Style*: había pasado de 2.147.483.647, el máximo de un entero con signo de 32 bits, y la empresa lo cambió a 64 bits. Y muchos sistemas cuentan el tiempo como segundos desde el 1 de enero de 1970 en un entero con signo de 32 bits: ese contador se desborda el 19 de enero de 2038, a las 03:14:07 UTC (*Coordinated Universal Time*, tiempo universal coordinado, la hora de referencia mundial), y salta a 1901. Es el **problema del año 2038**, y por eso los sistemas operativos actuales usan 64 bits para el tiempo. Python, en cambio, no tiene este problema con sus enteros: crecen todo lo que haga falta, a costa de no caber en un registro.

## Punto flotante IEEE 754: signo, exponente y mantisa, y por qué 0,1 + 0,2 no da 0,3

Los enteros no sirven para todo: una temperatura de 21,5 grados, la masa de un electrón o un peso de una red neuronal necesitan decimales y tamaños muy distintos. La solución es la que ya usan las calculadoras científicas: la **notación científica** (*scientific notation*). El número de Avogadro se escribe $6{,}022 \times 10^{23}$: unas pocas cifras significativas y un exponente que dice dónde va la coma. La coma «flota» según el exponente, y de ahí el nombre **punto flotante** (*floating point*).

Hasta los años ochenta, cada fabricante tenía su formato y el mismo programa daba resultados distintos en máquinas distintas. En 1985 se publicó la norma **IEEE 754**, del IEEE (*Institute of Electrical and Electronics Engineers*, Instituto de Ingenieros Eléctricos y Electrónicos), impulsada por William Kahan, de la Universidad de California en Berkeley, que recibió el premio Turing en 1989 por ese trabajo. Hoy la cumplen todos los procesadores y todos los lenguajes; tuvo revisiones en 2008 y 2019.

Un número de **precisión simple** (*single precision*, `float` en C) ocupa 32 bits, en tres campos:

- **Signo** (*sign*), 1 bit: 0 positivo, 1 negativo.
- **Exponente** (*exponent*), 8 bits: un entero sin signo $e$ al que se le resta un **sesgo** (*bias*) de 127, para poder escribir exponentes negativos sin complemento a dos.
- **Mantisa** o fracción (*significand*, *fraction*), 23 bits: las cifras después de la coma. Como en binario la primera cifra significativa siempre es 1, no se guarda: es el **bit implícito** (*hidden bit*), y se ganan 24 bits de precisión con 23.

El valor es $(-1)^{s} \times 1{,}f \times 2^{e - 127}$. El 25 es $1{,}5625 \times 2^4$, así que su exponente guardado es $4 + 127 = 131$ (`1000 0011`) y su mantisa, `1001` seguido de ceros: en hexadecimal, `0x41C80000`. La **precisión doble** (*double precision*, `double` en C, el `float` de Python) usa 64 bits: 1 de signo, 11 de exponente con sesgo 1.023 y 52 de mantisa.

Ahora el problema. En base 10, $1/3$ no tiene una cantidad finita de cifras: 0,3333… En base 2 le pasa lo mismo a 0,1: es $0{,}0001100110011\ldots$, con el `0011` repitiéndose para siempre. Con 23 bits de mantisa hay que cortar y redondear, y lo que queda guardado no es 0,1 sino **0,100000001490116119384765625**. En precisión doble el error es más chico, pero existe: 0,1 se guarda como 0,1000000000000000055511151231257827…

*Diagrama: **El 0,1 en precisión simple.** Arriba, los 32 bits de `0x3DCCCCCD`: el signo (0), el exponente (`0111 1011`, que vale 123) y la mantisa (`100 1100 1100 1100 1100 1101`), cada campo en su color. En el medio, cómo se leen: positivo; $123 - 127 = -4$; $1{,}6000000238\ldots$ con el bit implícito. El valor guardado es $1{,}6000000238 \times 2^{-4} = 0{,}100000001490116\ldots$, un poco más que 0,1, porque el último bit se redondeó hacia arriba. Abajo, lo mismo en precisión doble: 0,1 + 0,2 da 0,30000000000000004, y 0,3 se guarda como 0,29999999999999998890: son dos números distintos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-diagrama-4))

Al sumar 0,1 y 0,2 en precisión doble, los dos errores se suman y el resultado se redondea al número representable más cercano, que no es el mismo al que se redondea 0,3. Por eso Python responde que `0.1 + 0.2 == 0.3` es falso y muestra `0.30000000000000004`. No es un error de Python ni del procesador: es lo que pide la norma, y pasa igual en JavaScript, Java o C. (En precisión simple, por casualidad, los redondeos coinciden y la igualdad da verdadera; el laboratorio lo deja comprobar.)

La consecuencia más importante es el espaciado. Los números de punto flotante no cubren la recta de forma pareja: entre 1 y 2 hay $2^{23}$ números de precisión simple, igual que entre 1.024 y 2.048. Justo después del 1 viene 1,00000011920928955078125; la distancia, $2^{-23} \approx 1{,}19 \times 10^{-7}$, se llama **épsilon de máquina** (*machine epsilon*). Por eso la precisión simple da unas 7 cifras decimales confiables y la doble, unas 16. Y por eso 16.777.217 no existe en precisión simple: a esa altura los números representables van de 2 en 2, y se guarda 16.777.216.

La norma reserva además combinaciones especiales: el exponente lleno de unos codifica el **infinito** (*infinity*), que sale de dividir por cero, y **NaN** (*Not a Number*, «no es un número»), que sale de operaciones como $0/0$. El exponente en cero codifica el cero (que tiene signo: +0 y −0) y los **subnormales** (*subnormal numbers*), números diminutos sin bit implícito.

> **Laboratorio interactivo: Disecciona un flotante: escribe un número y mira sus 32 bits, el error de redondeo y el siguiente número representable**
>
> Escribe un número (con coma o con punto) o elige uno de los botones, y mira sus 32 bits partidos en signo, exponente y mantisa, el valor exacto que se guarda y el error. Toca cualquier bit para cambiarlo y mira qué número resulta. Prueba 16777217, 1e-45 y 1e39: ¿qué pasa en cada caso? Con «0,1 + 0,2» se suman los dos números guardados en precisión simple.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-lab-3

### Práctica (en la terminal): Mira los bits de un flotante con Python

Vas a comprobar en tu equipo que 0,1 no se guarda exacto. Basta con Python 3, sin instalar nada.

```
# Windows (PowerShell)
python -c "print(0.1 + 0.2)"
python -c "print(0.1 + 0.2 == 0.3)"
python -c "print((0.1).hex())"
python -c "import struct; print(struct.pack('>f', 0.1).hex())"
python -c "import math; print(math.nextafter(1.0, 2.0))"

# macOS y Linux
python3 -c "print(0.1 + 0.2)"
python3 -c "print(0.1 + 0.2 == 0.3)"
python3 -c "print((0.1).hex())"
python3 -c "import struct; print(struct.pack('>f', 0.1).hex())"
python3 -c "import math; print(math.nextafter(1.0, 2.0))"
```

1. Compara la salida de las dos primeras líneas con lo que dice la sección.
2. `float.hex` muestra el doble en notación científica hexadecimal: la mantisa después de `0x1.` y el exponente después de `p`.
3. `struct.pack('>f', …)` convierte el número a precisión simple y muestra sus 4 bytes.

**Qué observar:** la suma da `0.30000000000000004` y la comparación, `False`. `(0.1).hex()` da `0x1.999999999999ap-4`: la mantisa es 1,999… en hexadecimal, el patrón `1001` repetido, y la última cifra, `a`, está redondeada hacia arriba; `p-4` es $2^{-4}$, el mismo exponente de la figura. En precisión simple los bytes son `3dcccccd`, los de la figura. La última línea da `1.0000000000000002`: el número que sigue al 1 en precisión doble, a $2^{-52}$ de distancia. (`math.nextafter` necesita Python 3.9 o más reciente.)

En la práctica, dos reglas. Nunca se compara un flotante con `==`: se pregunta si la diferencia es menor que una tolerancia (en Python, `math.isclose`). Y nunca se guarda dinero en punto flotante: se usan enteros de centavos o tipos decimales exactos, como `Decimal` en Python o `DECIMAL` en SQL, el lenguaje de las bases de datos. En el otro extremo, la inteligencia artificial usa formatos **más chicos**: los pesos de una red neuronal toleran el error, y formatos de 16 bits como `float16` y `bfloat16` (el «flotante cerebral» de Google Brain, con el exponente de 8 bits del `float` y menos mantisa), o incluso de 8, duplican o cuadruplican cuántos números caben en la memoria de una **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico).

## Texto: ASCII, Unicode y UTF-8

Para guardar texto se acuerda una tabla: cada carácter, un número. La primera que se volvió universal fue **ASCII** (*American Standard Code for Information Interchange*, código estándar estadounidense para el intercambio de información), de 1963: 7 bits, 128 caracteres. La A mayúscula es el 65 (0x41), la a minúscula el 97 (0x61) y el dígito 0 el 48 (0x30). Las mayúsculas y las minúsculas difieren en un solo bit, el de peso 32. Los primeros 32 códigos son de control: el 10 es el salto de línea y el 9, el tabulador.

ASCII no tiene ñ, ni tildes, ni ninguna letra que no use el inglés. Durante décadas cada región llenó los 128 códigos que sobran en un byte a su manera: ISO 8859-1 (Latin-1) para Europa occidental, Windows-1252, otras para el ruso, el griego o el japonés. Un archivo escrito con una tabla y leído con otra mostraba basura.

La solución fue **Unicode** (1991): una sola tabla para todos los sistemas de escritura del mundo, donde cada carácter tiene un número llamado **punto de código** (*code point*), que se escribe `U+` y el número en hexadecimal. La ñ es U+00F1; el euro, U+20AC; la cara sonriente 😀, U+1F600. Los puntos de código van de U+0000 a U+10FFFF: hay lugar para 1.114.112, y hoy hay asignados más de 150.000.

Unicode dice qué número tiene cada carácter, pero no cómo guardarlo en bytes. Eso lo hace una **codificación** (*encoding*), y la que se impuso es **UTF-8** (*Unicode Transformation Format, 8 bits*, formato de transformación de Unicode de 8 bits), que diseñaron Ken Thompson y Rob Pike en septiembre de 1992. Usa de 1 a 4 bytes por carácter:

- Los puntos de código de 0 a 127 ocupan **1 byte**, igual que en ASCII: todo texto ASCII ya es UTF-8 válido.
- Los demás ocupan 2, 3 o 4 bytes. El primer byte dice cuántos son por sus bits iniciales (`110`, `1110` o `11110`), y los siguientes empiezan siempre con `10`. Así, un programa que cae en medio de un texto sabe dónde empieza el próximo carácter.

*Diagrama: **Cuatro caracteres en UTF-8.** Cada fila es un carácter: A (U+0041), ñ (U+00F1), € (U+20AC) y 😀 (U+1F600). En el medio, los bits del punto de código repartidos en la plantilla de UTF-8: en gris, los bits fijos que dicen cuántos bytes son y cuáles son de continuación; en color, los bits del número. A la derecha, los bytes resultantes: 41; C3 B1; E2 82 AC; F0 9F 98 80. La A ocupa 1 byte, igual que en ASCII; el emoji ocupa 4.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-diagrama-5))

UTF-8 es hoy la codificación de casi toda la web, de Linux, de macOS y de los archivos de código fuente de Python. Tiene una consecuencia práctica: el número de caracteres y el de bytes no coinciden. «año» tiene 3 caracteres y 4 bytes. Y cuando un programa lee UTF-8 creyendo que es Windows-1252, cada ñ, cuyos bytes son C3 B1, aparece como «Ã±»: esa basura tiene nombre, **mojibake** (del japonés, «caracteres transformados»), y casi siempre es un problema de codificación, no de datos.

## Orden de los bytes: *little endian* y *big endian*

Una palabra de 32 bits ocupa 4 bytes, y la memoria se direcciona por bytes: la palabra de la dirección 0x0C ocupa las direcciones 0x0C, 0x0D, 0x0E y 0x0F. ¿En qué orden se ponen sus bytes? Hay dos respuestas, y las dos se usan.

- **Little endian** («el extremo pequeño primero»): el byte menos significativo va en la dirección más baja. La instrucción `00560633` queda en memoria como `33 06 56 00`.
- **Big endian** («el extremo grande primero»): el byte más significativo va primero, en el mismo orden en que se escribe el número: `00 56 06 33`.

*Diagrama: **La palabra 0x00560633 en la dirección 0x0C, de las dos maneras.** Arriba, la palabra con sus cuatro bytes, del más significativo (00) al menos significativo (33). Abajo, dos tiras de memoria con las direcciones 0x0C a 0x0F. En *little endian*, la que usan RISC-V, x86-64 y ARM en la práctica, el 33 queda en 0x0C y el 00 en 0x0F. En *big endian*, la de los protocolos de red, el 00 queda en 0x0C. Leída con el orden equivocado, la misma memoria daría la palabra 0x33065600.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html#02-diagrama-6))

Los nombres vienen de *Los viajes de Gulliver* (1726), donde dos pueblos guerrean por cuál extremo de un huevo duro se rompe primero, y los llevó a la computación Danny Cohen en 1980, en un texto titulado «Sobre las guerras santas y un pedido de paz». La comparación es justa: ninguno de los dos órdenes es mejor. RV32I es *little endian*, como x86-64; ARM puede trabajar de las dos maneras, pero los sistemas operativos actuales lo usan en *little endian*.

El orden importa cuando los bytes salen de la máquina. Los protocolos de Internet mandan los números en *big endian*, el **orden de red** (*network byte order*), así que un equipo *little endian* tiene que dar vuelta los bytes de cada dirección y cada puerto antes de enviarlos. Los formatos de archivo también eligen: PNG, el formato de imágenes sin pérdida de la web, guarda sus números en *big endian*, y BMP, el mapa de bits de Windows, en *little endian*. Un programa que lee un archivo binario sin saberlo entrega números absurdos.

### Práctica (en la terminal): Pregunta el orden de bytes de tu equipo

Vas a pedirle a Python el orden de bytes del procesador y a ver una instrucción del programa de la lista partida en bytes de las dos maneras. Al final, la ñ en UTF-8.

```
# Windows (PowerShell)
python -c "import sys; print(sys.byteorder)"
python -c "print((0x00560633).to_bytes(4, 'little').hex(' '))"
python -c "print((0x00560633).to_bytes(4, 'big').hex(' '))"
python -c "print('año'.encode('utf-8'), len('año'), len('año'.encode('utf-8')))"

# macOS y Linux
python3 -c "import sys; print(sys.byteorder)"
python3 -c "print((0x00560633).to_bytes(4, 'little').hex(' '))"
python3 -c "print((0x00560633).to_bytes(4, 'big').hex(' '))"
python3 -c "print('año'.encode('utf-8'), len('año'), len('año'.encode('utf-8')))"
```

**Qué observar:** que casi todos los equipos actuales responden `little`, sean x86-64 o ARM. La instrucción `add a2, a2, t0` sale como `33 06 56 00` en *little endian* y `00 56 06 33` en *big endian*, como en la figura. La última línea muestra `b'a\xc3\xb1o'`: la ñ son los dos bytes C3 B1, y la palabra tiene 3 caracteres pero 4 bytes.

> **Un caso real.** El 25 de febrero de 1991, en Dhahran, Arabia Saudita, una batería de misiles Patriot no interceptó un misil Scud, que cayó sobre un cuartel y mató a 28 soldados estadounidenses. La Oficina de Contabilidad del Gobierno de Estados Unidos (GAO) investigó y publicó la causa en 1992. El sistema contaba el tiempo en décimas de segundo con un entero y, para pasarlo a segundos, lo multiplicaba por 0,1 guardado en un registro de 24 bits en punto fijo. Como 0,1 no tiene una cantidad finita de cifras en binario, el valor estaba truncado con un error de unas 0,000000095 por décima. La batería llevaba unas 100 horas encendida: el error acumulado era de 0,34 segundos, y en ese tiempo un Scud recorre más de medio kilómetro. El radar buscó el misil en el lugar equivocado. Era el mismo 0,1 de la figura, en otro formato, multiplicado por más de tres millones de décimas.

> **En la práctica.** **Datos que cruzan fronteras.** Las **API** (*Application Programming Interface*, interfaz de programación de aplicaciones, la puerta por la que un programa le pide algo a otro) de pagos más usadas expresan los montos como enteros en la unidad más chica de la moneda (1.099 centavos en lugar de 10,99 dólares) para que nadie sume flotantes. Las bases de datos guardan el dinero en columnas `DECIMAL`, y los formatos de intercambio de datos como JSON (*JavaScript Object Notation*, notación de objetos de JavaScript) transportan texto en UTF-8. Cuando dos sistemas no se entienden, las sospechas son siempre las mismas: una codificación de texto distinta (el «Ã±»), un orden de bytes distinto en un archivo binario o un entero que pasó por una columna demasiado chica. En los centros de datos de IA, la elección del formato numérico de los pesos, de 32, 16 u 8 bits, decide cuántas GPU hacen falta para un modelo.

## La idea clave

Un computador guarda todo con dos estados, porque dos estados resisten el ruido. Con $n$ bits hay $2^n$ combinaciones, que se escriben en binario o, abreviadas de a 4 bits, en hexadecimal. Como **entero sin signo**, $n$ bits van de 0 a $2^n - 1$ y las sumas que no caben se desbordan en aritmética módulo $2^n$ (bandera C). En **complemento a dos**, el bit de la izquierda pesa negativo, hay un solo cero, el rango va de $-2^{n-1}$ a $2^{n-1} - 1$ y el mismo sumador sirve para las dos lecturas (bandera V para el desbordamiento con signo). En **IEEE 754**, signo, exponente y mantisa dan números enormes y diminutos con unas 7 o 16 cifras exactas, y 0,1 no se guarda exacto. El texto es una tabla de números (Unicode) guardada en 1 a 4 bytes (UTF-8), y el orden de los bytes de una palabra es un acuerdo más. Los bits no significan nada por sí solos: el significado lo pone la interpretación que acordamos.

## Pruébate

### Pruébate

- **¿Por qué los computadores usan dos estados y no diez?**
  Respuesta: Porque dos niveles de voltaje dejan un margen enorme contra el ruido: cualquier valor por debajo de un umbral es 0 y cualquiera por encima de otro es 1. Con diez niveles, un temblor pequeño cambiaría un dígito por otro.
- **¿Cuánto es 0xFF en decimal, y cuánto es 1010 1100 en hexadecimal?**
  Respuesta: 0xFF es 15 × 16 + 15 = 255. 1010 1100 se parte en 1010 = A y 1100 = C: 0xAC.
- **En 8 bits sin signo, ¿cuánto da 250 + 10, y qué bandera se enciende?**
  Respuesta: 260 módulo 256 = 4. Se enciende la de acarreo, C.
- **¿Cuánto vale 1111 0110 en complemento a dos de 8 bits?**
  Respuesta: −128 + 64 + 32 + 16 + 4 + 2 = −10. También se puede negar: invertido es 0000 1001, más 1 da 0000 1010 = 10, así que el número es −10.
- **¿Por qué el complemento a dos tiene un negativo más que positivos?**
  Respuesta: Porque tiene un solo cero: de las $2^n$ combinaciones, una es el cero, $2^{n-1}$ empiezan con 1 y son negativas, y quedan $2^{n-1} - 1$ positivas. En 8 bits, −128 no tiene un +128 que le corresponda.
- **¿Cuántos bytes ocupa «€» en UTF-8, y cómo se reconoce un byte de continuación?**
  Respuesta: Tres: E2 82 AC. Los bytes de continuación empiezan siempre con los bits 10.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre un kilobyte (KB) y un kibibyte (KiB), y por qué un disco de 1 TB aparece con menos espacio en el sistema operativo?
   Pista: busca «prefijos binarios IEC 1998».
2. ¿Qué es la codificación BCD (decimal codificado en binario) y por qué la usaban las calculadoras y los sistemas bancarios?
3. ¿Qué es la normalización Unicode (NFC y NFD) y por qué la «ñ» se puede guardar de dos maneras distintas?
   Pista: busca «Unicode normalization combining tilde».
4. ¿Qué es la marca de orden de bytes (BOM, *byte order mark*) y por qué algunos archivos UTF-8 empiezan con los bytes EF BB BF?
5. ¿Qué formatos de 8 bits (FP8, como E4M3 y E5M2) se usan para entrenar modelos de IA, y qué sacrifican?
   Pista: busca «FP8 formats for deep learning».

## Para saber más

### Para saber más

- [Aritmética de punto flotante: problemas y limitaciones](https://docs.python.org/es/3/tutorial/floatingpoint.html) · el capítulo del tutorial oficial de Python, en español
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo clásico de David Goldberg (1991), en inglés
- [Float Exposed](https://float.exposed/) · un explorador interactivo de los bits de los flotantes de 16, 32 y 64 bits, en inglés
- [La historia de UTF-8, contada por Rob Pike](https://www.cl.cam.ac.uk/~mgk25/ucs/utf-8-history.txt) · el correo de 2003 sobre la noche en que se diseñó UTF-8, en inglés

---

# Compuertas lógicas y álgebra de Boole

*Debajo de cada programa hay miles de millones de interruptores que se abren y se cierran. Este capítulo baja hasta ese interruptor, el transistor, arma con él las compuertas lógicas, les pone el álgebra que inventó George Boole en el siglo XIX y llega a una idea sorprendente: con una sola compuerta, la NAND, se construye cualquier circuito. Esa NAND es la primera pieza del computador del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html.

El material de Computación está en proceso de curado: puede tener errores.

## El transistor como interruptor que se controla con electricidad

El capítulo 2 mostró que todo lo que guarda un computador, números, texto, fotos, son bits: ceros y unos. Falta la otra mitad de la historia: cómo una máquina **calcula** con esos bits. La respuesta empieza con un objeto que tienes en la pared de tu casa.

> **Imagínalo así.** Un interruptor de luz tiene dos posiciones: abierto, y la lámpara se apaga; cerrado, y la corriente pasa y la lámpara se enciende. Ahora imagina un interruptor que no mueves con el dedo sino con otra corriente eléctrica: cuando llega electricidad a su «palanca», se cierra solo. Con ese truco, la salida de un interruptor puede mover a otro, y ese a otro más. Una cadena de interruptores que se mueven entre sí ya puede tomar decisiones: «enciende la lámpara solo si este y aquel están cerrados».

El primer interruptor de ese tipo fue el **relé** (*relay*): un electroimán que, cuando circula corriente por su bobina, atrae un contacto metálico y cierra otro circuito. Con relés se construyeron las centrales telefónicas automáticas y las primeras calculadoras programables. La Z3 de Konrad Zuse, terminada en Berlín en 1941, tenía unos 2.600 relés. Pero un relé tiene una pieza que se mueve: cambia en milisegundos, hace ruido y se gasta.

El **transistor** (*transistor*) hace lo mismo sin piezas móviles. Como contó el capítulo 1, nació en los Laboratorios Bell en 1947. Lo nuevo aquí es el tipo que domina hoy los chips, el **MOSFET** (*metal–oxide–semiconductor field-effect transistor*, transistor de efecto de campo de metal, óxido y semiconductor), demostrado en Bell Labs entre 1959 y 1960 por Mohamed Atalla y Dawon Kahng.

Un MOSFET tiene tres terminales. Dos son los extremos del camino por donde puede pasar la corriente: la **fuente** (*source*) y el **drenador** (*drain*). El tercero es la **compuerta** (*gate*), que hace de palanca: un voltaje en la compuerta crea, bajo una capa finísima de óxido aislante, un **canal** (*channel*) por donde la corriente fluye entre fuente y drenador. Sin voltaje, el canal desaparece y el camino se corta. Lo notable es que la compuerta está aislada: no consume corriente para mantener el interruptor cerrado, solo un poco para cambiarlo.

Hay dos variantes, y las dos hacen falta:

- El **nMOS** (*n-channel MOS*, MOS de canal n) conduce cuando su compuerta tiene un voltaje **alto**, que es el 1 lógico.
- El **pMOS** (*p-channel MOS*, MOS de canal p) conduce cuando su compuerta tiene un voltaje **bajo**, el 0 lógico. Es el espejo del anterior.

*Diagrama: **Tres interruptores que hacen lo mismo.** A la izquierda, el interruptor de pared, que mueve una mano. En el medio, el relé: la corriente de control pasa por la bobina, el electroimán atrae el contacto y cierra el circuito de la derecha. A la derecha, el transistor nMOS: un voltaje alto en la compuerta crea el canal entre el drenador y la fuente. Abajo, quién controla cada uno, cuánto tarda en cambiar y cuántos caben en un equipo: unos pocos, 2.600 relés en la Z3 de 1941, 16.000 millones de transistores en el chip M1 que Apple presentó en 2020.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-diagrama-1))

En un circuito digital el voltaje no se lee como una cantidad sino como una de dos categorías: cerca de 0 voltios es un **0**; cerca del voltaje de alimentación, un **1**. Ese margen es lo que hace robusta a la electrónica digital: un poco de ruido no convierte un 1 en un 0. En un procesador actual la alimentación está alrededor de un voltio.

El salto de las ideas a los circuitos lo dio Claude Shannon en 1937, en su tesis de maestría del MIT, *A Symbolic Analysis of Relay and Switching Circuits*: mostró que los circuitos de interruptores se pueden describir y simplificar con el álgebra que George Boole había publicado casi un siglo antes. Desde entonces, diseñar un circuito digital es, en buena parte, hacer álgebra.

## CMOS: dos transistores que se complementan y por qué casi no consumen en reposo

Con un nMOS y un pMOS se arma la compuerta más simple: el **inversor** (*inverter*), que convierte un 1 en 0 y un 0 en 1. El pMOS va arriba, entre la salida y la alimentación; el nMOS va abajo, entre la salida y tierra. Las dos compuertas de los transistores reciben la misma entrada A.

- Si A = 0, el pMOS conduce y el nMOS está abierto: la salida queda unida a la alimentación y vale 1.
- Si A = 1, el nMOS conduce y el pMOS está abierto: la salida queda unida a tierra y vale 0.

Esta manera de combinar los dos tipos se llama **CMOS** (*complementary metal–oxide–semiconductor*, MOS complementario). La propuso Frank Wanlass en Fairchild Semiconductor en 1963 y hoy la usan casi todos los chips digitales del mundo, del procesador de tu teléfono al de un servidor.

*Diagrama: **El inversor CMOS y la NAND CMOS.** Los dos primeros paneles son el mismo inversor con la entrada en 0 y en 1. El transistor que conduce va en verde y el camino que forma, en azul: con A = 0 la salida se une a la alimentación (Y = 1); con A = 1, a tierra (Y = 0). El tercer panel es la NAND: dos pMOS en paralelo arriba, de modo que basta que una entrada sea 0 para que la salida suba, y dos nMOS en serie abajo, de modo que la salida baja solo si A y B son 1. Cuatro transistores en total.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-diagrama-2))

Fíjate en lo que **no** pasa en ninguno de los dos estados: nunca conducen los dos transistores a la vez, así que nunca hay un camino directo de la alimentación a tierra. En reposo, una compuerta CMOS casi no consume corriente, solo una pequeña **corriente de fuga** (*leakage current*). La energía se gasta cuando la salida **cambia**: hay que cargar o descargar la pequeña capacidad eléctrica de los cables y de las compuertas que vienen después. Por eso un procesador consume más cuanto más rápido conmuta y más alto es el voltaje; esa cuenta, y el calor que produce, son tema del capítulo 14.

La NAND del tercer panel tiene otra lección: en CMOS, las compuertas que salen naturalmente son las que **niegan**. Una NAND necesita cuatro transistores; una AND, que es una NAND seguida de un inversor, necesita seis. Negar sale gratis; no negar cuesta dos transistores más.

### Práctica (en el navegador): Mira un inversor y una NAND CMOS funcionando

El simulador de circuitos de Paul Falstad corre en el navegador, es gratuito y no pide registro. Abre el [inversor CMOS](https://www.falstad.com/circuit/e-cmosinverter.html) y la [NAND CMOS](https://www.falstad.com/circuit/e-cmosnand.html).

1. En el inversor, haz clic en la entrada de la izquierda para cambiarla entre alto y bajo.
2. Mira los puntos amarillos que se mueven por los cables: representan la corriente.
3. En la NAND, prueba las cuatro combinaciones de A y B.

**Qué observar:** en el inversor, la corriente circula solo durante el instante del cambio y después se detiene: en reposo no hay camino de la alimentación a tierra. En la NAND, la salida baja únicamente cuando las dos entradas están en alto, porque los dos nMOS de abajo están en serie.

## Las compuertas NOT, AND, OR, XOR, NAND y NOR y sus tablas de verdad

Con transistores se arman las **compuertas lógicas** (*logic gates*): circuitos pequeños que reciben uno o más bits y entregan un bit según una regla fija. Cada regla se escribe en una **tabla de verdad** (*truth table*), que lista todas las combinaciones de entradas y la salida de cada una. Con dos entradas hay cuatro combinaciones; con tres, ocho; con $n$, $2^n$.

Las seis compuertas básicas:

- **NOT** (*inversor*): invierte su única entrada. Se escribe $A'$ o $\overline{A}$.
- **AND** (*y*): da 1 solo si las dos entradas son 1. Se escribe $A \cdot B$ o simplemente $AB$.
- **OR** (*o*): da 1 si al menos una entrada es 1. Se escribe $A + B$.
- **XOR** (*exclusive OR*, o exclusivo): da 1 si las entradas son **distintas**. Se escribe $A \oplus B$.
- **NAND** (*not AND*, «y negado»): es una AND negada; da 0 solo si las dos son 1.
- **NOR** (*not OR*, «o negado»): es una OR negada; da 1 solo si las dos son 0.

*Diagrama: **Las seis compuertas básicas.** Cada recuadro trae el símbolo que se usa en los diagramas de circuitos, la expresión algebraica y la tabla de verdad, con los unos de la salida en azul. La burbuja a la salida de NOT, NAND y NOR significa «negado». Debajo, cuántos transistores usa cada una en CMOS: 2 el inversor, 4 la NAND y la NOR, 6 la AND y la OR, y la XOR entre 8 y 12 según el diseño.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-diagrama-3))

Las compuertas se leen como frases. Una alarma de auto que suena «si la puerta está abierta Y la alarma está activada» es una AND. La luz del pasillo que se enciende desde cualquiera de dos interruptores de escalera, y que cambia cada vez que mueves uno, es una XOR. Un detector que avisa «si alguna ventana está abierta» es una OR.

Las compuertas se conectan: la salida de una es la entrada de otra, y así se arman funciones más complejas. El circuito resultante, mientras no tenga lazos que devuelvan una salida hacia atrás, se llama **combinacional** (*combinational*) y su salida depende solo de las entradas de ese momento. Es el tema del capítulo 4; los lazos, que dan memoria, son el del capítulo 5.

> **Laboratorio interactivo: Simulador de compuertas: conecta interruptores, compuertas y luces, y mira la tabla de verdad que se arma sola**
>
> Tienes tres interruptores (A, B y C), cuatro compuertas y una luz. Elige el tipo de cada compuerta y de dónde toma sus entradas; elige también qué compuerta enciende la luz. Haz clic en los interruptores para cambiarlos: los cables que llevan un 1 se pintan de azul. La tabla de verdad se calcula sola con las ocho combinaciones y marca la fila actual. Prueba los ejemplos y después arma la función mayoría, que da 1 cuando al menos dos de las tres entradas valen 1.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-lab-1

## Álgebra de Boole: leyes, De Morgan y formas canónicas (el álgebra como retículo está en Matemáticas discretas)

George Boole, un matemático inglés que llegó a ser profesor en Cork, Irlanda, publicó en 1847 *The Mathematical Analysis of Logic* y en 1854 *An Investigation of the Laws of Thought*. Quería escribir el razonamiento como ecuaciones. Su **álgebra de Boole** (*Boolean algebra*) trabaja con variables que solo valen 0 o 1 y tres operaciones: el producto (AND), la suma (OR) y el complemento (NOT). Ochenta años después, Shannon vio que esas ecuaciones describían exactamente los circuitos de interruptores.

Las leyes que más se usan para transformar un circuito en otro equivalente son estas:

| Ley | Con AND | Con OR |
|---|---|---|
| Identidad | $A \cdot 1 = A$ | $A + 0 = A$ |
| Anulación | $A \cdot 0 = 0$ | $A + 1 = 1$ |
| Idempotencia | $A \cdot A = A$ | $A + A = A$ |
| Complemento | $A \cdot A' = 0$ | $A + A' = 1$ |
| Conmutativa | $A B = B A$ | $A + B = B + A$ |
| Asociativa | $(AB)C = A(BC)$ | $(A+B)+C = A+(B+C)$ |
| Distributiva | $A(B + C) = AB + AC$ | $A + BC = (A+B)(A+C)$ |
| Absorción | $A(A + B) = A$ | $A + AB = A$ |
| De Morgan | $(AB)' = A' + B'$ | $(A + B)' = A' B'$ |

Algunas sorprenden si se piensa en números comunes: $A + A = A$ y $A + BC = (A+B)(A+C)$ no valen para la aritmética de la escuela, pero sí aquí, porque $1 + 1$ es 1 («verdadero o verdadero» es verdadero). Cada ley se comprueba con una tabla de verdad: si las dos columnas coinciden en todas las filas, las expresiones son iguales.

Las **leyes de De Morgan** (*De Morgan's laws*), que llevan el nombre del matemático Augustus De Morgan, contemporáneo de Boole, son las más útiles en hardware. Dicen que negar un producto es sumar las negaciones, y al revés. Leídas como circuitos: una NAND es lo mismo que una OR con las dos entradas negadas, y una NOR es una AND con las entradas negadas. Los diseñadores las usan todo el tiempo para «empujar burbujas» por un circuito hasta que quede hecho de las compuertas más baratas.

Para pasar de una tabla de verdad a un circuito hay un método que siempre funciona. Cada fila donde la salida vale 1 se describe con un **mintérmino** (*minterm*): un producto con todas las variables, negadas o no, que vale 1 solo en esa fila. La fila $a = 0, b = 1, c = 1$ es el mintérmino $a'bc$. La función completa es la suma de sus mintérminos: es la **forma canónica de suma de productos** (*sum of products*, SOP), también llamada forma normal disyuntiva. La forma dual, un producto de sumas, sale de las filas con 0. Las dos son únicas para cada función, salvo el orden.

El ejemplo del capítulo es la **función mayoría** (*majority function*) de tres entradas, que vale 1 cuando al menos dos de las tres valen 1. Tiene unos en las filas 011, 101, 110 y 111, así que su forma canónica es

$$
M = a'bc + ab'c + abc' + abc.
$$

No es un ejemplo de pizarrón. La mayoría es el **votador** (*voter*) de la redundancia modular triple, que repite un cálculo en tres circuitos y se queda con el resultado que dan al menos dos, una técnica de los equipos que no pueden fallar, como los de aviones y naves espaciales. Y en el capítulo 4 va a reaparecer como el acarreo de la suma.

### Práctica (en la terminal): Arma las compuertas en Python a partir de una NAND y comprueba De Morgan

Vas a escribir las compuertas como funciones de Python que solo usan `nand`, y a comprobar en todas las filas que las leyes de De Morgan se cumplen y que la forma canónica de la mayoría da lo mismo que la simplificada. Solo necesitas Python 3; no instala nada.

1. Guarda este programa como `compuertas.py` en cualquier carpeta:

```
"""Compuertas lógicas en Python: todo sale de una sola función, nand.

Comprueba De Morgan y la función mayoría en todas las combinaciones de entradas.
Uso: python compuertas.py
"""
from itertools import product

def nand(a, b):
    return 1 - (a & b)

def no(a):              # NOT: una NAND con las entradas unidas
    return nand(a, a)

def y(a, b):            # AND: NAND y después NOT
    return no(nand(a, b))

def o(a, b):            # OR: De Morgan, NAND de las entradas negadas
    return nand(no(a), no(b))

def xor(a, b):          # XOR con 4 NAND
    n = nand(a, b)
    return nand(nand(a, n), nand(b, n))

print("A B | NAND AND OR XOR")
for a, b in product([0, 1], repeat=2):
    print(f"{a} {b} |   {nand(a, b)}   {y(a, b)}   {o(a, b)}   {xor(a, b)}")

# De Morgan: (a·b)' = a' + b'   y   (a + b)' = a'·b'
dm1 = all(no(y(a, b)) == o(no(a), no(b)) for a, b in product([0, 1], repeat=2))
dm2 = all(no(o(a, b)) == y(no(a), no(b)) for a, b in product([0, 1], repeat=2))
print("De Morgan se cumple en las 4 filas:", dm1 and dm2)

# Mayoría: forma canónica (4 mintérminos) contra la simplificada ab + ac + bc
canonica = lambda a, b, c: o(o(y(y(no(a), b), c), y(y(a, no(b)), c)), o(y(y(a, b), no(c)), y(y(a, b), c)))
simple = lambda a, b, c: o(o(y(a, b), y(a, c)), y(b, c))
iguales = all(canonica(*t) == simple(*t) for t in product([0, 1], repeat=3))
print("Mayoría: canónica y simplificada coinciden en las 8 filas:", iguales)

# Los mismos operadores, bit a bit, sobre un byte entero
a, b = 0b11001010, 0b10100110
print(f"a     = {a:08b}\nb     = {b:08b}")
print(f"a & b = {a & b:08b}   (AND)\na | b = {a | b:08b}   (OR)\na ^ b = {a ^ b:08b}   (XOR)")
print(f"~a    = {~a & 0xFF:08b}   (NOT, recortado a 8 bits)")
```

2. Córrelo:

```
# Windows (PowerShell)
python compuertas.py

# macOS y Linux
python3 compuertas.py
```

**Qué observar:** la tabla repite la de la figura de las seis compuertas aunque el programa solo conoce `nand`. Las dos comprobaciones dicen `True`: De Morgan vale en las 4 filas y la mayoría canónica, con 4 mintérminos, coincide con `ab + ac + bc` en las 8. Al final, los operadores `&`, `|`, `^` y `~` de Python aplican las mismas compuertas a los 8 bits de un byte a la vez: `a & b` da `10000010`. Es lo que hace la ALU (*Arithmetic Logic Unit*, unidad aritmético-lógica, el circuito de las cuentas) del capítulo 4 con un registro entero.

El álgebra de Boole también es una estructura matemática por derecho propio, un **retículo** (*lattice*) distributivo y complementado, y tiene su lugar en [Matemáticas discretas, capítulo 7](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html). Las formas normales y la completitud funcional vistas desde la lógica, con la transformación de Tseitin que usan los resolvedores SAT (*satisfiability*, satisfacibilidad: los programas que buscan valores que hagan verdadera una fórmula), están en [Lógica simbólica, capítulo 2](https://aaramirez.github.io/logica-simbolica/02-tablas-y-formas-normales.html). Aquí interesa otra cosa: cuántas compuertas cuesta cada expresión.

## La NAND es universal: todo circuito se arma con una sola compuerta

La forma canónica prueba algo importante: **cualquier** tabla de verdad se puede construir con NOT, AND y OR, porque basta escribir sus mintérminos y sumarlos. Se dice que el conjunto {NOT, AND, OR} es **funcionalmente completo** (*functionally complete*).

Ahora viene la sorpresa: la NAND sola también lo es. Si con NAND se puede armar NOT, AND y OR, entonces se puede armar todo:

- **NOT**: una NAND con sus dos entradas unidas. $(A \cdot A)' = A'$. Una compuerta.
- **AND**: una NAND seguida de una NAND usada como NOT. $((AB)')' = AB$. Dos compuertas.
- **OR**: niega cada entrada con una NAND y combina las dos negaciones con una tercera. Por De Morgan, $(A' B')' = A + B$. Tres compuertas.

Con la misma idea salen la NOR (una OR más un NOT: cuatro NAND) y la XOR, con un arreglo clásico de cuatro NAND. La NOR también es universal, con el mismo argumento dado vuelta. Henry Sheffer publicó la prueba para la NAND en 1913, y por eso a la NAND también se le dice «barra de Sheffer» (*Sheffer stroke*); Charles Sanders Peirce lo había notado hacia 1880 para la NOR, en notas que no publicó.

*Diagrama: **La NAND es universal.** Cuatro funciones armadas solo con NAND. NOT: una NAND con las entradas unidas. AND: una NAND y otra que la invierte, 2 compuertas. OR: dos NAND que niegan A y B y una tercera que las combina, que por De Morgan da A + B, 3 compuertas. XOR: la primera NAND calcula N = NAND(A, B); las dos siguientes combinan N con cada entrada, y la cuarta une los resultados, 4 compuertas.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-diagrama-4))

¿Por qué importa en la práctica? Porque fabricar un solo tipo de pieza es más simple. Una NAND en CMOS usa 4 transistores y es rápida; en muchas bibliotecas de celdas con que se diseñan los chips, la NAND y la NOR son las compuertas de referencia. Y hay un ejemplo histórico célebre: la computadora de guía del Apolo, la que llevó a los astronautas a la Luna, se construyó con un único tipo de circuito integrado, una compuerta NOR de tres entradas (lo cuenta el caso real del final).

> **Laboratorio interactivo: Solo con NAND: construye NOT, AND y OR y cuenta cuántas compuertas usó cada una**
>
> Elige la función que quieres construir. Tienes hasta cuatro compuertas NAND; para cada una, elige de dónde toma sus dos entradas (A, B o la salida de una NAND anterior) y elige cuál es la salida del circuito. La tabla compara tu circuito con la función buscada fila por fila, y el contador dice cuántas NAND usaste de verdad. Intenta igualar el mínimo de cada función: 1 para NOT, 2 para AND, 3 para OR y 4 para NOR y XOR.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-lab-2

## Simplificar: mapas de Karnaugh y el retardo de propagación

La forma canónica siempre funciona, pero rara vez es la más barata. La mayoría canónica necesita 3 inversores, 4 AND de tres entradas y una OR de cuatro: 8 compuertas. Aplicando el álgebra se llega a

$$
M = ab + ac + bc,
$$

con 3 AND de dos entradas y una OR: 4 compuertas. La pregunta es cómo encontrar esa versión sin adivinar qué leyes aplicar.

Una forma visual es el **mapa de Karnaugh** (*Karnaugh map*), que publicó Maurice Karnaugh, de Bell Labs, en 1953, mejorando un diagrama de Edward Veitch de 1952. Es la tabla de verdad dibujada como una cuadrícula, con un truco: las filas y las columnas se ordenan en **código Gray** (*Gray code*), 00, 01, 11, 10, para que dos casillas vecinas difieran en una sola variable. Así, dos unos vecinos son dos mintérminos que solo difieren en una variable, y por la ley del complemento esa variable desaparece: $abc + abc' = ab(c + c') = ab$.

El método es encerrar los unos en **grupos** rectangulares de 1, 2, 4 u 8 casillas (potencias de dos), lo más grandes posible y los menos posibles, hasta cubrir todos los unos. Los bordes se tocan: la columna de la derecha es vecina de la de la izquierda, como si el mapa fuera un cilindro. Cada grupo se convierte en un producto con las variables que no cambian dentro de él, y la función simplificada es la suma de esos productos. Si algunas combinaciones de entrada nunca ocurren, se marcan como **indiferentes** (*don't care*) y se pueden usar o no para agrandar grupos.

*Diagrama: **La función mayoría, de la tabla al circuito simplificado.** ① La tabla de verdad, con los cuatro unos resaltados. ② La forma canónica: cuatro mintérminos, 8 compuertas en 3 niveles. ③ El mapa de Karnaugh, con las columnas en código Gray (00, 01, 11, 10) y tres grupos de dos: bc en verde, ab en rosa y ac en morado. Cada grupo pierde la variable que cambia dentro de él. ④ El circuito simplificado, $ab + ac + bc$: 4 compuertas en 2 niveles.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-diagrama-5))

El mapa es práctico hasta cuatro variables, y con cinco o seis se vuelve difícil de leer. Para funciones más grandes, los programas de **síntesis lógica** (*logic synthesis*), que traducen la descripción de un circuito a compuertas, usan algoritmos como el de Quine y McCluskey o heurísticas como Espresso, desarrollada en la Universidad de California en Berkeley en los años ochenta. Ningún diseñador de procesadores minimiza a mano millones de compuertas: escribe el comportamiento en un **lenguaje de descripción de hardware** (*hardware description language*, HDL), como Verilog o VHDL (*VHSIC Hardware Description Language*, el lenguaje de descripción de hardware del programa estadounidense de circuitos integrados de muy alta velocidad, VHSIC), y la herramienta hace este trabajo.

Simplificar no solo ahorra compuertas: también ahorra **tiempo**. Una compuerta no cambia su salida al instante; desde que cambia una entrada hasta que la salida se asienta pasa un **retardo de propagación** (*propagation delay*). En un chip de compuertas sueltas de los que se usan en los cursos de electrónica es del orden de nanosegundos (milmillonésimas de segundo); dentro de un procesador moderno, de unos pocos picosegundos (ps, billonésimas de segundo) a unas decenas. Las señales de un circuito atraviesan varias compuertas en fila, y lo que tarda el circuito entero lo decide su **camino crítico** (*critical path*): la cadena más larga de compuertas entre una entrada y una salida.

La mayoría canónica tiene tres niveles (NOT, AND y OR); la simplificada, dos. Si cada compuerta tarda lo mismo, la simplificada responde un tercio antes. En el capítulo 4 esta cuenta decide la velocidad de un sumador, y en el 5, la velocidad máxima del reloj de todo el procesador.

> **Laboratorio interactivo: Mapa de Karnaugh: marca los unos de una función y mira el circuito simplificado**
>
> Haz clic en las casillas del mapa para cambiarlas entre 0, 1 e indiferente (X). El laboratorio busca la suma de productos más corta, dibuja sus grupos sobre el mapa y compara el costo con la forma canónica: compuertas, entradas y niveles de retardo. Empieza por la mayoría; después carga el segmento «a» de un visor de siete segmentos, una función de 4 variables con seis combinaciones indiferentes, y mira cuánto ayudan las X.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-lab-3

## El computador del curso arranca: una compuerta NAND y nada más

Este curso arma un computador de juguete desde cero, y lo llama siempre **el computador del curso**. Su primera pieza es la de este capítulo: una compuerta NAND, cuatro transistores CMOS. Todo lo que viene después se construye con ella, sin agregar otro ingrediente.

*Diagrama: **La hoja de ruta del computador del curso.** Seis pasos, de izquierda a derecha. Capítulo 3: la compuerta NAND. Capítulo 4: un sumador de 8 bits y una ALU que suma, resta, compara y hace AND y OR. Capítulo 5: registros, memoria y reloj. Capítulo 8: un procesador RISC-V (RV32I) de un ciclo, con registros de 32 bits. Capítulo 9: el mismo procesador segmentado en cinco etapas, IF, ID, EX, MEM y WB (buscar, decodificar, ejecutar, acceder a memoria y escribir el resultado). Capítulo 12: con una caché. Cada paso usa solo piezas del anterior.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html#03-diagrama-6))

En los capítulos 3 a 5 el computador trabaja con datos de 8 bits, para que los circuitos quepan en la pantalla. Desde el capítulo 8 se vuelve un procesador real de 32 bits que ejecuta un programa pequeño que recorre todo el curso: sumar la lista de números 3, 7, 1, 9 y 5, que da 25. Cuando ese programa corra, cada suma pasará por el sumador del capítulo 4, cada número se guardará en los registros del capítulo 5, y debajo de todo habrá compuertas NAND como las de hoy, conmutando miles de millones de veces por segundo.

La idea de armar un computador entero desde la NAND tiene un antecedente que vale la pena conocer: el curso y libro *The Elements of Computing Systems* de Noam Nisan y Shimon Schocken, conocido como *Nand2Tetris*, que sube desde esa compuerta hasta un sistema que corre un juego de Tetris. Este curso toma el mismo camino, pero llega a un procesador RISC-V real, con *pipeline* y caché.

> **Un caso real.** **La Luna, con una sola compuerta.** La computadora de guía del Apolo (*Apollo Guidance Computer*), diseñada en el Laboratorio de Instrumentación del MIT en los años sesenta, fue una de las primeras computadoras construidas con circuitos integrados. Su versión Block II, la que voló a la Luna, usaba unos 2.800 chips idénticos, cada uno con dos compuertas NOR de tres entradas: unas 5.600 compuertas iguales. Los diseñadores eligieron un solo tipo de chip porque así podían comprar en volumen, probar a fondo una sola pieza y confiar en su fiabilidad. Todo lo demás, sumadores, registros, contadores, se armó combinando esa NOR, la misma idea de universalidad de este capítulo. El código y la documentación de esa computadora se conservan y se pueden explorar en el proyecto Virtual AGC.

> **En la práctica.** **Dónde viven hoy las compuertas.** Nadie dibuja a mano los miles de millones de compuertas de un procesador. Los equipos de diseño describen el comportamiento en Verilog, SystemVerilog o VHDL, y las herramientas de síntesis lógica lo convierten en compuertas tomadas de una **biblioteca de celdas** (*standard cell library*) que da el fabricante: NAND, NOR, inversores y unas cuantas compuertas compuestas, cada una con su área, su consumo y su retardo medidos. Las mismas descripciones se pueden cargar en un **FPGA** (*field-programmable gate array*, matriz de compuertas programable en campo), un chip reconfigurable que se usa para probar diseños y en equipos de red y de telecomunicaciones. Para aprender, los simuladores Logisim Evolution y CircuitVerse permiten armar circuitos con compuertas en la pantalla.

## La idea clave

Un transistor MOS es un interruptor que se controla con un voltaje, y dos transistores complementarios, un pMOS y un nMOS, forman un inversor CMOS que casi no consume en reposo. Con cuatro transistores se arma una NAND, y con NAND se arma todo: NOT con una, AND con dos, OR con tres. El álgebra de Boole permite escribir cualquier tabla de verdad como suma de mintérminos y transformarla con leyes como las de De Morgan; el mapa de Karnaugh encuentra una versión más corta, que usa menos compuertas y atraviesa menos niveles, y por eso responde antes. Una sola compuerta, repetida y conectada, basta para construir cualquier función lógica.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un transistor nMOS y uno pMOS?**
  Respuesta: El nMOS conduce cuando su compuerta tiene un voltaje alto (1); el pMOS, cuando tiene un voltaje bajo (0). En CMOS se usan en pareja: el pMOS une la salida a la alimentación y el nMOS a tierra.
- **¿Por qué una compuerta CMOS casi no consume energía cuando no cambia?**
  Respuesta: Porque en reposo nunca conducen a la vez los transistores de arriba y los de abajo, así que no hay camino de la alimentación a tierra; solo queda una pequeña corriente de fuga. La energía se gasta al conmutar.
- **Escribe la forma canónica de suma de productos de la XOR de dos entradas.**
  Respuesta: $A'B + AB'$: los unos están en las filas 01 y 10.
- **¿Cómo se arma una OR solo con NAND y cuántas compuertas hacen falta?**
  Respuesta: Se niega cada entrada con una NAND de entradas unidas y se combinan las dos negaciones con una tercera NAND: $(A'B')' = A + B$ por De Morgan. Tres compuertas.
- **En un mapa de Karnaugh, ¿por qué las columnas van en el orden 00, 01, 11, 10 y no 00, 01, 10, 11?**
  Respuesta: Para que dos casillas vecinas difieran en una sola variable (código Gray). Así cada grupo de unos vecinos elimina la variable que cambia.
- **Un circuito tiene un camino de 5 compuertas y otro de 3 entre sus entradas y su salida. ¿Cuál decide cuánto tarda?**
  Respuesta: El de 5, el camino crítico: la salida no está lista hasta que se asienta la señal que atraviesa más compuertas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un transistor FinFET y por qué los fabricantes dejaron de usar transistores planos alrededor de 2011?
   Pista: busca «FinFET 22 nm Intel 2011 planar transistor leakage».
2. ¿Qué es un transistor GAAFET (*gate-all-around*, de compuerta envolvente) y por qué los fabricantes lo adoptan en lugar del FinFET en sus procesos más nuevos?
   Pista: busca «gate-all-around nanosheet transistor FinFET successor».
3. ¿Qué es un riesgo o *glitch* en un circuito combinacional y cómo se evita con un mapa de Karnaugh?
   Pista: busca «static hazard Karnaugh map redundant term».
4. ¿Cómo funciona el método de Quine y McCluskey y por qué su costo crece tan rápido con el número de variables?
5. ¿Qué es una tabla de consulta (LUT, *lookup table*) dentro de un FPGA y cómo implementa cualquier función de 4 o 6 entradas?
   Pista: busca «FPGA LUT 6-input logic element».

## Para saber más

### Para saber más

- [Nand2Tetris](https://www.nand2tetris.org/) · el curso gratuito de Nisan y Schocken que construye un computador desde la compuerta NAND, en inglés
- [Simulador de circuitos de Falstad: NAND CMOS](https://www.falstad.com/circuit/e-cmosnand.html) · el circuito de transistores de la NAND, en vivo en el navegador, en inglés
- [CircuitVerse](https://circuitverse.org/simulator) · simulador de circuitos digitales en línea para armar compuertas sin instalar nada, en inglés
- [A Symbolic Analysis of Relay and Switching Circuits](https://dspace.mit.edu/handle/1721.1/11173) · la tesis de maestría de Claude Shannon (1937) en el repositorio del MIT, en inglés
- [An Investigation of the Laws of Thought](https://www.gutenberg.org/ebooks/15114) · el libro de George Boole (1854) en el Proyecto Gutenberg, en inglés
- [CMOS en la línea de tiempo del Computer History Museum](https://www.computerhistory.org/siliconengine/complementary-mos-circuit-configuration-is-invented/) · cómo Frank Wanlass propuso CMOS en 1963, en inglés
- [Virtual AGC](https://www.ibiblio.org/apollo/) · el proyecto que conserva el código y la documentación de la computadora del Apolo, en inglés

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

---

# El conjunto de instrucciones

*Un procesador solo entiende un idioma: su conjunto de instrucciones. Este capítulo lo aprende con RISC-V, el idioma del computador del curso: los 32 registros, las cargas y los almacenamientos, los seis formatos de 32 bits, los modos de direccionamiento y los saltos. Al final, el programa que suma la lista queda escrito instrucción por instrucción, con cada bit en su lugar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html.

El material de Computación está en proceso de curado: puede tener errores.

## La ISA como contrato: lo que el programador ve y lo que el hardware promete

En los capítulos anteriores el computador del curso ganó piezas: compuertas, un sumador, una unidad aritmético-lógica o ALU (*arithmetic logic unit*) que suma, resta y compara, registros que recuerdan y una memoria con direcciones. Le falta lo más importante: alguien que le diga qué hacer. Ese alguien es un programa, y un programa, al nivel del procesador, es una lista de **instrucciones** (*instructions*): órdenes tan simples como «suma estos dos registros» o «trae la palabra que está en esta dirección».

> **Imagínalo así.** Piensa en el menú de un restaurante. Dice qué puedes pedir, cómo se pide y qué te van a traer, pero no dice quién cocina, en qué estufa ni en qué orden se pican las cebollas. El restaurante puede cambiar de cocinero, comprar un horno más rápido o abrir una sucursal con otra cocina, y tu pedido sigue funcionando, porque el menú no cambió. El conjunto de instrucciones es el menú del procesador.

Ese menú se llama **arquitectura del conjunto de instrucciones** o **ISA** (*Instruction Set Architecture*): la descripción de todo lo que un programa puede ver y usar del procesador. Incluye:

- los **registros** (*registers*) que el programa puede nombrar y su tamaño;
- las **instrucciones**, qué hace cada una y cómo se escribe en bits;
- cómo se ve la **memoria**: direcciones de byte, tamaño de la palabra y orden de los bytes;
- qué pasa cuando algo sale mal (una división por cero, una dirección inválida) y cómo se pide ayuda al sistema operativo, que es tema del capítulo 13.

Lo que la ISA **no** dice es cómo se construye el procesador: cuántas etapas tiene, cuánta memoria caché (*cache*), cuántas instrucciones ejecuta a la vez. Eso es la **microarquitectura** (*microarchitecture*), la implementación concreta del contrato, como viste en el [capítulo 1](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html). Un procesador de 5 dólares en un termostato y uno de 500 en un servidor pueden cumplir la misma ISA y correr el mismo programa, uno mucho más rápido que el otro.

La idea tiene fecha, como viste en el capítulo 1: el System/360 de IBM, de 1964, una familia de modelos muy distintos que ejecutaban los mismos programas. Lo nuevo aquí es la palabra: el artículo de Gene Amdahl, Gerrit Blaauw y Fred Brooks de ese año llamó **arquitectura** (*architecture*) a «los atributos del sistema tal como los ve el programador». Antes de eso, cambiar de computador significaba reescribir los programas.

*Diagrama: **La ISA es la frontera entre el software y el hardware.** Arriba, el software: el programa de la lista en Python y en C, el compilador y el ensamblador, que bajan todo a instrucciones. En el medio, la franja de la ISA, con lo que promete: registros, instrucciones, formatos en bits y modelo de memoria. Abajo, tres microarquitecturas que cumplen el mismo contrato RISC-V con diseños distintos: el procesador de un ciclo del capítulo 8, el segmentado del capítulo 9 y uno fuera de orden como los del capítulo 10. El software no necesita saber cuál de los tres lo está ejecutando.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-diagrama-1))

Hoy conviven tres familias de ISA que vale la pena conocer por su nombre:

- **x86-64**, la de casi todos los computadores de escritorio y de la mayoría de los servidores. Intel y AMD la fabrican con microarquitecturas propias, y los mismos programas corren en los dos.
- **ARM**, la de casi todos los teléfonos, las tabletas, los Mac con procesador Apple y muchos servidores en la nube.
- **RISC-V** (se lee «risk five»), una ISA **abierta** (*open*), que cualquiera puede implementar sin pagar licencia. Nació en 2010 en la Universidad de California en Berkeley, y su base de enteros quedó ratificada en 2019.

El computador del curso habla **RV32I**, la base de enteros de 32 bits de RISC-V: registros de 32 bits y apenas **40 instrucciones**. Todo lo demás llega como **extensiones** (*extensions*) con una letra: M para multiplicar y dividir, F y D para números de punto flotante, C para instrucciones comprimidas de 16 bits, V para vectores. RV32I es tan pequeña que cabe en un capítulo, y tan completa que un compilador de C puede traducirle cualquier programa.

## Registros, memoria e instrucciones de carga y almacenamiento

> **Imagínalo así.** Un carpintero trabaja sobre su banco: ahí caben pocas piezas, pero las tiene a la mano. Lo demás está en el depósito, donde cabe todo, pero hay que ir a buscarlo. Los registros son el banco: pocos y rapidísimos. La memoria es el depósito: enorme, numerado y más lento.

RV32I tiene **32 registros** de 32 bits, llamados `x0` a `x31`, que construiste en el [capítulo 5](https://aaramirez.github.io/arquitectura-del-computador/05-circuitos-secuenciales.html) como un banco de registros. Uno es especial: **`x0` vale siempre cero**. Escribir en él no hace nada, y leerlo da 0. Parece un desperdicio, pero ahorra instrucciones: «copiar un registro» es sumarle `x0`, y «saltar si es cero» es comparar con `x0`.

Cada registro tiene además un nombre de uso, como `sp`, `ra`, `t0` o `a0`, que viene de un acuerdo entre programas que el capítulo 7 explica. Por ahora basta saber que `a0` y `a1` suelen llevar los datos de entrada, `t0` a `t6` son de trabajo, y `sp` apunta a la pila (*stack*), la zona de memoria que el capítulo 7 explica. Aparte de los 32 está el **contador de programa** o **PC** (*program counter*), que guarda la dirección de la instrucción que se está ejecutando, y que el programa no puede escribir directamente, solo a través de los saltos.

*Diagrama: **Los registros, la memoria y una carga.** A la izquierda, los 32 registros de RV32I con su número y su nombre de uso; `x0` está fijo en cero. A la derecha, la memoria vista por bytes: la lista del curso empieza en la dirección `0x100`, y cada número ocupa una palabra de 4 bytes, así que los cinco están en `0x100`, `0x104`, `0x108`, `0x10C` y `0x110`. La flecha muestra `lw t0, 0(a0)`: con `a0 = 0x100`, la carga lee los 4 bytes que empiezan ahí y deja el 3 en `t0`. Abajo, los bytes de esa palabra en orden *little endian*: el menos significativo va primero.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-diagrama-2))

La memoria se direcciona **por byte** (*byte-addressable*): cada byte tiene su dirección. Una **palabra** (*word*) de RV32I son 4 bytes, así que palabras seguidas están a 4 direcciones de distancia. RISC-V guarda los bytes de una palabra en orden ***little endian***, el byte menos significativo en la dirección más baja, como viste en el [capítulo 2](https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html).

Lo más importante de esta sección es una regla: en RISC-V **las cuentas se hacen solo entre registros**. Para sumar un número que está en memoria, primero hay que traerlo a un registro. Por eso se dice que RISC-V es una arquitectura de **carga y almacenamiento** (*load-store architecture*), y tiene dos familias de instrucciones para mover datos:

- Las **cargas** (*loads*) traen datos de la memoria a un registro. `lw t0, 0(a0)` (*load word*) lee la palabra que está en la dirección `a0 + 0` y la deja en `t0`.
- Los **almacenamientos** (*stores*) llevan un registro a la memoria. `sw t0, 0(a0)` (*store word*) escribe `t0` en la dirección `a0 + 0`.

También hay versiones para un byte (`lb`, `lbu`, `sb`) y para media palabra de 2 bytes (`lh`, `lhu`, `sh`). La `u` del final significa sin signo (*unsigned*): al llevar un byte a un registro de 32 bits, `lb` rellena los bits de arriba copiando el signo, y `lbu` los rellena con ceros. Es el complemento a dos del capítulo 2 aplicado a la memoria.

Las demás instrucciones operan sobre registros. Las aritméticas y lógicas de RV32I son `add`, `sub`, `and`, `or`, `xor`, los desplazamientos `sll`, `srl` y `sra`, y las comparaciones `slt` y `sltu` (*set if less than*, poner un 1 si es menor), que son casi las mismas operaciones de la ALU del [capítulo 4](https://aaramirez.github.io/arquitectura-del-computador/04-circuitos-combinacionales.html). No hay multiplicación: está en la extensión M. Si compilas `a * b` para RV32I pura, el compilador llama a una pequeña función de biblioteca que multiplica con sumas y desplazamientos.

## Formatos de instrucción y su codificación en 32 bits

Para el procesador, `add a2, a2, t0` no es texto: son 32 bits en memoria. El texto que escribe una persona se llama **lenguaje ensamblador** (*assembly language*), y el programa que lo traduce a bits, **ensamblador** (*assembler*). La traducción es uno a uno: cada línea de ensamblador es una instrucción de máquina.

En RV32I todas las instrucciones miden exactamente **32 bits**, y cada una sigue uno de seis **formatos** (*instruction formats*) que dicen qué significa cada grupo de bits:

| Formato | Para qué | Ejemplo |
|---|---|---|
| R | operación entre dos registros | `add a2, a2, t0` |
| I | registro e inmediato, y cargas | `addi a0, a0, 4`, `lw t0, 0(a0)` |
| S | almacenamientos | `sw ra, 12(sp)` |
| B | bifurcaciones condicionales | `beq a1, x0, fin` |
| U | inmediato grande en la parte alta | `lui t1, 0x12345` |
| J | salto incondicional | `jal x0, bucle` |

Los 7 bits de la derecha (bits 6 a 0) son el **código de operación** (*opcode*), que dice el formato y la familia. El resto de los campos, cuando existen, están siempre en el mismo lugar: `rd`, el registro de destino, en los bits 11 a 7; `funct3`, que afina la operación, en los bits 14 a 12; `rs1`, el primer registro fuente, en los bits 19 a 15, y `rs2`, el segundo, en los bits 24 a 20. Esa regularidad no es estética: permite que el procesador lea los registros **antes** de saber qué instrucción es, y eso simplifica el decodificador del capítulo 8.

Codifiquemos `add a2, a2, t0` a mano. Es de formato R; `a2` es `x12` y `t0` es `x5`:

```
funct7   rs2    rs1    funct3  rd     opcode
0000000  00101  01100  000     01100  0110011
  add     x5     x12    add     x12    OP (registro y registro)

0000 0000 0101 0110 0000 0110 0011 0011  =  0x00560633
```

Los números que una instrucción lleva adentro se llaman **inmediatos** (*immediates*). En el formato I el inmediato ocupa 12 bits, de modo que `addi` suma un número entre −2.048 y 2.047. El procesador lo **extiende con signo** (*sign extension*) a 32 bits copiando el bit 31 de la instrucción, que en todos los formatos con inmediato es el bit de signo.

Los formatos B y J tienen una rareza: los bits del inmediato aparecen desordenados. `jal x0, bucle` salta −20 bytes, y su codificación es `0xFEDFF06F`, en la que el −20 no se reconoce a simple vista. El desorden es a propósito: los diseñadores pusieron cada bit del inmediato en la misma posición que ocupa en los otros formatos, para que el circuito que arma el número tenga menos cables cruzados. Además, como las instrucciones están en direcciones pares, el bit 0 del salto siempre vale cero y no se guarda: así un salto alcanza el doble de lejos.

*Diagrama: **Los seis formatos de RV32I, con un ejemplo real de cada uno.** Cada fila es una instrucción de 32 bits, del bit 31 a la izquierda al bit 0 a la derecha. Los colores marcan los campos: el código de operación siempre a la derecha, el destino `rd` en los bits 11 a 7, los registros fuente `rs1` y `rs2` en su lugar fijo, y el inmediato repartido donde quedó espacio. Debajo de cada fila, la instrucción en ensamblador y su código en hexadecimal: `add a2, a2, t0` (`00560633`), `lw t0, 0(a0)` (`00052283`), `sw ra, 12(sp)` (`00112623`), `beq a1, x0, fin` (`00058C63`), `lui t1, 0x12345` (`12345337`) y `jal x0, bucle` (`FEDFF06F`).* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-diagrama-3))

> **Laboratorio interactivo: Ensamblador en vivo: escribe instrucciones RV32I y mira su codificación en bits y su efecto en los registros**
>
> Elige un ejemplo o escribe tus propias instrucciones, una por línea, y pulsa «Ensamblar». Toca una fila del listado para ver sus 32 bits separados por campos. Después ejecuta paso a paso y mira qué registro o qué palabra de memoria cambia en cada instrucción. Prueba a cambiar `t0` por `t1` en una línea y mira qué campo de bits se mueve, o a escribir `addi a0, a0, 5000` y lee el error.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-lab-1

## Modos de direccionamiento: inmediato, registro, base más desplazamiento

Toda instrucción necesita sus **operandos** (*operands*), los datos con que trabaja. Un **modo de direccionamiento** (*addressing mode*) es la regla que dice dónde encontrarlos. RISC-V tiene muy pocos, a propósito:

- **Inmediato** (*immediate*): el dato viene dentro de la instrucción. `addi a0, a0, 4` suma el 4 que está en sus propios bits.
- **Registro** (*register*): el dato está en un registro. `add a2, a2, t0` toma sus dos operandos de registros.
- **Base más desplazamiento** (*base plus offset*): la dirección de memoria es un registro más un número fijo. `lw t0, 8(a0)` lee la palabra que está en `a0 + 8`. Es el único modo con que RISC-V llega a la memoria, y sirve para casi todo: el tercer elemento de un arreglo, el campo de un registro o una variable guardada en la pila.
- **Relativo al PC** (*PC-relative*): el destino de un salto es la dirección de la instrucción actual más un desplazamiento. `beq a1, x0, fin` no guarda la dirección de `fin`, sino cuánto hay que avanzar: +24 bytes.

*Diagrama: **Cuatro maneras de encontrar un operando.** Cada fila muestra una instrucción y el camino hasta su dato. Inmediato: el 4 sale de la propia instrucción. Registro: los dos sumandos salen del banco de registros. Base más desplazamiento: el procesador suma `a0 = 0x100` y 8, y con la dirección `0x108` lee el 1 de la lista. Relativo al PC: el procesador suma el PC, `0x04`, y +24, y salta a `0x1C`. A la derecha, el modo equivalente de x86-64, que puede sumar base, índice multiplicado por una escala y desplazamiento en una sola instrucción.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-diagrama-4))

¿Y si un número no cabe en 12 bits, como una dirección de 32? Se arma en dos pasos. `lui` (*load upper immediate*) pone 20 bits en la parte alta de un registro, y `addi` suma los 12 de abajo. Así se llega a una variable global: un compilador traduce `total = t;` a `lui a5, %hi(total)` seguido de `sw a0, %lo(total)(a5)`, donde `%hi` y `%lo` son las dos mitades de la dirección de `total`. Su prima `auipc` (*add upper immediate to PC*) suma los 20 bits al PC, y se usa para llegar a datos y funciones que están lejos del código.

Otras ISA son más generosas. En x86-64, `mov eax, [rdi + rsi*4 + 8]` calcula «base más índice por 4 más 8» y lee la memoria en una sola instrucción. En RV32I lo mismo necesita tres o cuatro: un desplazamiento (`slli`) para multiplicar el índice por 4, una suma y la carga. La pregunta de qué conviene más, pocas instrucciones complejas o muchas simples, es justamente la discusión entre instrucciones reducidas y complejas que viene en dos secciones.

## Saltos y bifurcaciones: cómo se escribe un `if` y un `while`

> **Imagínalo así.** En los libros de «elige tu propia aventura», cada página termina en una orden: «si abres la puerta, ve a la página 42; si no, ve a la 17». El libro se lee en orden, página tras página, salvo cuando una de esas órdenes te manda a otra parte. Un programa se ejecuta igual.

Normalmente, después de cada instrucción el PC avanza 4 bytes, a la siguiente. Las instrucciones de control cambian eso:

- Una **bifurcación condicional** (*conditional branch*) compara dos registros y, si se cumple la condición, salta. RV32I tiene seis: `beq` (igual), `bne` (distinto), `blt` y `bge` (menor y mayor o igual, con signo), y `bltu` y `bgeu` (sin signo). El salto es relativo al PC, de hasta ±4 KiB.
- Un **salto incondicional** (*jump*) siempre salta. `jal` (*jump and link*) salta a una etiqueta y guarda en un registro la dirección de la instrucción siguiente; `jalr` salta a una dirección que está en un registro. El capítulo 7 las usa para llamar funciones y volver de ellas; con `x0` como destino, el «guardar» se descarta y queda un salto simple, que el ensamblador deja escribir como `j bucle`.

Una diferencia con lo que viste en la ALU del capítulo 4: RISC-V **no tiene banderas** (*flags*). En x86 y en ARM, una instrucción compara y deja las banderas cero, negativo, acarreo y desbordamiento encendidas o apagadas, y la siguiente salta según ellas. En RISC-V la bifurcación compara y salta en la misma instrucción. Las banderas existen en la ALU, pero no se guardan entre instrucciones.

Un `if` se traduce **invirtiendo la condición**: se salta por encima del bloque cuando no hay que ejecutarlo. El valor absoluto de `x`, guardado en la dirección `0x100`:

```
# if (x < 0) x = -x;
        lw   t0, 0x100(x0)    # t0 = x
        bge  t0, x0, listo    # si x >= 0, saltar el bloque
        sub  t0, x0, t0       # x = 0 - x
listo:  sw   t0, 0x100(x0)    # guardar x
```

Un `while` lleva dos saltos: uno arriba, que sale del ciclo cuando la condición falla, y uno abajo, que vuelve a preguntar. Es exactamente la forma del programa de la lista, que el ensamblador traduce midiendo distancias: `beq` está en `0x04` y la etiqueta `fin` en `0x1C`, así que su desplazamiento es `0x1C − 0x04 = +24`; `j bucle` está en `0x18` y `bucle` en `0x04`, así que salta `0x04 − 0x18 = −20`. Un `for` es un `while` con un contador.

*Diagrama: **El flujo del programa de la lista, con las direcciones.** Cada caja es una instrucción, con su dirección a la izquierda. Las flechas grises son el camino normal, PC + 4. La flecha roja que sale de `beq` en `0x04` es la bifurcación: si `a1 = 0`, salta +24 hasta `ebreak` en `0x1C`. La flecha azul que sale de `j bucle` en `0x18` vuelve −20 hasta `0x04`. A la derecha, cuántas veces pasa por cada instrucción con la lista de 5 números: la primera y la última una vez, `beq` seis veces y el cuerpo del ciclo cinco.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-diagrama-5))

## RISC frente a CISC: RISC-V, ARM y x86-64

En los años setenta, la memoria era cara y los compiladores, flojos. Los diseñadores de procesadores respondieron con instrucciones cada vez más poderosas: una sola instrucción del VAX, de Digital Equipment, podía evaluar un polinomio entero. Un programa con instrucciones así ocupaba poca memoria y era cómodo de escribir a mano. A ese estilo se le llamó después **CISC** (*Complex Instruction Set Computer*, computador con conjunto de instrucciones complejo). El Intel 8086, de 1978, del que desciende x86-64, es de esa época.

En 1980, David Patterson y David Ditzel publicaron «The Case for the Reduced Instruction Set Computer», y propusieron lo contrario: **RISC** (*Reduced Instruction Set Computer*, computador con conjunto de instrucciones reducido). Los estudios mostraban que los compiladores casi no usaban las instrucciones complicadas, y que un procesador con instrucciones simples, todas del mismo largo, muchos registros y acceso a memoria solo por cargas y almacenamientos podía ser más rápido, porque cada instrucción es fácil de decodificar y de meter en una línea de montaje, el *pipeline* del capítulo 9. Las mismas ideas venían del proyecto 801 de IBM, de John Cocke, y dieron los procesadores RISC I de Berkeley y MIPS de Stanford, de John Hennessy.

|  | RISC-V (RV32I) | ARM (AArch64) | x86-64 |
|---|---|---|---|
| Origen | Berkeley, 2010 | Acorn, 1985; 64 bits en 2011 | Intel 8086, 1978; 64 bits de AMD, 2003 |
| Largo de instrucción | 4 bytes (2 con la extensión C) | 4 bytes | de 1 a 15 bytes |
| Registros de uso general | 32 (uno fijo en cero) | 31 | 16 |
| Memoria en una suma | no: carga y almacenamiento | no: carga y almacenamiento | sí: `add eax, [rdi]` |
| Licencia | abierta | se licencia a Arm | Intel y AMD |

Cuarenta años después, la guerra terminó en empate técnico. Desde el Pentium Pro de 1995, los procesadores x86 traducen por dentro cada instrucción compleja en **microoperaciones** (*micro-operations* o *µops*) sencillas, al estilo RISC, y las ejecutan en un núcleo que se parece mucho a uno RISC. A su vez, ARM fue sumando instrucciones complejas. Lo que sigue pesando es el costo de decodificar instrucciones de largo variable, la densidad del código, el consumo de energía y, sobre todo, cuánto software existe ya para cada ISA.

*Diagrama: **La misma función en tres ISA.** La función `suma` en C, compilada con gcc 14 (el compilador libre del proyecto GNU, *GNU Compiler Collection*) y la opción `-O2` para RISC-V de 32 bits, ARM de 64 bits y x86-64. Arriba, el cuerpo del ciclo de cada una: las tres usan 4 instrucciones por elemento, pero cada una junta trabajo de una forma distinta. x86-64 suma directo desde la memoria (`add eax, [rdi]`); ARM carga y avanza el puntero en una sola instrucción (`ldr w1, [x2], 4`), y RISC-V compara y salta en una (`bne a5, a3`). Abajo, el tamaño de la función completa: 12 instrucciones y 48 bytes en RISC-V y en ARM, porque todas miden 4 bytes, y 12 instrucciones en 28 bytes, más 7 de relleno, en x86-64.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-diagrama-6))

### Práctica (en el navegador): Compila la suma de un arreglo para tres procesadores

Vas a usar Compiler Explorer (godbolt.org), un sitio público y gratuito, sin registro, que compila código en el navegador y muestra el ensamblador que produce cada compilador.

1. Abre [godbolt.org](https://godbolt.org), elige el lenguaje C y pega esta función:

```
int suma(int *lista, int n) {
    int total = 0;
    for (int i = 0; i < n; i++)
        total += lista[i];
    return total;
}
```

2. En el selector de compilador elige «x86-64 gcc» y escribe `-O2` en el campo de opciones.
3. Con «Add new» y «Compiler», abre dos paneles más: uno con «RISC-V (32-bits) gcc» y opciones `-O2 -march=rv32i -mabi=ilp32`, y otro con «ARM64 gcc» y `-O2`.
4. En cada panel, busca el ciclo (la etiqueta a la que vuelve el último salto) y cuenta sus instrucciones. Pasa el cursor sobre una instrucción para ver su explicación.
5. Borra el `-O2` de un panel y mira qué pasa con el número de instrucciones y con los accesos a memoria.

**Qué observar:** con `-O2`, el ciclo tiene 4 instrucciones en las tres ISA. Solo en x86-64 la suma lee la memoria directamente (`add eax, DWORD PTR [rdi]`); en RISC-V hay un `lw` y un `add` separados, y en ARM un `ldr` que además avanza el puntero. Sin optimización el ciclo se alarga mucho, porque el compilador guarda y relee `total` e `i` en la memoria en cada vuelta. Las versiones del compilador cambian con el tiempo, así que el código exacto puede variar un poco.

> **Laboratorio interactivo: La misma suma en RISC-V y en x86-64: cuenta instrucciones, bytes y accesos a memoria**
>
> Elige una forma del programa (la del curso, con el ciclo rotado o la que produce gcc) y mueve el largo de la lista. Los dos listados muestran cada instrucción con sus bytes y cuántas veces se ejecuta, y las barras comparan instrucciones ejecutadas, bytes de código y lecturas de datos. Fíjate en cuál ISA gana en cada medida y en cuál empatan.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html#06-lab-2

RISC-V llegó tarde y se ganó su lugar por otra vía: no tiene dueño. Cualquier empresa o universidad puede diseñar un procesador RISC-V sin pedir permiso ni pagar regalías, y la ISA la administra RISC-V International, una asociación con sede en Suiza. Hoy está en microcontroladores, en discos y tarjetas de red, en aceleradores y en cursos como este, porque una ISA pequeña, limpia y documentada en abierto es la mejor para aprender.

### Práctica (en la terminal): Pregúntale a tu equipo qué ISA habla

Vas a ver la arquitectura de tu procesador y algunas de las extensiones que agrega a su ISA base. Son comandos de solo lectura.

```
# Windows (PowerShell)
$env:PROCESSOR_ARCHITECTURE
(Get-CimInstance Win32_Processor).Name
python -c "import platform; print(platform.machine())"

# macOS
uname -m
sysctl -n machdep.cpu.brand_string
python3 -c "import platform; print(platform.machine())"

# Linux
uname -m
lscpu
grep -m1 -E "flags|Features" /proc/cpuinfo
```

**Qué observar:** `AMD64` o `x86_64` significan x86-64 (el nombre viene de AMD, que la diseñó), y `ARM64`, `arm64` o `aarch64` significan ARM de 64 bits, como en los Mac con chip Apple. En Linux, la línea `flags` (o `Features` en ARM) lista las extensiones que tu procesador suma a la ISA base, como `sse4_2` o `avx2` en x86 y `asimd` en ARM: la misma idea de las letras M, F, C y V de RISC-V.

## El programa del curso, sumar una lista, en ensamblador de RISC-V

Con todo lo anterior, el programa que recorre el curso se puede leer bit por bit. En Python es así:

```
lista = [3, 7, 1, 9, 5]
total = 0
for x in lista:
    total += x        # total = 25
```

En RV32I, la dirección de la lista llega en `a0`, la cantidad de elementos en `a1`, y el resultado queda en `a2`. El código empieza en la dirección `0x00` y la lista está en memoria desde `0x100`:

| Dirección | Código | Instrucción | Formato | Comentario |
|---|---|---|---|---|
| 0x00 | `00000613` | `addi a2, x0, 0` | I | total = 0 |
| 0x04 | `00058C63` | `beq a1, x0, fin` | B | bucle: si no quedan, terminar (+24, a 0x1C) |
| 0x08 | `00052283` | `lw t0, 0(a0)` | I | t0 = lista[i] |
| 0x0C | `00560633` | `add a2, a2, t0` | R | total += t0 |
| 0x10 | `00450513` | `addi a0, a0, 4` | I | siguiente palabra |
| 0x14 | `FFF58593` | `addi a1, a1, -1` | I | queda uno menos |
| 0x18 | `FEDFF06F` | `jal x0, bucle` (`j bucle`) | J | volver (−20, a 0x04) |
| 0x1C | `00100073` | `ebreak` | I | fin |

Hay detalles que conviene mirar de cerca. El `for x in lista` de Python se volvió un contador que baja (`a1`) y un puntero que avanza (`a0`): el procesador no sabe qué es una lista, solo sabe sumar 4 a una dirección. `addi a2, x0, 0` pone el total en cero sumando cero a `x0`. Y `addi a1, a1, -1` resta con una suma, porque no existe un `subi`: el inmediato con signo basta. El último código, `00100073`, es `ebreak` (*environment break*), que detiene el programa y le devuelve el control al entorno, el depurador o el simulador.

Con los 5 números, el programa ejecuta **33 instrucciones** contando el `ebreak`: 11 `addi`, 6 `beq`, 5 `lw`, 5 `add` y 5 `jal`. Hace 5 lecturas de memoria, una por número, y salta 6 veces: el último `beq` y los 5 `j bucle`. Al final, `a2` vale 25. El código ocupa 8 instrucciones, 32 bytes, y los datos, 20 bytes más.

Los compiladores suelen **rotar** el ciclo: preguntan una vez antes de entrar y ponen la pregunta al final, con `bne a1, x0, bucle` (código `FE0598E3`) en lugar del `j`. Esa variante ejecuta 28 instrucciones en lugar de 33, porque cada vuelta se ahorra un salto. El laboratorio de la sección anterior compara las dos formas. En el resto del curso se usa la versión de la tabla, la más fácil de seguir.

Ese programa es la prueba de fuego de lo que viene: en el capítulo 8 el computador del curso se convierte en un procesador que ejecuta exactamente estas ocho instrucciones, una por ciclo de reloj, y en los capítulos 9 y 12 se mide cuánto lo aceleran el *pipeline* y la caché.

> **Un caso real.** **El orden de la memoria también es parte del contrato.** El [capítulo 1](https://aaramirez.github.io/arquitectura-del-computador/01-que-hay-dentro.html) contó cómo Rosetta 2 tradujo a ARM los programas x86-64 cuando Apple cambió de procesador en 2020. Traducir las instrucciones una por una no bastaba, y la razón está en una línea de la ISA que pocos leen: el **modelo de memoria** (*memory model*), las reglas sobre en qué orden ven los demás núcleos las lecturas y escrituras de un núcleo. x86-64 promete un orden casi estricto, llamado *total store order* (orden total de los almacenamientos): si un núcleo escribe primero un dato y después una marca de «listo», ningún otro núcleo ve la marca antes que el dato. ARM promete menos, y deja al procesador reordenar esos accesos para ganar velocidad. Un programa x86-64 de varios hilos traducido tal cual podía fallar de vez en cuando, sin que ninguna instrucción estuviera mal. Agregar una barrera de memoria (*memory barrier*, una instrucción que obliga a respetar el orden) después de cada acceso lo habría vuelto lento, así que los chips de Apple traen un modo de hardware que impone el orden de x86 mientras corre código traducido. El contrato no son solo las instrucciones: también lo que promete sobre la memoria.

> **En la práctica.** **Un mismo programa, un binario por ISA.** Cuando instalas un paquete de Python con `pip`, el archivo que baja lleva la ISA en el nombre: `win_amd64` para Windows en x86-64, `macosx_11_0_arm64` para un Mac con chip Apple o `manylinux_2_17_x86_64` y `manylinux_2_17_aarch64` para Linux. Las apps de Android traen sus bibliotecas en carpetas `arm64-v8a` y `x86_64`. El código fuente es uno solo; lo que cambia es el contrato que cumple cada binario. Los equipos que publican software para varias plataformas compilan una vez por ISA y prueban cada versión, porque un error de un compilador para ARM no aparece en x86.

## La idea clave

La **ISA** es el contrato entre el software y el hardware: define los registros, las instrucciones, su codificación en bits y cómo se ve la memoria, y deja libre cómo se construye el procesador. RV32I, la ISA del computador del curso, tiene 32 registros con `x0` fijo en cero, instrucciones de 32 bits en seis formatos con los campos siempre en el mismo lugar, acceso a memoria solo con cargas y almacenamientos de **base más desplazamiento**, y bifurcaciones que comparan y saltan relativas al PC. RISC y CISC son dos respuestas a la misma pregunta, cuánto trabajo debe hacer una instrucción, y hoy conviven: x86-64 por fuera es CISC y por dentro traduce a operaciones de estilo RISC. Como el contrato es el mismo, el programa de la lista, ocho instrucciones y 32 bytes, corre igual en cualquier procesador RISC-V, desde un simulador en el navegador hasta un chip de servidor.

## Pruébate

### Pruébate

- **¿Qué incluye una ISA y qué deja fuera?**
  Respuesta: Incluye los registros, las instrucciones con su efecto y su codificación, el modelo de memoria y el manejo de errores y del sistema operativo. Deja fuera la microarquitectura: cuántas etapas, cuánta caché o cuántas instrucciones a la vez ejecuta el procesador.
- **¿Por qué en RISC-V no se puede escribir `add a2, a2, 0(a0)`?**
  Respuesta: Porque RISC-V es de carga y almacenamiento: las operaciones aritméticas solo toman registros (o un inmediato). Hay que traer el dato con `lw` a un registro y después sumarlo.
- **¿Qué formato tiene `sw ra, 12(sp)` y por qué no puede ser de formato I?**
  Respuesta: Es de formato S. Un almacenamiento no escribe ningún registro, pero necesita dos registros fuente (la base `sp` y el dato `ra`); el campo `rd` de los bits 11 a 7 se usa para la parte baja del inmediato.
- **Si `beq` está en `0x40` y su etiqueta en `0x28`, ¿qué desplazamiento lleva codificado?**
  Respuesta: `0x28 − 0x40 = −24` bytes. Las bifurcaciones son relativas al PC, así que guardan la distancia, no la dirección.
- **¿Cuántas instrucciones ejecuta el programa de la lista con una lista vacía (`a1 = 0`)?**
  Respuesta: Tres: `addi a2, x0, 0`, el `beq` que salta a `fin` y el `ebreak`. En general son 6n + 3.
- **¿Cómo se pone el número 0x12345678 en un registro de RV32I?**
  Respuesta: Con dos instrucciones: `lui` carga los 20 bits altos y `addi` suma los 12 bajos. Como `addi` extiende el signo y 0x678 es positivo, basta `lui t1, 0x12345` y `addi t1, t1, 0x678`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la macrofusión (*macro-op fusion*) y por qué los procesadores x86 juntan un `test` o un `cmp` con el salto que lo sigue?
   Pista: busca «macro-op fusion cmp jcc».
2. ¿Qué es la extensión V de RISC-V y en qué se diferencia su modelo de vectores de largo variable de las instrucciones SIMD de largo fijo, como AVX de x86?
   Pista: busca «RISC-V vector extension vector length agnostic».
3. ¿Qué es Thumb en ARM, y por qué una ISA de instrucciones de 32 bits quiso tener también instrucciones de 16?
4. ¿Qué errores de un procesador puede arreglar una actualización de microcódigo y cuáles no, porque están en circuitos cableados, como el error de división del Pentium de 1994?
   Pista: busca «microcode update limitations Pentium FDIV».
5. ¿Por qué WebAssembly se describe como una ISA para una máquina que no existe?
   Pista: busca «WebAssembly virtual instruction set architecture».

## Para saber más

### Para saber más

- [Especificaciones ratificadas de RISC-V](https://riscv.org/specifications/ratified/) · el manual oficial de la ISA, con RV32I y todas las extensiones, en inglés
- [Compiler Explorer](https://godbolt.org) · compila C, C++, Rust y otros lenguajes para decenas de ISA y muestra el ensamblador, en el navegador
- [Referencia de instrucciones x86 de Félix Cloutier](https://www.felixcloutier.com/x86/) · cada instrucción de x86-64, sacada de los manuales de Intel, en inglés
- [CS 61C de Berkeley](https://cs61c.org/) · el curso de Great Ideas in Computer Architecture, que enseña RISC-V, con su simulador Venus en el navegador, en inglés

---

# Funciones, la pila y el montículo

*Un programa de verdad está hecho de funciones que se llaman unas a otras, escritas por personas distintas. Este capítulo baja una función al ensamblador de RISC-V: cómo se llama y cómo se vuelve, quién guarda cada registro, qué hay en un marco de pila, qué pasa en la memoria durante una recursión y dónde vive cada variable de un programa. La suma de la lista, ahora recursiva, se mira marco por marco.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html.

El material de Computación está en proceso de curado: puede tener errores.

## Del C al ensamblador: variables, expresiones y ciclos (la traducción completa está en Compiladores)

En el capítulo 6, el programa de la lista se escribió directamente en ensamblador. Casi nadie programa así: se escribe en un lenguaje como C, Rust o Python, y un **compilador** (*compiler*) lo traduce a instrucciones. C es el lenguaje que más se parece a la máquina, y por eso sirve para ver la traducción casi línea por línea. Esta es la suma de la lista en C, escrita a propósito con la misma forma que el ensamblador del curso:

```
int suma(int *lista, int n) {
    int total = 0;              // addi a2, x0, 0
    while (n != 0) {            // bucle: beq a1, x0, fin
        total += *lista;        //   lw t0, 0(a0)   y   add a2, a2, t0
        lista++;                //   addi a0, a0, 4
        n--;                    //   addi a1, a1, -1
    }                           //   j bucle
    return total;               // fin
}
```

*Diagrama: **Del C al ensamblador, pieza por pieza.** A la izquierda, la función `suma` en C; a la derecha, las instrucciones del programa de la lista en la base de enteros de RISC-V. Los colores unen cada pieza con su traducción: las variables locales `lista`, `n` y `total` viven en los registros `a0`, `a1` y `a2`; el `while` se vuelve una bifurcación arriba y un salto abajo; `total += *lista` se parte en una carga y una suma, y `lista++` suma 4, no 1, porque un `int` ocupa 4 bytes. Abajo, otras traducciones típicas: una expresión, una variable global y una multiplicación sin la extensión M.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-diagrama-1))

Tres ideas salen de mirar esa traducción:

- **Las variables locales viven en registros** mientras quepan. `lista`, `n` y `total` nunca tocan la memoria: son `a0`, `a1` y `a2`. Cuando no quedan registros, o cuando el programa necesita la dirección de una variable, el compilador la guarda en la pila, como se ve más adelante.
- **Una expresión se vuelve una secuencia** de instrucciones simples con resultados intermedios en registros temporales. `y = 4 * x + 3` es `slli a0, a0, 2` (multiplicar por 4 es desplazar 2 bits a la izquierda) seguido de `addi a0, a0, 3`. Una multiplicación general, `a * b`, en RV32I (la base de enteros de RISC-V, de 32 bits) sin la extensión M (la de multiplicar y dividir) se vuelve una llamada a una función de biblioteca, `__mulsi3`, que multiplica con sumas y desplazamientos.
- **Las variables globales viven en memoria**, en una dirección fija. Para escribir `total = t` cuando `total` es global, gcc (*GNU Compiler Collection*, el compilador libre más usado) arma la dirección en dos partes: `lui a5, %hi(total)` y `sw a0, %lo(total)(a5)`.

La aritmética de punteros también aparece: `lista++` en C avanza **un elemento**, y el compilador lo traduce a sumar 4 bytes, el tamaño de un `int`. Lo que el capítulo 6 hacía a mano, el compilador lo deduce del tipo.

Un compilador real no traduce línea por línea. Con optimización (la opción `-O2` de gcc), la función de arriba sale distinta: calcula la dirección final de la lista y compara punteros en lugar de contar, y pone la pregunta del ciclo al final. Cómo un compilador analiza, transforma y elige instrucciones es el tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html); aquí importa lo que el procesador necesita para que todo eso funcione: llamar a una función y volver.

## Llamar y volver: la dirección de retorno

> **Imagínalo así.** Estás leyendo una novela y aparece una nota al pie que te manda al apéndice. Antes de ir, dejas un marcapáginas donde estabas. Lees el apéndice y vuelves al marcapáginas. Si el apéndice te manda a otra nota, necesitas un segundo marcapáginas, y vuelves en orden inverso: primero al apéndice, después a la novela.

Una **función** (*function*), también llamada procedimiento o subrutina, es un trozo de código que se puede usar desde muchos lugares. El problema es la vuelta: si `suma` se llama desde tres partes del programa, al terminar tiene que saber a cuál de las tres volver. La dirección a la que debe volver se llama **dirección de retorno** (*return address*), y es la instrucción que sigue a la llamada.

RISC-V resuelve la ida y la vuelta con las dos instrucciones de salto del capítulo 6:

- `jal ra, suma` (*jump and link*, saltar y enlazar) hace dos cosas en un solo paso: guarda en el registro `ra` (*return address*, `x1`) la dirección de la instrucción siguiente, PC + 4 (el PC, *program counter* o contador de programa, es el registro que guarda la dirección de la instrucción en curso), y salta a `suma`. El ensamblador deja escribirla como `call suma`.
- `jalr x0, 0(ra)` salta a la dirección que está en `ra`, y descarta la suya escribiéndola en `x0`. Es la vuelta, y el ensamblador la deja escribir como `ret`.

Si el programa principal está en `0x00` y hace `jal ra, suma` en la dirección `0x0C`, entonces `ra` queda en `0x10` y la ejecución sigue en `suma`. Cuando `suma` llega a `ret`, el PC vuelve a `0x10`, justo después de la llamada.

*Diagrama: **Una llamada y su vuelta, paso a paso.** Tres líneas de vida: el programa principal, la función `suma` y el registro `ra`. ① El principal pone los argumentos: `a0 = 0x100` y `a1 = 5`. ② `jal ra, suma` en `0x0C` escribe `ra = 0x10` y salta a `0x14`. ③ `suma` guarda `ra` en la pila, porque va a hacer otra llamada que lo pisaría. ④ `suma` trabaja y deja el resultado, 25, en `a0`. ⑤ Restaura `ra` desde la pila. ⑥ `ret` salta a `0x10`, y el principal encuentra el resultado en `a0`. A la derecha, la misma llamada en x86-64, donde `call` guarda la dirección de retorno en la pila y `ret` la saca de ahí.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-diagrama-2))

Cada conjunto de instrucciones (ISA, *Instruction Set Architecture*) lo hace a su manera. En ARM, la instrucción `bl` (*branch with link*) guarda la dirección de retorno en el registro de enlace `x30` (*link register*), como RISC-V. En x86-64 no hay registro de enlace: `call` empuja la dirección de retorno a la memoria, a la pila, y `ret` la saca. Es la lectura de memoria de más que viste en el laboratorio del capítulo 6.

Un registro de enlace es rápido, pero tiene un problema: **solo hay uno**. Si `suma` llama a otra función, el nuevo `jal` pisa `ra` y la dirección de vuelta al programa principal se pierde. La solución es guardar `ra` en la memoria antes de llamar y recuperarla antes de volver. Como las llamadas se anidan y se deshacen en orden inverso, como los marcapáginas, el lugar natural para guardarla es una **pila**.

## La convención de llamada: argumentos, valor de retorno y registros que se guardan

> **Imagínalo así.** En una cocina compartida hay reglas que nadie escribe en la pared pero todos cumplen: las ollas grandes se devuelven limpias a su estante; las tablas de picar se pueden dejar sucias, y si alguien necesita la suya limpia después, la lava antes de prestarla. Gracias a esas reglas, diez personas cocinan sin pelearse y sin preguntar.

Una función compilada hoy por una persona tiene que poder llamar a una biblioteca compilada hace diez años por otra. Para eso todos siguen el mismo acuerdo, la **convención de llamada** (*calling convention*): dónde van los argumentos, dónde queda el resultado y qué registros puede usar una función sin preguntar. Junto con el tamaño de los tipos y el formato de los archivos ejecutables forma la **ABI** (*Application Binary Interface*, interfaz binaria de aplicación), el contrato del código ya compilado, igual que el conjunto de instrucciones es el contrato del hardware.

En RISC-V, la convención de llamada dice:

| Registros | Nombre | Para qué | ¿Quién lo cuida? |
|---|---|---|---|
| `a0` a `a7` | argumentos | los primeros 8 argumentos; `a0` y `a1` traen el resultado | el llamador |
| `t0` a `t6` | temporales | trabajo de paso | el llamador |
| `s0` a `s11` | guardados | valores que deben sobrevivir a una llamada | el llamado |
| `ra` | dirección de retorno | adónde volver | el llamador |
| `sp` | puntero de pila | el tope de la pila | el llamado |
| `zero`, `gp`, `tp` | cero, global, hilo | constantes del programa | nadie los cambia |

La columna de la derecha es la clave. Los registros **guardados por el llamado** (*callee-saved*), `s0` a `s11` y `sp`, son las ollas grandes: una función puede usarlos, pero tiene que dejarlos como los encontró, guardando su valor al entrar y restaurándolo al salir. Los registros **guardados por el llamador** (*caller-saved*), los `t`, los `a` y `ra`, son las tablas de picar: cualquier función los puede pisar, y si el llamador necesita uno después de la llamada, lo guarda él antes de llamar.

¿Por qué dos clases? Porque así cada función paga solo por lo que usa. Una función pequeña que no llama a nadie (una **función hoja**, *leaf function*) hace todo su trabajo con temporales y no guarda nada. El programa de la lista del capítulo 6 es así: no toca la memoria más que para leer los números. Una función que llama a otras guarda sus valores importantes en registros `s`, y solo una vez, al entrar.

Si una función recibe más de 8 argumentos, los que sobran van en la pila. Y si el resultado no cabe en dos registros, como una estructura grande, el llamador reserva el espacio y pasa su dirección como argumento oculto.

*Diagrama: **La convención de llamada en tres ABI.** Arriba, los 32 registros de RISC-V pintados por su papel: argumentos y resultado, temporales, guardados por el llamado, y los especiales `ra` y `sp`. Abajo, la misma información para x86-64 en Linux y macOS (System V), con los argumentos en `rdi`, `rsi`, `rdx`, `rcx`, `r8` y `r9` y el resultado en `rax`, y para x86-64 en Windows, con los argumentos en `rcx`, `rdx`, `r8` y `r9` y 32 bytes de espacio reservado en la pila. Es el mismo procesador con dos convenciones distintas: el sistema operativo también es parte de la ABI.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-diagrama-3))

La última fila de la figura sorprende a mucha gente: un mismo procesador x86-64 sigue dos convenciones distintas según el sistema operativo. En Linux y macOS rige la ABI System V, que pasa el primer argumento en `rdi`; en Windows, la ABI de Microsoft lo pasa en `rcx`. Por eso una biblioteca compilada para Linux no se puede enlazar tal cual con un programa de Windows, aunque los dos corran en el mismo chip.

## El marco de pila: variables locales, puntero de marco y dirección de retorno

> **Imagínalo así.** En la bandeja de platos de un comedor solo se toca el de arriba: el que llega pone su plato encima, y el que se va retira el último que se puso. Nadie saca un plato del medio. La pila de un programa funciona así, y cada plato es todo lo que una llamada necesita guardar.

La **pila** (*stack*) es una zona de la memoria que el programa usa con la disciplina del último en entrar, primero en salir (*last in, first out*, LIFO), la misma de la estructura de datos de [Algoritmos, cap. 4](https://aaramirez.github.io/algoritmos/04-estructuras-lineales.html). El registro **`sp`** (*stack pointer*, puntero de pila) apunta a su tope. Por costumbre, en RISC-V, ARM y x86, la pila **crece hacia abajo**: empieza en una dirección alta y, para apilar, `sp` baja. Apilar 16 bytes es `addi sp, sp, -16`; desapilarlos, `addi sp, sp, 16`. No hay instrucciones especiales para la pila en RISC-V: es memoria común, manejada con `sw`, `lw` y aritmética sobre `sp`.

Cada llamada apila un bloque llamado **marco de pila** o **marco de activación** (*stack frame* o *activation record*) con lo que esa llamada necesita guardar:

- la **dirección de retorno**, si la función va a llamar a otra;
- los **registros guardados** (`s0`, `s1`…) que la función va a usar;
- las **variables locales** que no caben en registros, o cuya dirección se necesita;
- los argumentos de más para las funciones que llame.

La convención de RISC-V pide además que `sp` sea siempre múltiplo de 16, así que los marcos miden 16, 32, 48 bytes…

El código que arma el marco al entrar se llama **prólogo** (*prologue*), y el que lo desarma al salir, **epílogo** (*epilogue*). Esta es la versión recursiva de la suma de la lista, que se usa en el resto del capítulo:

```
int suma(int *lista, int n) {
    if (n == 0)
        return 0;
    return lista[0] + suma(lista + 1, n - 1);
}
```

Y esta es su traducción a RV32I, con un programa principal que la llama. El código empieza en `0x00`, la lista sigue en `0x100` y la pila empieza en `0x1000`:

| Dirección | Código | Instrucción | Comentario |
|---|---|---|---|
| 0x00 | `10000513` | `addi a0, x0, 0x100` | a0 = dirección de la lista |
| 0x04 | `00500593` | `addi a1, x0, 5` | a1 = n |
| 0x08 | `00001137` | `lui sp, 0x1` | sp = 0x1000: la pila empieza arriba |
| 0x0C | `008000EF` | `jal ra, suma` | llamar |
| 0x10 | `00100073` | `ebreak` | fin: a0 = 25 |
| 0x14 | `FF010113` | `addi sp, sp, -16` | **suma:** abrir un marco de 16 bytes |
| 0x18 | `00112623` | `sw ra, 12(sp)` | guardar la dirección de retorno |
| 0x1C | `00812423` | `sw s0, 8(sp)` | guardar el s0 del llamador |
| 0x20 | `00912223` | `sw s1, 4(sp)` | guardar el s1 del llamador |
| 0x24 | `01010413` | `addi s0, sp, 16` | s0 = puntero de marco |
| 0x28 | `00058E63` | `beq a1, x0, base` | si n = 0, ir al caso base |
| 0x2C | `00052483` | `lw s1, 0(a0)` | s1 = lista[0] |
| 0x30 | `00450513` | `addi a0, a0, 4` | el resto de la lista |
| 0x34 | `FFF58593` | `addi a1, a1, -1` | n − 1 |
| 0x38 | `FDDFF0EF` | `jal ra, suma` | llamada recursiva |
| 0x3C | `00950533` | `add a0, a0, s1` | resultado + lista[0] |
| 0x40 | `0080006F` | `j salir` |  |
| 0x44 | `00000513` | `addi a0, x0, 0` | **base:** la suma de nada es 0 |
| 0x48 | `00C12083` | `lw ra, 12(sp)` | **salir:** recuperar la dirección de retorno |
| 0x4C | `00812403` | `lw s0, 8(sp)` | recuperar s0 |
| 0x50 | `00412483` | `lw s1, 4(sp)` | recuperar s1 |
| 0x54 | `01010113` | `addi sp, sp, 16` | cerrar el marco |
| 0x58 | `00008067` | `jalr x0, 0(ra)` | volver (`ret`) |

Las cinco primeras instrucciones de `suma`, de `0x14` a `0x24`, son el prólogo; las cinco últimas, de `0x48` a `0x58`, el epílogo. Fíjate en por qué `lista[0]` va a `s1` y no a un temporal: tiene que sobrevivir a la llamada recursiva de `0x38`, y la convención solo garantiza eso para los registros `s`. A cambio, `suma` debe guardar el `s1` de quien la llamó y devolvérselo intacto.

*Diagrama: **El marco de una llamada a `suma`.** La memoria de la pila con las direcciones altas arriba. El marco de la primera llamada ocupa de `0xFF0` a `0xFFF`: en `0xFFC` la dirección de retorno (`0x10`), en `0xFF8` el `s0` del llamador, en `0xFF4` su `s1`, y en `0xFF0` 4 bytes de relleno para que el marco mida 16. `sp` apunta a la base del marco, `0xFF0`, y el puntero de marco `s0` a su borde de arriba, `0x1000`. A la derecha, el prólogo que lo arma y el epílogo que lo desarma, unidos con flechas a cada casilla.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-diagrama-4))

El registro `s0` cumple aquí un segundo papel, el de **puntero de marco** (*frame pointer*, por eso también se llama `fp`). `sp` puede moverse mientras la función trabaja, por ejemplo si apila argumentos para otra llamada; `s0` queda fijo en el borde del marco, así que una variable local siempre está a la misma distancia de él. Los compiladores, con optimización, suelen omitirlo y usar `s0` como un registro más. Pero los depuradores y los perfiladores lo agradecen, porque siguiendo la cadena de punteros de marco reconstruyen quién llamó a quién: desde 2023, Fedora y luego Ubuntu volvieron a compilar sus paquetes con puntero de marco por esa razón.

## Recursión vista desde la pila

Una función **recursiva** (*recursive*) se llama a sí misma. Para la máquina no hay nada especial en eso: cada llamada es una llamada más, con su propio marco y sus propias copias de `ra`, `s0` y `s1`. Es la pila de llamadas que viste desde Python en [Algoritmos, cap. 2](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html), ahora con sus direcciones y sus bytes.

Con la lista de 5 números, `suma` se llama 6 veces: con 5, 4, 3, 2, 1 y 0 elementos. La pila llega a 6 marcos de 16 bytes, y `sp` baja de `0x1000` a `0xFA0`. Cada marco guarda una dirección de retorno: el primero, `0x10`, la del programa principal; los otros cinco, `0x3C`, la instrucción que sigue a la llamada recursiva. Después los marcos se desapilan en orden inverso, y cada uno devuelve en `a0` la suma de su parte: 0, 5, 14, 15, 22 y 25.

*Diagrama: **La pila durante `suma(lista, 5)`.** El tiempo corre de izquierda a derecha y cada columna es una foto de la pila. Al bajar, cada llamada apila un marco de 16 bytes con su `ra`, `s0` y `s1`: en el caso base hay 6 marcos y `sp = 0xFA0`. Al subir, cada marco se cierra y deja su resultado en `a0`: 0, 5, 14, 15, 22 y 25. Arriba, el contenido de cada marco: el `s1` guardado de cada nivel es el número que el nivel de arriba había cargado (3, 7, 1, 9 y 5), y todas las direcciones de retorno son `0x3C`, salvo la del primer marco, `0x10`.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-diagrama-5))

> **Laboratorio interactivo: La pila en vivo: ejecuta una función recursiva paso a paso y mira los marcos apilarse y desapilarse**
>
> Avanza instrucción por instrucción por la suma recursiva. A la izquierda, el código con la instrucción actual marcada; al centro, los registros que importan; a la derecha, la memoria de la pila, con cada marco de un color y `sp` y `s0` señalados. Cambia el número de elementos y el tamaño de la pila: con poco espacio, mira qué pasa cuando un marco ya no cabe.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-lab-1

La recursión tiene un precio que el procesador hace visible. La versión con ciclo del capítulo 6 ejecuta 33 instrucciones y solo lee 5 palabras de memoria. La recursiva ejecuta **102** instrucciones, escribe 18 palabras en la pila y lee 23 (las 5 de la lista y 18 para restaurar registros). Y usa memoria en proporción a $n$: un marco por elemento.

Esa memoria se acaba. Si una recursión se hunde demasiado, `sp` sale de la zona reservada para la pila y pisa otra cosa: es un **desbordamiento de pila** (*stack overflow*). Los sistemas operativos ponen una página prohibida justo debajo de la pila para que el error se detecte en lugar de corromper datos, y el programa muere con un error de segmentación. En Linux, la pila del hilo principal tiene por omisión 8 MiB; en Windows, 1 MB. Python pone su propio tope, de 1.000 llamadas, para fallar antes con un `RecursionError` legible.

A veces el compilador elimina la recursión. Si compilas la `suma` recursiva con `gcc -O2`, el resultado no tiene ninguna llamada: gcc reconoce el patrón, reordena las sumas y produce un ciclo como el del capítulo 6. Es lo que muestra la práctica que sigue.

### Práctica (en el navegador): Compila una función recursiva con y sin optimización

Vas a ver en Compiler Explorer (godbolt.org), sin instalar nada, el prólogo, el epílogo y la llamada de la `suma` recursiva, y qué hace con ellos el optimizador.

1. Abre [godbolt.org](https://godbolt.org), elige C y pega la función:

```
int suma(int *lista, int n) {
    if (n == 0)
        return 0;
    return lista[0] + suma(lista + 1, n - 1);
}
```

2. Elige el compilador «RISC-V (32-bits) gcc» con las opciones `-O0 -march=rv32i -mabi=ilp32`. Busca el prólogo al principio de `suma` y el epílogo al final.
3. Abre un segundo compilador, «x86-64 gcc», con `-O0`, y busca las instrucciones `push rbp`, `call suma` y `ret`.
4. Cambia `-O0` por `-O1` y después por `-O2` en los dos paneles.

**Qué observar:** con `-O0`, RISC-V abre un marco de 32 bytes (`addi sp,sp,-32`), guarda la dirección de retorno con `sw ra,28(sp)`, usa `s0` como puntero de marco (`addi s0,sp,32`) y guarda hasta los argumentos en la pila; x86-64 empuja `rbp` y su `call` deja la dirección de retorno en la pila. Con `-O1` el marco baja a 16 bytes y solo guarda `ra` y `s0`. Con `-O2` desaparecen el `call`, el prólogo y el epílogo: gcc convirtió la recursión en un ciclo con `bne` (o `jne`). Con otras versiones de gcc el código exacto puede variar.

### Práctica (en la terminal): Mira la pila de Python: profundidad, tope y la instrucción que llama

Python también tiene una pila de llamadas, con un marco por llamada. Vas a contar sus marcos, a chocar con su tope y a ver con el módulo `dis` las instrucciones de su máquina virtual que llaman y vuelven. Solo necesitas Python 3.

1. Guarda este programa como `pila.py`:

```
"""La pila de llamadas de Python: profundidad, tope y el código de bytes de una llamada.

Uso: python pila.py
"""
import dis
import sys

hondo = 0

def profundidad():
    """Cuántos marcos hay en la pila de Python, contando desde el del programa principal."""
    marco, k = sys._getframe(1), 0
    while marco is not None:
        marco, k = marco.f_back, k + 1
    return k

def suma(lista, n):
    """La suma de la lista del curso, escrita con recursión: un marco por elemento."""
    global hondo
    if n == 0:
        hondo = profundidad()       # en el caso base la pila está en su punto más alto
        return 0
    return lista[n - 1] + suma(lista, n - 1)

lista = [3, 7, 1, 9, 5]
print("suma de la lista:", suma(lista, len(lista)), "| marcos en el caso base:", hondo)
print("tope de recursión de Python:", sys.getrecursionlimit())
for n in (500, 5_000):
    try:
        print(f"suma de {n} números:", suma(list(range(n)), n), "| marcos en el caso base:", hondo)
    except RecursionError as e:
        print(f"suma de {n} números: RecursionError ({e})")
print("\nEl código de bytes de suma (busca CALL y RETURN_VALUE):")
dis.dis(suma)
```

2. Córrelo:

```
# Windows (PowerShell)
python pila.py

# macOS y Linux
python3 pila.py
```

**Qué observar:** la suma da 25 con 7 marcos en el caso base: el del programa principal y 6 de `suma`, los mismos 6 que en RISC-V. Con 500 números hay 502 marcos y todo funciona; con 5.000 aparece `RecursionError`, el tope de 1.000 de Python. En el listado de `dis`, `CALL` es la llamada y `RETURN_VALUE` (o `RETURN_CONST`) la vuelta; los nombres cambian un poco entre versiones de Python, porque son de la máquina virtual de Python, no de tu procesador.

## El mapa de memoria de un programa: código, datos, montículo y pila

> **Imagínalo así.** Piensa en un edificio. En la planta baja está el código, que nadie debe cambiar. Arriba, las oficinas de los datos fijos. Desde el segundo piso hacia arriba crece una bodega que se agranda según lo que llega. Y desde la azotea hacia abajo se apilan las cajas de trabajo de cada tarea. La bodega sube, las cajas bajan, y entre las dos queda el espacio libre.

Cuando un sistema operativo carga un programa, le arma un **mapa de memoria** (*memory map*) con regiones de usos distintos. En un programa de C en Linux son, de las direcciones bajas a las altas:

- **Código** (*text*): las instrucciones. Se puede leer y ejecutar, pero no escribir.
- **Datos de solo lectura** (*read-only data*, `.rodata`): constantes y textos fijos, como `"lista vacía"`.
- **Datos** (*data*, `.data`): las variables globales con valor inicial, como `int lista[5] = {3, 7, 1, 9, 5};`.
- **Datos en cero** (`.bss`): las globales sin valor inicial, que arrancan en cero y no ocupan espacio en el archivo ejecutable.
- **Montículo** (*heap*): la memoria que el programa pide mientras corre, con `malloc` en C, `new` en C++ y Java, o cada vez que Python crea un objeto. Crece hacia las direcciones altas.
- **Pila** (*stack*): los marcos de las llamadas, que crece hacia abajo desde las direcciones altas.

Ojo con el nombre: el **montículo** de este capítulo es una **región de memoria dinámica**; no tiene relación con el montículo binario, la estructura de datos de [Algoritmos, cap. 7](https://aaramirez.github.io/algoritmos/07-monticulos.html). Comparten el nombre en inglés, *heap*, y nada más.

Las dos regiones que crecen se manejan de formas muy distintas. La **pila** es automática: el código que genera el compilador la agranda y la achica moviendo `sp`, y una variable local desaparece sola cuando su función vuelve. El **montículo** es manual en C: `malloc` busca un bloque libre y devuelve su dirección, y el bloque vive hasta que el programa llama a `free`. Olvidar el `free` deja memoria ocupada para siempre, y usar un bloque después de liberarlo es uno de los errores más peligrosos de C. Java, Python y Go lo resuelven con un recolector de basura (*garbage collector*), que está en [Compiladores](https://aaramirez.github.io/compiladores/temario.html); cómo el sistema operativo le entrega más memoria al montículo está en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

*Diagrama: **El mapa de memoria de un programa.** A la izquierda, el de un programa de C en Linux x86-64, de abajo hacia arriba: código, datos de solo lectura, datos, datos en cero, el montículo creciendo hacia arriba, las bibliotecas compartidas, y la pila creciendo hacia abajo desde cerca de `0x7FFF_FFFF_FFFF`, el final de la mitad baja de las direcciones de 48 bits; por encima está el núcleo del sistema operativo, al que el programa no puede entrar. A la derecha, el mapa del computador del curso, de 4 KiB: el código desde `0x000`, la lista desde `0x100`, la zona del manejador de interrupciones y del teclado del capítulo 13 de `0x200` a `0x3FF`, el montículo desde `0x400` y la pila desde `0x1000` hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-diagrama-6))

En un Linux real, las direcciones cambian en cada ejecución: el sistema operativo coloca la pila, el montículo y las bibliotecas en lugares al azar, una defensa llamada **ASLR** (*Address Space Layout Randomization*, aleatorización del espacio de direcciones). En el computador del curso todo está quieto, para poder seguirlo con el dedo.

> **Laboratorio interactivo: Mapa de memoria: declara variables globales, locales y dinámicas y mira en qué región cae cada una**
>
> Toca cada línea del programa en C para declarar su variable y mira dónde aparece en el mapa de memoria del computador del curso, con su dirección. Después mueve la profundidad de las llamadas y los bloques pedidos con `malloc`: la pila baja, el montículo sube, y si se encuentran, el programa se queda sin memoria.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-lab-2

## Por qué escribir fuera de un arreglo es peligroso (la explotación está en Seguridad informática)

C no revisa los límites de un arreglo. Si una función tiene un arreglo local `char nombre[8]` y copia en él 16 bytes, C copia los 16: los 8 que sobran caen en lo que haya a continuación en la memoria. Y lo que hay a continuación, en el marco de pila, es justo lo más delicado.

En RISC-V, un marco típico con un arreglo de 8 bytes pone el arreglo abajo, en `0(sp)` a `7(sp)`, el `s0` guardado en `8(sp)` y la dirección de retorno en `12(sp)`. Como el arreglo se llena hacia las direcciones altas, el byte 9 pisa el `s0` del llamador y los bytes 13 a 16 pisan la **dirección de retorno**. La función sigue su trabajo sin enterarse, llega al epílogo, carga en `ra` lo que haya quedado ahí y salta. Si son bytes de un nombre largo, el programa salta a una dirección sin sentido y muere. Si alguien eligió esos bytes a propósito, el programa salta adonde ese alguien quiso.

*Diagrama: **Escribir fuera de un arreglo pisa el marco.** A la izquierda, un marco de 16 bytes con el arreglo `nombre[8]` abajo, el `s0` guardado y la dirección de retorno arriba. En el medio, después de copiar un nombre de 7 letras más el cero final: todo en su sitio. A la derecha, después de copiar 16 bytes: los 8 de más pisaron el `s0` y la dirección de retorno, y al volver, `ret` salta a una dirección que nadie eligió, o que eligió quien escribió los datos.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html#07-diagrama-7))

Este error, el **desbordamiento de búfer** (*buffer overflow*), es tan viejo como C y sigue apareciendo. Hay defensas en varias capas: el compilador pone un valor testigo (*stack canary*) entre las variables y la dirección de retorno y revisa que siga intacto antes de volver; el procesador marca la pila como no ejecutable; el sistema operativo cambia las direcciones con ASLR. Y hay lenguajes que revisan cada acceso: en Python, `lista[5]` sobre una lista de 5 elementos lanza `IndexError` en lugar de leer lo que siga en la memoria, y Rust revisa los límites salvo que el programador lo desactive explícitamente. Cómo se explota un desbordamiento y cómo se combinan las defensas es tema de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

> **Un caso real.** El 2 de noviembre de 1988, un programa empezó a copiarse solo de un computador a otro por Internet, que entonces unía unas 60.000 máquinas. Fue el gusano de Morris, y una de sus vías de entrada era el servicio `fingerd`, que leía una línea de la red con la función `gets` de C en un arreglo de 512 bytes en la pila. `gets` no sabe cuánto mide el arreglo: copia hasta el fin de línea. El gusano mandaba una línea más larga, que pisaba la dirección de retorno con una dirección dentro de sus propios datos. Se estima que infectó varios miles de máquinas en un día. `gets` fue declarada obsoleta y quedó eliminada del lenguaje en la norma C11.

> **En la práctica.** **Leer una traza de la pila.** Cuando un programa falla, el mensaje que muestra Python (*Traceback*), Java o un depurador como gdb (`bt`, *backtrace*) es la pila de llamadas leída marco por marco: qué función llamó a cuál, de la más reciente a la más antigua. Los equipos de soporte la leen de abajo hacia arriba para entender cómo se llegó al error. Los perfiladores, como `perf` en Linux, toman miles de fotos de la pila por segundo para contar en qué funciones pasa el tiempo un programa; esas fotos son las que dibujan los gráficos de llamas (*flame graphs*), y son más fáciles de tomar cuando los programas guardan el puntero de marco.

## La idea clave

Llamar a una función es guardar adónde volver y saltar; en RISC-V lo hace `jal ra`, y `ret` vuelve. Como las llamadas se anidan, cada una apila un **marco de pila** con su dirección de retorno, los registros que debe preservar y sus variables locales, y lo desapila al volver: el prólogo y el epílogo. La **convención de llamada** decide quién guarda qué: argumentos y resultado en `a0` a `a7`, temporales que cuida el llamador y registros `s` que cuida el llamado. Gracias a ese acuerdo se combina código de distintos autores y compiladores. La recursión es una llamada más: la suma de la lista apila 6 marcos y ejecuta 102 instrucciones en lugar de 33. El mapa de memoria reparte el programa en código, datos, un montículo que sube y una pila que baja. Y como C no revisa los límites, escribir fuera de un arreglo puede pisar la dirección de retorno.

## Pruébate

### Pruébate

- **¿Qué hace exactamente `jal ra, suma` si está en la dirección `0x0C`?**
  Respuesta: Guarda `0x10` (PC + 4) en `ra` y salta a la dirección de `suma`. Al terminar, `ret` (`jalr x0, 0(ra)`) vuelve a `0x10`.
- **¿Por qué `suma` guarda `ra` en la pila si `jal` ya lo dejó en un registro?**
  Respuesta: Porque `suma` llama a otra función (a sí misma), y ese segundo `jal` pisaría `ra`. Una función hoja, que no llama a nadie, puede dejar `ra` en su registro.
- **Una función usa `t0` y `s2`, y llama a otra. ¿Cuál de los dos puede encontrar cambiado después de la llamada y quién debe guardar cada uno?**
  Respuesta: `t0` puede volver cambiado: es temporal, y si el llamador lo necesita, lo guarda él antes de llamar. `s2` vuelve intacto: lo debe guardar y restaurar la función llamada si lo usa.
- **Con la pila en `0x1000` y marcos de 16 bytes, ¿cuánto vale `sp` en el caso base de `suma` con una lista de 3 elementos?**
  Respuesta: Hay 4 llamadas (con 3, 2, 1 y 0 elementos), así que 4 marcos: `0x1000 − 64 = 0xFC0`.
- **¿En qué región del mapa de memoria vive cada uno: una variable global con valor inicial, una variable local, el bloque que devuelve `malloc` y el código de `suma`?**
  Respuesta: En los datos (`.data`), en la pila (o en un registro), en el montículo y en el código, respectivamente.
- **¿Por qué copiar 16 bytes en un arreglo local de 8 puede hacer que una función «vuelva» a un lugar equivocado?**
  Respuesta: Porque en el marco, por encima del arreglo, están el `s0` guardado y la dirección de retorno; los bytes de más los pisan, y el epílogo carga en `ra` lo que quedó y salta ahí.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la zona roja (*red zone*) de 128 bytes de la ABI de x86-64 en Linux y por qué una función hoja puede usar la pila sin mover `rsp`?
   Pista: busca «System V ABI red zone».
2. ¿Por qué la convención de RISC-V y la de x86-64 piden que el puntero de pila esté alineado a 16 bytes?
   Pista: busca «stack alignment 16 bytes SSE».
3. ¿Qué es una llamada de cola (*tail call*) y por qué algunos lenguajes garantizan que no gasta pila mientras Python decidió no hacerlo?
   Pista: busca «tail call optimization Guido van Rossum».
4. ¿Qué es una pila sombra (*shadow stack*) por hardware, como la de Intel CET, y qué ataque frena?
5. ¿Cómo hace `malloc` para recordar qué bloques del montículo están libres, y qué es la fragmentación?
   Pista: busca «malloc free list fragmentation».
6. ¿Qué hace `alloca` en C y por qué se considera arriesgado?

## Para saber más

### Para saber más

- [ABI de RISC-V (psABI)](https://github.com/riscv-non-isa/riscv-elf-psabi-doc) · la convención de llamada oficial de RISC-V, con los papeles de cada registro, en inglés
- [Convención de llamada x64 de Microsoft](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention) · cómo llama Windows a una función en x86-64, con el espacio reservado en la pila
- [Computer Systems: A Programmer's Perspective](https://csapp.cs.cmu.edu/) · el libro de Bryant y O'Hallaron, de Carnegie Mellon, cuyo capítulo 3 recorre funciones, pilas y desbordamientos en x86-64, en inglés
- [Compiler Explorer](https://godbolt.org) · para ver el prólogo y el epílogo de cualquier función en decenas de ISA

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

---

# La caché por dentro

*El computador del curso gana una caché. Este capítulo la arma pieza por pieza: cómo parte una dirección en etiqueta, índice y desplazamiento, dónde puede ir cada línea, a quién desaloja, qué hace al escribir y por qué falla. Al final recalcula el tiempo del programa de la lista: sin caché tarda 3.833 ciclos; con ella, 433.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html.

El material de Computación está en proceso de curado: puede tener errores.

## Una línea de caché: etiqueta, índice y desplazamiento

El [capítulo 11](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html) dejó al computador del curso frente al muro de la memoria: cada acceso a la memoria principal cuesta cientos de ciclos, y el programa de la lista hace 38. Este capítulo le pone al procesador una **memoria caché** (*cache memory*): una memoria pequeña y rápida, hecha de **SRAM** (*Static Random-Access Memory*, memoria estática de acceso aleatorio), que guarda copias de las partes de la memoria principal que se usaron hace poco. La idea la propuso Maurice Wilkes en 1965 con el nombre de «memoria esclava» (*slave memory*), y el primer computador comercial con caché fue el IBM System/360 Modelo 85, de 1968.

> **Imagínalo así.** Piensa en el casillero de un edificio con 8 buzones numerados del 0 al 7. Cada carta va al buzón que indica el último dígito del número de su departamento: la del 102 al buzón 2, la del 512 también. Para saber si una carta del buzón 2 es tuya no basta el número del buzón: hay que mirar el resto del número escrito en el sobre. La caché más simple funciona así: una parte de la dirección dice en qué casillero buscar, y otra parte, guardada junto al dato, confirma que es el dato correcto.

La caché no guarda bytes sueltos: guarda **líneas** (*lines*), también llamadas **bloques** (*blocks*), trozos de memoria consecutivos y alineados. El computador del curso usa líneas de 16 bytes, 4 palabras: la línea que empieza en `0x100` guarda `lista[0]` a `lista[3]`. Los procesadores actuales usan líneas de 64 bytes.

La **caché del curso** tiene 8 líneas de 16 bytes, 128 bytes en total. Para saber dónde buscar una dirección de 32 bits, el hardware la parte en tres campos:

- **Desplazamiento** (*offset*): los bits de abajo dicen qué byte de la línea se quiere. Con líneas de 16 bytes son 4 bits.
- **Índice** (*index*): los bits siguientes dicen en qué línea de la caché buscar. Con 8 líneas son 3 bits.
- **Etiqueta** (*tag*): el resto, 25 bits, se guarda junto a la línea y se compara para confirmar que la línea es la buscada.

Cada línea lleva además un **bit de validez** (*valid bit*) que dice si contiene algo: al encender el equipo, la caché está vacía y todos valen 0.

*Diagrama: **La dirección `0x108` en la caché del curso.** Arriba, sus 32 bits partidos en tres campos: etiqueta (25 bits, vale 2), índice (3 bits, vale 0) y desplazamiento (4 bits, vale 8). En el medio, las 8 líneas de la caché, cada una con su bit de validez, su etiqueta y sus 16 bytes de datos. El índice elige la línea 0; su etiqueta guardada, 2, coincide con la de la dirección y la línea es válida: es un acierto. Abajo, el desplazamiento 8 elige la tercera palabra de la línea, `lista[2]`, que vale 1.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-diagrama-1))

Tomemos la tercera lectura de la lista, `lw t0, 0(a0)` con `a0 = 0x108`. En binario, `0x108` termina en `1 0000 1000`: el desplazamiento es `1000` (8), el índice es `000` (0) y la etiqueta, todo lo que queda arriba, vale 2. El hardware va a la línea 0, comprueba que es válida y que su etiqueta es 2, y entrega los 4 bytes que empiezan en el byte 8 de la línea. La comparación se hace con un comparador de 25 bits, en el mismo ciclo.

Fíjate en el costo: para guardar 128 bits de datos, cada línea necesita 25 de etiqueta y 1 de validez, un 20 % más. Con líneas más grandes la proporción baja, y es una de las razones de que las líneas reales sean de 64 bytes.

## Correspondencia directa, asociativa por conjuntos y totalmente asociativa

La caché del curso es de **correspondencia directa** (*direct-mapped*): cada línea de memoria tiene un solo lugar posible, el que dice su índice. Es la más simple y la más rápida, porque compara una sola etiqueta. Pero tiene un defecto: dos líneas con el mismo índice se pisan, aunque el resto de la caché esté vacía.

Las alternativas dan más de un lugar posible:

- **Asociativa por conjuntos** (*set-associative*) de $k$ **vías** (*ways*): las líneas de la caché se agrupan en **conjuntos** (*sets*) de $k$. El índice elige el conjunto, y la línea puede ir en cualquiera de sus $k$ vías. El hardware compara las $k$ etiquetas a la vez, con $k$ comparadores.
- **Totalmente asociativa** (*fully associative*): un solo conjunto con todas las líneas. Cualquier línea puede ir a cualquier lugar; no hay índice, y hay que comparar todas las etiquetas.

La correspondencia directa es el caso de 1 vía, y la totalmente asociativa, el de tantas vías como líneas. Con 8 líneas: 8 conjuntos de 1 vía, 4 de 2, 2 de 4 o 1 de 8. Cada vez que se duplican las vías, el índice pierde un bit y la etiqueta gana uno.

*Diagrama: **Dónde puede ir la línea `0x100` en tres cachés de 8 líneas.** La línea `0x100` es el bloque número 16 de la memoria (256 / 16). En la de correspondencia directa, 16 mod 8 = 0: solo puede ir a la línea 0, y se compara 1 etiqueta. En la asociativa de 2 vías hay 4 conjuntos; 16 mod 4 = 0: puede ir a cualquiera de las 2 vías del conjunto 0, y se comparan 2 etiquetas. En la totalmente asociativa puede ir a cualquiera de las 8, y se comparan 8. Abajo de cada una, cómo se reparten los 32 bits de la dirección.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-diagrama-2))

¿Por qué no hacer todas las cachés totalmente asociativas? Porque cada comparador cuesta área y energía, y elegir entre muchas vías alarga el camino del dato, es decir, el tiempo de acierto. Las L1 de los procesadores de escritorio y de servidor suelen tener de 8 a 12 vías (las de muchos ARM Cortex-A de teléfono, 4); la L1 de datos del i7-6700 tiene 32 KB, 8 vías y líneas de 64 bytes: 512 líneas en 64 conjuntos, con 6 bits de índice y 6 de desplazamiento.

El acceso completo, acierto o fallo, sigue siempre los mismos pasos. Es el proceso que ejecuta la caché del curso en cada `lw` y en cada búsqueda de instrucción.

*Diagrama: **Una lectura en la caché, de punta a punta.** Tres participantes: el procesador, la caché y la memoria principal. ① El procesador pide la dirección `0x108`. ② La caché usa el índice para elegir el conjunto y compara las etiquetas. Si coincide una válida, ③ entrega el dato en el mismo ciclo: acierto, 1 ciclo. Si no, ④ elige una víctima en el conjunto y, si estaba modificada, la escribe en memoria; ⑤ pide la línea completa, `0x100` a `0x10F`; ⑥ la memoria la entrega después de unos 100 ciclos; ⑦ la caché la guarda con su etiqueta y entrega el dato. A la derecha, el costo de cada camino.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-diagrama-3))

Mientras dura el fallo, el procesador del curso, que ejecuta en orden, se detiene: la segmentación (*pipeline*) del [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html) congela sus etapas hasta que llega el dato. Es una burbuja más, mucho más larga que las de los riesgos de datos.

> **Laboratorio interactivo: Simulador de caché: elige tamaño, asociatividad y tamaño de línea, ejecuta un patrón de accesos y mira aciertos y fallos**
>
> Elige la caché y un patrón de accesos y avanza acceso por acceso: arriba ves cómo se parte cada dirección; en la grilla, cada conjunto con sus vías y la etiqueta que guarda, en verde si acertó y en rosa si falló. Prueba «los datos del programa de la lista» con la caché del curso (128 bytes, líneas de 16, directa): 2 fallos en 5 lecturas. Cambia a líneas de 4 bytes: la localidad espacial desaparece y fallan las 5. Después prueba «un bucle que no cabe» con LRU y con reemplazo aleatorio.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-lab-1

## Políticas de reemplazo: LRU, aleatoria y sus aproximaciones

En una caché de correspondencia directa no hay nada que decidir: la línea nueva reemplaza a la que esté en su lugar. Con varias vías, en cambio, un fallo en un conjunto lleno obliga a elegir una **víctima** (*victim*). La regla que la elige es la **política de reemplazo** (*replacement policy*).

- **LRU** (*Least Recently Used*, la usada hace más tiempo): desaloja la línea que lleva más tiempo sin usarse. Apuesta a la localidad temporal: lo que no se usó hace rato probablemente no se usará pronto.
- **FIFO** (*First In, First Out*, primera en entrar, primera en salir): desaloja la que entró primero, aunque se haya usado hace un instante.
- **Aleatoria** (*random*): elige al azar. Parece ingenua, pero es barata y no tiene casos patológicos.

El reemplazo ideal sería desalojar la línea que se volverá a usar más tarde. László Bélády la describió en 1966; se la llama MIN u óptima, porque ninguna otra falla menos, pero exige conocer el futuro. Sirve de vara para medir las demás.

LRU exacto es caro: hay que llevar el orden completo de uso de las $k$ vías de cada conjunto y actualizarlo en cada acceso, también en los aciertos. Con 2 vías basta un bit por conjunto; con 8 vías hay 8! = 40.320 órdenes posibles, que necesitan 16 bits. Por eso las cachés de muchas vías usan aproximaciones, como el **pseudo-LRU de árbol** (*tree pseudo-LRU*): un árbol binario de $k - 1$ bits (7 para 8 vías) en el que cada bit apunta a la mitad usada menos recientemente. No siempre elige la víctima exacta de LRU, pero casi nunca elige una mala.

La diferencia entre políticas suele ser pequeña frente a la de tamaño y asociatividad, salvo en un caso que el laboratorio deja ver: un bucle que recorre un poco más datos de los que caben. LRU desaloja siempre justo la línea que se va a necesitar a continuación y falla en todos los accesos; la aleatoria acierta a veces.

## Escritura inmediata y escritura diferida

Leer no cambia nada, pero escribir sí: si `sw` modifica un dato que está en la caché, la copia de la memoria principal queda vieja. Hay dos maneras de resolverlo.

- **Escritura inmediata** (*write-through*): cada escritura va a la caché y también a la memoria. La memoria siempre está al día, pero cada `sw` paga el viaje a la memoria. Para no detener al procesador, las escrituras esperan en un **búfer de escritura** (*write buffer*) mientras el procesador sigue.
- **Escritura diferida** (*write-back*): la escritura va solo a la caché, y la línea se marca con un **bit de sucio** (*dirty bit*). La memoria se actualiza una sola vez, cuando la línea sucia sale de la caché como víctima.

Para verlo, toma una variante del programa de la lista que guarda el total parcial en memoria en cada vuelta, con `sw a2, 0(a3)` después del `add`: 5 escrituras a la misma palabra.

*Diagrama: **Cinco escrituras a la misma dirección, con cada política.** La variante del programa guarda el total parcial (3, 10, 11, 20 y 25) en la misma palabra. A la izquierda, con escritura inmediata: cada `sw` actualiza la caché y envía la escritura a la memoria, 5 viajes. A la derecha, con escritura diferida: los 5 `sw` cambian solo la caché y encienden el bit de sucio; la memoria recibe un solo viaje, con el 25, cuando la línea sale de la caché.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-diagrama-4))

Con escritura inmediata, la memoria recibe 5 escrituras; con escritura diferida, 1. Esa diferencia, multiplicada por los millones de escrituras de un programa real, es la razón de que las cachés actuales, como las tres del i7-6700 (la práctica de esta sección te deja ver las de tu equipo), usen escritura diferida. El precio es la complejidad: la memoria principal ya no es confiable mientras haya líneas sucias, y eso complica la entrada y salida y los varios núcleos.

Queda una decisión: ¿qué pasa si se escribe una dirección que no está en la caché? Con **asignación en escritura** (*write-allocate*), se trae la línea y se escribe en la caché; sin ella (*no-write-allocate*), la escritura va directo a la memoria. Lo usual es combinar la escritura diferida con la asignación en escritura, y la inmediata sin asignación.

### Práctica (en la terminal): Mira la asociatividad y la política de escritura de tu caché

Ya sabes qué son las vías y las dos políticas de escritura. Ahora vas a consultar, sin cambiar nada, cuántas vías tiene cada caché de tu procesador y cómo escribe.

```
# Windows (PowerShell)
Get-CimInstance Win32_CacheMemory | Select-Object Purpose, InstalledSize, Associativity, WritePolicy

# macOS
sysctl hw.cachelinesize hw.l1dcachesize hw.l2cachesize

# Linux
lscpu --caches
getconf LEVEL1_DCACHE_LINESIZE
```

1. En Windows, `Associativity` es un código: 3 es correspondencia directa, 4 son 2 vías, 5 son 4 vías, 7 son 8 vías, 8 son 16 vías y 6 es totalmente asociativa. `WritePolicy` 3 es escritura diferida y 4, inmediata.
2. En Linux, la columna `WAYS` da las vías y `PHY-LINE`, el tamaño de línea en bytes.
3. En macOS, `hw.cachelinesize` da el tamaño de línea. macOS no informa las vías con `sysctl`.

**Qué observar:** en un Core i7-6700, la L1 tiene 8 vías (código 7), la L2 4 vías (5) y la L3 16 vías (8), y las tres usan escritura diferida (3). En Windows, `InstalledSize` es el total del chip, sumado entre todos los núcleos: en ese i7 da 128 KB para la L1 de instrucciones y 128 para la de datos (4 núcleos de 32 KB), 1.024 para la L2 (4 de 256) y 8.192 para la L3, que es una sola compartida. En Linux y macOS la línea mide 64 bytes en casi todos los procesadores actuales (en los Apple M1 y siguientes, 128). Ninguna caché real de este tamaño es de correspondencia directa.

## Las tres C de los fallos: obligatorios, de capacidad y de conflicto

Para reducir los fallos conviene saber por qué ocurren. Mark Hill los clasificó en 1987 en tres tipos, las **tres C** (*three Cs*):

- **Obligatorios** (*compulsory*): el primer acceso a una línea siempre falla, porque nunca estuvo en la caché. Los reduce una línea más grande, que trae más vecinos en cada fallo.
- **De capacidad** (*capacity*): el programa usa más datos de los que caben, y una línea se desaloja antes de volver a usarse. Los reduce una caché más grande.
- **De conflicto** (*conflict*): la caché tenía lugar, pero varias líneas compiten por el mismo conjunto. Los reduce más asociatividad.

La regla para clasificar un fallo es concreta: si es el primer acceso a la línea, es obligatorio; si no, se pregunta qué habría pasado en una caché totalmente asociativa del mismo tamaño con LRU. Si allí también falla, es de capacidad; si allí acierta, es de conflicto.

Un caso del programa de la lista lo muestra. Supón que el computador del curso tuviera una sola caché de 128 bytes, **unificada** (*unified*) para instrucciones y datos, en lugar de dos. El código vive en las líneas `0x00` y `0x10`, de índices 0 y 1; la lista, en `0x100` y `0x110`, que también tienen índices 0 y 1. Cada `lw` desaloja el bucle, y la siguiente instrucción desaloja el dato.

*Diagrama: **Los fallos del programa de la lista en una caché unificada de 128 bytes.** Cada barra apila los fallos obligatorios (gris), de capacidad (naranja) y de conflicto (rosa). Con la lista de 5 elementos, la caché de correspondencia directa falla 12 veces: 4 obligatorios y 8 de conflicto, porque el código y la lista caen en los mismos índices. Con 2 vías, 4 vías o totalmente asociativa, quedan los 4 obligatorios. Con 100 elementos: 76 fallos en la directa (27 obligatorios y 49 de conflicto) y 27 con 2 vías.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-diagrama-5))

Con 2 vías, el conjunto 0 guarda a la vez la línea de código y la de datos, y los 8 fallos de conflicto desaparecen. Por eso las L1 reales son de varias vías y vienen separadas en instrucciones y datos: la separación, además, deja que la etapa de búsqueda de instrucción (IF) y la de acceso a memoria (MEM) de la segmentación lean a la vez, sin el riesgo estructural del [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html).

> **Laboratorio interactivo: Clasifica fallos: el mismo programa con caché directa y asociativa, y cuántos fallos de conflicto desaparecen**
>
> Elige un programa y el tamaño de la caché. Las barras muestran los fallos de la caché directa, de 2 y 4 vías y totalmente asociativa, separados en las tres C. Mira qué tipo de fallo baja al subir la asociatividad y cuál baja solo al agrandar la caché.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-lab-2

Hay una cuarta C que aparece con varios núcleos: los fallos de **coherencia** (*coherence misses*), que se ven al final del capítulo.

## Tiempo medio de acceso y cachés de varios niveles

Una caché se juzga por tres números: el **tiempo de acierto** (*hit time*), la **tasa de fallos** (*miss rate*), la fracción de accesos que fallan, y la **penalización por fallo** (*miss penalty*), lo que cuesta ir a buscar la línea al nivel de abajo. Se combinan en el **tiempo medio de acceso a memoria** (*average memory access time*, AMAT):

$$
\text{AMAT} = t_{\text{acierto}} + \text{tasa de fallos} \times \text{penalización}
$$

Con las latencias de referencia del [capítulo 11](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html) (L1 de 4 ciclos y memoria principal de **DRAM**, *Dynamic Random-Access Memory* o memoria dinámica, de 246) y una L1 que falla el 5 % de las veces, el AMAT es $4 + 0{,}05 \times 246 = 16{,}3$ ciclos: la memoria lenta cuadruplica el tiempo medio aunque la L1 acierte el 95 %.

La solución es poner más niveles. La penalización de la L1 ya no es la DRAM sino el AMAT de la L2, y así hacia abajo:

$$
\text{AMAT} = t_1 + m_1\,\big(t_2 + m_2\,(t_3 + m_3\, t_{\text{mem}})\big)
$$

donde $m_2$ y $m_3$ son **tasas de fallos locales** (*local miss rates*): de los accesos que llegan a ese nivel, cuántos fallan. Con L2 de 12 ciclos y L3 de 42, y tasas locales de ejemplo de 40 % en la L2 y 30 % en la L3, el AMAT baja a $4 + 0{,}05\,(12 + 0{,}4\,(42 + 0{,}3 \times 246)) = 6{,}9$ ciclos. Solo el 0,6 % de los accesos llega a la DRAM. Las tasas locales de la L2 y la L3 parecen altas porque solo les llegan los accesos difíciles, los que ya fallaron arriba.

Ahora el computador del curso. El modelo es este:

- El procesador ejecuta una instrucción por ciclo si la memoria responde a tiempo: el programa de la lista tarda 33 ciclos de base. Los ciclos de llenado y las burbujas del [capítulo 9](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html) no cambian con la caché, así que se dejan aparte.
- La memoria principal cuesta **100 ciclos** extra por acceso, la cifra redonda que usan Patterson y Hennessy en sus ejemplos, del mismo orden que la DRAM de la tabla del capítulo 11.
- La caché del curso son **dos cachés de 128 bytes**, una de instrucciones y otra de datos, de correspondencia directa con líneas de 16 bytes. Un acierto no agrega ciclos; un fallo agrega 100.

Sin caché, cada uno de los 38 accesos paga los 100 ciclos: $33 + 38 \times 100 = 3.833$ ciclos. Con caché, solo fallan los primeros accesos a cada línea: 2 de instrucciones (`0x00` y `0x10`) y 2 de datos (`0x100` y `0x110`). Son $33 + 4 \times 100 = 433$ ciclos, **8,85 veces menos**. La caché de instrucciones acierta el 93,9 % y la de datos, el 60 %.

*Diagrama: **El tiempo del programa de la lista, con y sin caché.** Arriba, con 5 elementos: la memoria ideal de un ciclo de los capítulos 8 a 10 daría 33 ciclos; sin caché, 3.833; con la caché del curso (líneas de 16 bytes), 433, y con líneas de 64 bytes, 233. Abajo, con 1.000 elementos: 706.303 ciclos sin caché, 31.203 con líneas de 16 bytes y 12.403 con líneas de 64. La parte morada de cada barra son los 33 o 6.003 ciclos de ejecución; la naranja, la espera a la memoria.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-diagrama-6))

Con una lista de 1.000 elementos el programa ejecuta 6.003 instrucciones y la ganancia crece: 706.303 ciclos sin caché frente a 31.203 con ella, 22,6 veces menos. El código cabe entero en la caché y, después de los 2 primeros fallos, nunca vuelve a fallar; la lista falla una vez cada 4 elementos, uno por línea de 16 bytes. Con líneas de 64 bytes falla una vez cada 16: 12.403 ciclos, 57 veces menos que sin caché.

> **Laboratorio interactivo: El computador del curso gana una caché: mira cuánto baja el tiempo del programa de la lista**
>
> Activa y desactiva la caché, mueve el largo de la lista, el tamaño de línea y la penalización de la memoria, y mira las dos barras: ciclos de ejecución y ciclos de espera. La tira de abajo muestra cada acceso del programa, en verde si acertó y en rosa si falló.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-lab-3

## Escribir código que respeta la caché

La caché es transparente: un programa correcto lo es con o sin ella. Pero no es indiferente: el mismo programa puede tardar varias veces más según cómo recorra la memoria. Algunas reglas salen directo de lo visto:

- **Recorre la memoria en el orden en que está guardada.** Una matriz en C o en NumPy se guarda por filas: recorrerla por filas usa cada línea entera; por columnas, usa un número de cada línea y salta. Fortran, MATLAB y R guardan por columnas, al revés.
- **Junta lo que se usa junto.** Si un bucle lee solo el precio de un millón de productos, un arreglo de precios (estructura de arreglos, *structure of arrays*) aprovecha cada línea; un arreglo de registros con veinte campos (arreglo de estructuras, *array of structures*) trae diecinueve campos que no se usan.
- **Reusa mientras está cerca.** Si un dato se usa varias veces, conviene hacerlo seguido, antes de que se desaloje. La técnica general, partir el cálculo en **bloques** (*tiling*) que quepan en la caché, se estudia en [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html).
- **Cuidado con los saltos potencia de dos.** En una L1 como la del i7-6700 (64 conjuntos de líneas de 64 bytes), un recorrido con un paso de 4.096 bytes cae siempre en el mismo conjunto y provoca fallos de conflicto aunque la caché esté casi vacía.

El curso Algoritmos muestra en su [capítulo 1](https://aaramirez.github.io/algoritmos/01-que-es-un-algoritmo.html) por qué el modelo de costo de los algoritmos no ve nada de esto: cuenta operaciones, no dónde están los datos.

### Práctica (en la terminal): Recorre una matriz por filas y por columnas

Vas a sumar los mismos 16 millones de números de una matriz de NumPy de dos maneras. Las dos hacen las mismas sumas; solo cambia el orden en que leen la memoria. Necesitas Python 3 y unos 200 MB de memoria libre.

```
# Windows (PowerShell)
mkdir $HOME\arquitectura
cd $HOME\arquitectura
python -m venv .venv
.venv\Scripts\activate
pip install numpy

# macOS y Linux
mkdir -p ~/arquitectura
cd ~/arquitectura
python3 -m venv .venv
source .venv/bin/activate
pip install numpy
```

1. Guarda este programa como `filas.py`:

```
"""Recorrer una matriz por filas y por columnas: mismas sumas, distinta caché.

La matriz se guarda por filas (orden de C, el de NumPy): cada fila ocupa posiciones seguidas.
Uso: python filas.py
"""
import time
import numpy as np

n = 4000
a = np.ones((n, n))                       # 4000 x 4000 números de 8 bytes = 128 MB, guardados por filas

def medir(recorrido):
    mejor = float("inf")
    for _ in range(3):
        t0 = time.perf_counter()
        recorrido()
        mejor = min(mejor, time.perf_counter() - t0)
    return mejor

por_filas = medir(lambda: sum(a[i, :].sum() for i in range(n)))        # 8 bytes de salto entre vecinos
por_columnas = medir(lambda: sum(a[:, j].sum() for j in range(n)))     # 32.000 bytes de salto
print(f"Por filas:    {por_filas * 1000:7.1f} ms")
print(f"Por columnas: {por_columnas * 1000:7.1f} ms")
print(f"Las columnas tardan {por_columnas / por_filas:.1f} veces más")
```

2. Córrelo:

```
# Windows (PowerShell)
python filas.py

# macOS y Linux
python3 filas.py
```

**Qué observar:** recorrer por columnas tarda varias veces más que por filas; en un Core i7-6700 fueron 24,5 ms contra 165,2 ms, 6,7 veces. Por filas, cada línea de 64 bytes trae 8 números que se usan seguidos. Por columnas, dos números vecinos están a 32.000 bytes: cada lectura trae una línea entera para usar 8 bytes, y cuando la columna siguiente vuelve por esas líneas, ya fueron desalojadas. El número exacto depende de tu procesador, pero la diferencia aparece en todos.

## Varios núcleos con su propia caché: el problema de la coherencia (MESI está en Computación paralela y GPU)

Un procesador actual tiene varios núcleos, y cada uno tiene su propia L1 y su L2. Si dos núcleos leen la misma dirección, cada uno guarda una copia en su caché. Mientras solo lean, no hay problema. Pero si uno escribe, con escritura diferida, su copia cambia y la del otro no: el segundo núcleo sigue leyendo un valor viejo. Es el problema de la **coherencia de caché** (*cache coherence*).

*Diagrama: **El problema de la coherencia, paso a paso.** Tres participantes: el núcleo 0 con su caché, la memoria principal, donde la variable `total` vale 0, y el núcleo 1 con su caché. Se lee de arriba abajo. ① Los dos leen `total` y guardan una copia con 0. ② El núcleo 0 escribe 25: su copia cambia y queda sucia, pero la memoria sigue en 0. ③ El núcleo 1 lee `total` y acierta en su caché con el valor viejo, 0. Debajo de la línea punteada, la solución por espionaje: ④ antes de escribir, el núcleo 0 avisa por el bus que invalida `total`; ⑤ el núcleo 1 marca su copia como inválida; ⑥ el núcleo 0 escribe 25; ⑦ cuando el núcleo 1 vuelve a leer, falla, un fallo de coherencia, y recibe el 25. A la derecha, la fase de cada tramo. Al pie, la otra manera: un directorio.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html#12-diagrama-7))

La solución es que el hardware mantenga un invariante: en cada momento, una línea puede tener **muchos lectores o un solo escritor**. Antes de escribir, un núcleo avisa a los demás para que invaliden sus copias. Hay dos maneras de enterarse: el **espionaje** (*snooping*), en que cada caché escucha los pedidos de las demás en un bus compartido, y el **directorio** (*directory*), una tabla que lleva qué núcleos tienen cada línea y les avisa solo a ellos. Los protocolos que lo implementan, como **MESI** (por los cuatro estados de una línea: *Modified*, *Exclusive*, *Shared* e *Invalid*), y sus efectos en los programas paralelos, como la **falsa compartición** (*false sharing*), son tema de [Computación paralela y GPU](https://aaramirez.github.io/computacion-paralela/temario.html).

El paso ⑦ del diagrama es la cuarta C anunciada en la sección de los fallos: un **fallo de coherencia** (*coherence miss*). La línea estaba en la caché del núcleo 1 y había lugar, pero otro núcleo la invalidó al escribir. Ni una caché más grande ni más vías lo evitan; solo compartir menos datos entre núcleos.

> **En la práctica.** **Las cachés en un equipo actual.** En el Core i7-6700, el procesador de referencia del curso, cada uno de los 4 núcleos tiene una L1 de instrucciones y una de datos de 32 KB con 8 vías, y una L2 unificada de 256 KB con 4 vías; los 4 comparten una L3 de 8 MB con 16 vías. Todas usan líneas de 64 bytes y escritura diferida. El hardware agrega piezas que este capítulo no dibujó: **precargadores** (*prefetchers*) que detectan recorridos regulares y piden líneas por adelantado, varios fallos pendientes a la vez para que el procesador fuera de orden siga trabajando, y la **TLB** (*Translation Lookaside Buffer*, búfer de traducciones), una caché de traducciones de direcciones que se ve en el [capítulo 13](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html). Las mismas ideas aparecen fuera del procesador: la caché de páginas del sistema operativo, la caché del navegador y las redes de distribución de contenido (*Content Delivery Network*, CDN) guardan copias cerca de quien las usa, con etiquetas, reemplazo LRU y el mismo problema de mantener las copias al día.

## La idea clave

Una caché guarda **líneas** de memoria y parte cada dirección en **etiqueta, índice y desplazamiento**. Con **correspondencia directa** cada línea tiene un solo lugar; con **asociatividad por conjuntos** tiene $k$ y se compara en paralelo; la **política de reemplazo** (LRU o sus aproximaciones) elige la víctima, y la **escritura diferida** ahorra viajes a la memoria con un bit de sucio. Los fallos son **obligatorios, de capacidad o de conflicto**, y cada tipo se combate con algo distinto: líneas más grandes, cachés más grandes, más vías. El **tiempo medio de acceso** resume todo, y varios niveles lo llevan cerca del de la L1. El computador del curso lo comprueba: el programa de la lista baja de 3.833 ciclos sin caché a 433 con ella, porque recorre la memoria en orden y la caché acierta casi siempre.

## Pruébate

### Pruébate

- **En la caché del curso (8 líneas de 16 bytes, directa), ¿en qué línea cae la dirección `0x0C` y con qué etiqueta? ¿Y `0x10C`?**
  Respuesta: `0x0C` tiene desplazamiento 12, índice 0 y etiqueta 0; `0x10C`, desplazamiento 12, índice 0 y etiqueta 2. Caen en la misma línea con distinta etiqueta: en una caché unificada se desalojarían una a otra.
- **Una caché de 32 KB con líneas de 64 bytes y 8 vías, ¿cuántos conjuntos tiene y cuántos bits de índice usa?**
  Respuesta: 32.768 / 64 = 512 líneas; 512 / 8 = 64 conjuntos, que necesitan 6 bits de índice. El desplazamiento usa otros 6.
- **¿Por qué la escritura diferida necesita un bit de sucio y la inmediata no?**
  Respuesta: Porque con escritura diferida la memoria queda desactualizada mientras la línea modificada está en la caché, y al desalojarla hay que saber si hay que escribirla. Con escritura inmediata la memoria siempre está al día y la víctima se descarta sin más.
- **Un fallo que desaparece al pasar de correspondencia directa a totalmente asociativa con el mismo tamaño, ¿de qué tipo era?**
  Respuesta: De conflicto: había lugar en la caché, pero la línea competía por el mismo conjunto con otra.
- **Con una L1 de 4 ciclos que falla el 10 % y una memoria de 246 ciclos, ¿cuál es el AMAT? ¿Y si se agrega una L2 de 12 ciclos con tasa local de fallos del 25 %?**
  Respuesta: Sin L2: 4 + 0,1 × 246 = 28,6 ciclos. Con L2: 4 + 0,1 × (12 + 0,25 × 246) = 4 + 0,1 × 73,5 = 11,35 ciclos.
- **En el modelo del capítulo, ¿cuántos ciclos tarda el programa de la lista con caché si la penalización sube de 100 a 200 ciclos?**
  Respuesta: 33 + 4 × 200 = 833 ciclos; sin caché serían 33 + 38 × 200 = 7.633. La ventaja de la caché crece cuanto más lenta es la memoria.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una caché «virtualmente indexada y físicamente etiquetada» y por qué muchas L1 tienen exactamente 64 conjuntos de líneas de 64 bytes?
   Pista: busca «VIPT cache page size index bits».
2. ¿Qué es una caché de víctimas (*victim cache*) y qué tipo de fallo ataca?
   Pista: busca «Jouppi 1990 victim cache».
3. ¿Qué diferencia hay entre una L3 inclusiva y una no inclusiva o exclusiva?
4. ¿Qué es la falsa compartición (*false sharing*) y por qué puede hacer más lento un programa con más hilos?
5. ¿Cómo aprovechó el ataque Spectre los tiempos de acierto y fallo de la caché para leer datos ajenos?
   Pista: busca «Flush+Reload cache side channel».

## Para saber más

### Para saber más

- [What Every Programmer Should Know About Memory](https://akkadia.org/drepper/cpumemory.pdf) · Ulrich Drepper explica las cachés de un procesador real y cómo escribir código para ellas, en inglés
- [CPU cache, en Wikipedia](https://en.wikipedia.org/wiki/CPU_cache) · historia, organizaciones y políticas, con referencias a los artículos originales, en inglés
- [Win32_CacheMemory](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-cachememory) · la documentación de la consulta de la práctica, con los códigos de asociatividad y escritura, en inglés
- [lscpu](https://man7.org/linux/man-pages/man1/lscpu.1.html) · el manual del comando que describe las cachés en Linux, en inglés

---

# Entrada y salida, interrupciones y privilegios

*Hasta aquí el computador del curso solo sumaba su lista. Ahora gana un teclado, y con él aparecen tres preguntas que el hardware tiene que responder antes de que exista un sistema operativo: cómo habla el procesador con un dispositivo, cómo se entera de que pasó algo sin quedarse mirando y cómo impide que un programa toque lo que no le toca. Las respuestas son la E/S mapeada en memoria, las interrupciones y los modos de privilegio de RISC-V.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html.

El material de Computación está en proceso de curado: puede tener errores.

## Buses y registros de dispositivo: del bus compartido a PCIe y USB, y la E/S mapeada en memoria

Hasta el capítulo 12, el computador del curso vivía encerrado: leía su programa y su lista, sumaba y se detenía en el `ebreak`. Ahora gana su primer dispositivo, un teclado.

> **Imagínalo así.** Imagina la recepción de un edificio de oficinas con una pared de casilleros numerados. Cada empresa del edificio tiene dos o tres casilleros: en uno deja un papel que dice «tengo correspondencia» o «estoy ocupada», en otro deja la correspondencia misma, y en un tercero recibe instrucciones. La recepcionista no entra a las oficinas: lee y escribe casilleros. El procesador trabaja igual con sus dispositivos: no sabe cómo funciona por dentro un disco o una tarjeta de red, solo lee y escribe unos pocos registros con dirección conocida.

Cada dispositivo tiene un **controlador de dispositivo** (*device controller*), un circuito propio que se encarga de los detalles físicos (la matriz de teclas, el motor de un disco, la señal de un cable de red) y que le presenta al procesador unos pocos **registros de dispositivo** (*device registers*). Casi siempre hay tres clases:

- un registro de **estado** (*status*), que dice si el dispositivo está listo, ocupado o tuvo un error;
- un registro de **control** (*control*), donde el procesador escribe órdenes, como «empieza» o «avísame cuando termines»;
- un registro de **datos** (*data*), por donde pasa el byte o la palabra que se lee o se escribe.

No confundas el controlador, que es hardware, con el **manejador de dispositivo** (*device driver*, o simplemente *driver*), que es el programa del sistema operativo que sabe usar esos registros. Este capítulo trata lo primero; lo segundo está en [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

### El bus: el pasillo por donde viajan los datos

Un **bus** (*bus*) es el conjunto de cables y reglas por los que se comunican el procesador, la memoria y los controladores. Los primeros computadores personales (PC, *personal computers*) usaban un **bus compartido** (*shared bus*), cables paralelos a los que se conectaban todos, con un árbitro que decidía quién hablaba. El bus PCI (*Peripheral Component Interconnect*, interconexión de componentes periféricos), de 1992, repartía así unos 133 MB/s entre todas las tarjetas.

A frecuencias altas, los bits de los distintos cables de un bus paralelo llegan desfasados. Por eso los buses de hoy son **seriales y punto a punto**. **PCIe** (*PCI Express*), de comienzos de los 2000, une cada dispositivo con el procesador por uno o varios **carriles** (*lanes*): 16 para una tarjeta gráfica (x16), 4 para un disco NVMe (x4; *NVM Express*, el protocolo de los discos de estado sólido). Cada generación ha duplicado, más o menos, la velocidad por carril. **USB** (*Universal Serial Bus*, bus serial universal), de 1996, conecta lo que se enchufa por fuera, en árbol, a un **controlador anfitrión** (*host controller*) que a su vez es un dispositivo PCIe.

### E/S mapeada en memoria

¿Cómo lee el procesador un registro de dispositivo? Hay dos maneras. La arquitectura x86 tiene un espacio de direcciones aparte para la entrada y salida, con instrucciones propias (`in` y `out`): es la **E/S por puertos** (*port-mapped I/O*). RISC-V, ARM y casi todos los diseños nuevos usan la **E/S mapeada en memoria** (*memory-mapped I/O*, MMIO): los registros de dispositivo tienen direcciones dentro del mismo espacio que la memoria, y se leen y escriben con las instrucciones de siempre, `lw` y `sw`. El circuito que decodifica las direcciones decide si una dirección va a la RAM (*Random Access Memory*, memoria de acceso aleatorio) o a un dispositivo.

En el computador del curso, el código empieza en 0x00 y la lista está desde 0x100, como en el mapa del [capítulo 7](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html). El teclado ocupa dos registros de 32 bits en la dirección **0x1000_0000**:

| Dirección | Registro | Qué contiene |
|---|---|---|
| 0x1000_0000 | ESTADO | bit 0 = LISTO (hay una tecla esperando); bit 1 = AVISA (el teclado interrumpe cuando llega una tecla) |
| 0x1000_0004 | DATO | el código ASCII (*American Standard Code for Information Interchange*) de la última tecla; leerlo apaga LISTO |

Leer el teclado es un `lw` a 0x1000_0004, igual que leer `lista[0]`, con una diferencia: esa dirección **no pasa por la caché** del capítulo 12. Si la caché guardara una copia de DATO, el procesador leería siempre la tecla vieja.

*Diagrama: **El computador del curso conectado al mundo.** A la izquierda, el procesador con su caché y la memoria principal, unidos al complejo raíz de PCIe, del que salen carriles hacia una tarjeta gráfica (x16), un disco NVMe (x4) y el controlador USB (x1), que a su vez atiende al teclado y al ratón. A la derecha, el mapa de memoria del computador del curso: el código desde 0x00, la lista desde 0x100, el manejador de interrupciones en 0x200, el búfer del teclado en 0x300 y, muy arriba, los dos registros del teclado en 0x1000_0000 y 0x1000_0004, en una región que no pasa por la caché.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-diagrama-1))

### Práctica (en la terminal): Mira los dispositivos que cuelgan de los buses de tu equipo

Vas a listar los controladores conectados a PCIe y a USB. Son comandos de solo lectura; en macOS tardan unos segundos.

```
# Windows (PowerShell)
Get-PnpDevice -PresentOnly
Get-PnpDevice -PresentOnly | Group-Object Class | Sort-Object Count -Descending

# macOS
system_profiler SPPCIDataType SPUSBDataType
system_profiler SPUSBHostDataType

# Linux
lspci
lsusb
```

1. Cuenta cuántos dispositivos aparecen. En macOS 15 la lista USB suele salir vacía con `SPUSBDataType`: usa la segunda línea.
2. Busca el controlador USB anfitrión («Concentrador raíz USB» en Windows en español) y, debajo, tu teclado o tu ratón.

**Qué observar:** que hay muchos más controladores de los que ves por fuera: puentes, audio, energía, sensores. En Windows, la clase `System` suele ser la más numerosa. Todos se le presentan al procesador igual, como unos pocos registros en alguna dirección; en Linux, `lspci -v` muestra esas regiones (*Memory at …*).

## Sondeo, interrupciones y DMA vistos desde el hardware (cómo los usa el núcleo está en Sistemas operativos)

Llegó una tecla. ¿Cómo se entera el procesador? Hay tres maneras, y conviene compararlas con algo cotidiano.

> **Imagínalo así.** Pediste una pizza. Puedes asomarte a la ventana cada minuto para ver si llegó el repartidor: no haces otra cosa en toda la tarde. Puedes seguir trabajando y esperar el timbre: cuando suena, dejas lo que estás haciendo, abres y vuelves. O, si pediste el mercado de la semana, puedes dejarle la llave al repartidor para que guarde todo en la despensa y te toque el timbre una sola vez, al final. Son el sondeo, la interrupción y el acceso directo a memoria.

**Sondeo** (*polling*). El procesador lee el registro de estado una y otra vez hasta que el dispositivo está listo. Con el teclado del curso, en ensamblador de RISC-V:

```
        lui   t2, 0x10000        # t2 = 0x1000_0000, la dirección del teclado
espera: lw    t1, 0(t2)          # lee ESTADO
        andi  t1, t1, 1          # se queda con el bit LISTO
        beq   t1, x0, espera     # si no hay tecla, vuelve a mirar
        lw    t1, 4(t2)          # lee DATO: el código de la tecla
```

Es simple, pero mientras gira en `espera` el procesador no suma ninguna lista, y aunque mire solo de vez en cuando, tiene que mirar seguido, haya o no algo que leer.

**Interrupción** (*interrupt*). El dispositivo tiene una línea propia hacia el procesador. Cuando llega una tecla, el controlador la activa. El procesador, que estaba ejecutando otra cosa, termina la instrucción en curso, guarda dónde iba y salta a un **manejador de interrupción** (*interrupt handler*), un trozo de código que lee la tecla y vuelve al programa interrumpido. El costo aparece solo cuando pasa algo, pero cada interrupción cuesta cientos de ciclos entre guardar, atender y volver.

Las líneas no llegan directo al núcleo: pasan por un **controlador de interrupciones** (*interrupt controller*) que las ordena por prioridad y avisa al núcleo que corresponde. En RISC-V se llama **PLIC** (*Platform-Level Interrupt Controller*, controlador de interrupciones de la plataforma). En PCIe ni siquiera hay cables: un dispositivo interrumpe escribiendo un mensaje en una dirección especial, lo que se llama **MSI** (*Message Signaled Interrupts*, interrupciones señaladas por mensaje).

**DMA** (*Direct Memory Access*, acceso directo a memoria). Para un disco o una tarjeta de red, una interrupción por cada palabra sería impagable. Con DMA, el procesador le escribe al controlador un **descriptor** (*descriptor*): «copia 4.096 bytes desde el disco a la dirección tal de la memoria». El controlador se convierte en **maestro del bus** (*bus master*), mueve los datos él solo, palabra por palabra, y al terminar interrumpe una vez. El procesador gasta ciclos en preparar el descriptor y en atender esa interrupción final, y nada en el medio. El bus y la memoria sí trabajan, y a veces el procesador tiene que esperar su turno para usarlos.

El DMA trae dos problemas. Si el controlador escribe un dato que el procesador tiene en su caché, la copia queda vieja y alguien tiene que mantener la coherencia. Y un dispositivo que escribe donde quiere es peligroso, así que los chips modernos ponen una **IOMMU** (*I/O Memory Management Unit*, unidad de gestión de memoria de E/S) que limita dónde escribe cada uno.

*Diagrama: **Tres maneras de recibir 16 bytes del dispositivo.** Tres líneas de tiempo, una por técnica, con el procesador arriba y el bus abajo. Con sondeo, el procesador pasa casi todo el tiempo en el ciclo `espera` (naranja) y solo copia cuando hay dato. Con interrupciones, el procesador ejecuta el programa de la lista (azul) y cada palabra que llega le cuesta una franja del manejador (rosa): cuatro interrupciones para cuatro palabras. Con DMA, el procesador prepara un descriptor al principio, sigue con su programa, el controlador mueve las cuatro palabras por el bus (verde) y una sola interrupción avisa al final.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-diagrama-2))

> **Laboratorio interactivo: Sondeo, interrupción o DMA: mueve la velocidad del dispositivo y mira cuántos ciclos gasta el procesador en cada caso**
>
> Elige un dispositivo o mueve su velocidad, del teclado al disco más rápido, y mira qué fracción de un procesador de 1 GHz se va en atenderlo con cada técnica. Baja la actividad del dispositivo y fíjate cuál de las tres sigue gastando lo mismo. Agranda el bloque de DMA y mira cuándo un disco rápido deja de ahogar al procesador.
>
> Supuestos del laboratorio: procesador de 1 GHz; cada consulta de sondeo cuesta 400 ciclos y se sondea al menos 100 veces por segundo; cada interrupción cuesta 600 ciclos y trae una palabra de 4 bytes; con DMA, preparar el descriptor cuesta 2.000 ciclos y hay una interrupción de 600 ciclos al final de cada bloque.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-lab-2

Las tres conviven: un sensor lento se sondea, un teclado interrumpe, un disco usa DMA, y una tarjeta de red muy cargada se sondea, porque siempre hay algo que leer. Cuál elegir lo decide el núcleo: está en el capítulo de entrada y salida de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

## Excepciones, trampas e interrupciones: el vector, guardar el estado y saltar al manejador

También el propio programa puede provocar el salto: una instrucción que no existe, una lectura en una dirección prohibida o el `ebreak` con que termina el programa de la lista. RISC-V usa tres palabras con significado preciso:

- **Excepción** (*exception*): un evento **síncrono**, causado por la instrucción que se está ejecutando. Si se vuelve a ejecutar la misma instrucción con el mismo estado, vuelve a ocurrir.
- **Interrupción** (*interrupt*): un evento **asíncrono**, que viene de afuera (un dispositivo, un temporizador, otro núcleo) y no tiene que ver con la instrucción en curso.
- **Trampa** (*trap*): el salto mismo, la transferencia de control a un manejador, sea por una excepción o por una interrupción (en x86, *trap* es un tipo de excepción).

### Los registros de control y estado

Para atender una trampa, el procesador tiene unos registros especiales, aparte de los 32 enteros del capítulo 6, llamados **CSR** (*Control and Status Registers*, registros de control y estado) y se leen y escriben con instrucciones propias, como `csrr` (leer) y `csrw` (escribir). Los del modo máquina empiezan con `m`:

- `mtvec` (*trap vector*): la dirección del manejador. En el computador del curso, 0x200.
- `mepc` (*exception program counter*): dónde iba el programa cuando llegó la trampa.
- `mcause`: la causa. El bit más alto dice si es interrupción (1) o excepción (0) y el resto, el código.
- `mtval`: un dato extra, como la dirección que falló o los bits de la instrucción inválida.
- `mstatus`: el estado global, con `MIE` (interrupciones habilitadas), `MPIE` (cómo estaba `MIE` antes) y `MPP` (el modo en que estaba el procesador).
- `mie` y `mip`: qué interrupciones están habilitadas y cuáles pendientes, una por bit.
- `mscratch`: un registro libre para que el manejador guarde algo al entrar.

Algunos códigos de `mcause` que aparecen en este capítulo:

| Código | Tipo | Causa |
|---|---|---|
| 2 | excepción | instrucción ilegal |
| 3 | excepción | punto de ruptura (`ebreak`) |
| 5 y 7 | excepción | lectura o escritura en una dirección prohibida |
| 8, 9 y 11 | excepción | `ecall` desde el modo U, S o M |
| 12, 13 y 15 | excepción | fallo de página al buscar una instrucción, al leer o al escribir |
| 7 | interrupción | temporizador del modo M |
| 11 | interrupción | interrupción externa del modo M (el PLIC, el teclado) |

### Qué hace el hardware, en un solo paso

Cuando el procesador decide tomar una trampa, hace todo esto a la vez, entre una instrucción y la siguiente, sin ejecutar ni una instrucción de software:

1. Guarda en `mepc` la dirección de la instrucción que no llegó a completarse: la que falló, en una excepción, o la siguiente que tocaba, en una interrupción.
2. Escribe la causa en `mcause` y el dato extra en `mtval`.
3. Copia `MIE` en `MPIE` y pone `MIE` en 0: el manejador empieza con las interrupciones apagadas, para que otra no lo interrumpa antes de guardar lo que necesita.
4. Anota en `MPP` el modo en que estaba y pasa al modo máquina.
5. Pone en el contador de programa la dirección de `mtvec`.

Si `mtvec` está en **modo vectorizado** (*vectored*), las interrupciones no saltan todas a la misma dirección: van a la base más cuatro veces la causa. Con la base en 0x200, la interrupción externa (causa 11) salta a 0x200 + 4 × 11 = 0x22C, donde suele haber un salto al manejador específico. Las excepciones siempre van a la base.

El regreso lo hace una sola instrucción, `mret` (*machine return*), que deshace el paso 3 y el 4: vuelve al modo guardado en `MPP`, restaura `MIE` desde `MPIE` y salta a la dirección de `mepc`.

Para el teclado del curso, el manejador más corto posible es este:

```
manejador:                    # 0x200: mtvec apunta aquí
        csrw  mscratch, t1    # guarda t1, el único registro que va a usar
        lui   t1, 0x10000     # t1 = 0x1000_0000, el teclado
        lw    t1, 4(t1)       # lee DATO: la tecla; el teclado apaga LISTO y baja su línea
        sb    t1, 0x300(x0)   # deja la tecla en el búfer, en 0x300
        csrr  t1, mscratch    # recupera t1 tal como estaba
        mret                  # vuelve al programa interrumpido
```

La regla de oro del manejador es **no dejar rastro**: todo registro que toque tiene que quedar como estaba. Este usa solo `t1` y lo guarda en `mscratch`. Y solo sirve para el teclado: el `ebreak` en 0x1C también saltaría a 0x200, leería el teclado y `mret` volvería al mismo `ebreak`. El del curso revisa `mcause` primero, como en el laboratorio de privilegios; uno de verdad, además, guarda decenas de registros en una pila propia.

*Diagrama: **Atender una interrupción, de la tecla al regreso.** Cinco participantes con su línea de vida: el teclado, el PLIC, el núcleo, sus CSR y el manejador en 0x200. ① El teclado guarda la «A» (0x41) en DATO y activa su línea. ② El PLIC marca la interrupción externa como pendiente (`mip.MEIP` = 1). ③ El núcleo termina `add a2, a2, t0` (en 0x0C) y, en un solo paso de hardware, guarda `mepc` = 0x10, `mcause` = 0x8000000B, `MPP` = U y `MIE` = 0. ④ Salta a `mtvec` = 0x200. ⑤ El manejador lee DATO, lo deja en 0x300 y el teclado baja la línea. ⑥ `mret` restaura el modo U y salta a 0x10. A la derecha, las fases: hardware (③ y ④, ningún ciclo de software), manejador (seis instrucciones) y regreso.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-diagrama-3))

En un procesador segmentado o fuera de orden (capítulos 9 y 10) hay varias instrucciones a medio hacer cuando llega la trampa. El hardware garantiza **excepciones precisas** (*precise exceptions*): las anteriores a `mepc` terminaron y las posteriores no dejaron rastro. Para eso vacía la segmentación (*pipeline*), como al fallar una predicción de salto, y por eso una trampa es cara aunque el manejador sea corto.

## Por qué un programa no puede apagar el computador: modo usuario y modo supervisor, anillos de x86 y niveles de excepción de ARM y RISC-V

Si cualquier programa pudiera escribir `mtvec`, se quedaría con todas las interrupciones; si pudiera escribir en los registros del disco, borraría los archivos de los demás.

> **Imagínalo así.** En un hotel, la tarjeta del huésped abre su habitación, el ascensor y el gimnasio. La del personal de limpieza abre todas las habitaciones de un piso. La de la gerencia abre también la caja fuerte y el cuarto de máquinas. Nadie puede fabricarse una tarjeta más poderosa: las entrega la recepción. Los modos de privilegio son esas tarjetas, y el hardware revisa la tarjeta en cada instrucción.

RISC-V define tres **modos de privilegio** (*privilege modes*), numerados de menos a más poder:

- **Modo U** (*User*, usuario), nivel 0: el de las aplicaciones. Puede usar los registros enteros, la memoria que se le permitió y poco más.
- **Modo S** (*Supervisor*, supervisor), nivel 1: el del núcleo de un sistema operativo como Linux. Tiene sus propios CSR (`stvec`, `sepc`, `scause`, `satp`…) y su instrucción de regreso, `sret`.
- **Modo M** (*Machine*, máquina), nivel 3: el único obligatorio, con acceso a todo. Es el del **firmware** (*firmware*), el programa grabado en la placa que corre al encender. Un microcontrolador sencillo puede tener solo M, o M y U (los de [Sistemas embebidos e IoT](https://aaramirez.github.io/sistemas-embebidos/temario.html) suelen ser así).

El computador del curso tiene dos: M para el manejador y U para el programa de la lista.

El hardware hace cumplir los modos de tres maneras. Primero, cada CSR lleva su privilegio en la propia dirección: los bits 9 y 8 de los 12 bits de dirección dicen el modo mínimo que puede tocarlo. `mtvec` está en 0x305, con esos bits en 3: solo el modo M. Si el modo U ejecuta `csrw mtvec, t0`, el procesador no la ejecuta: toma una excepción de **instrucción ilegal** (causa 2). Lo mismo pasa con `mret` y `sret` fuera de su modo. Segundo, la **PMP** (*Physical Memory Protection*, protección de memoria física) es un juego de registros del modo M que dice qué rangos de direcciones puede leer, escribir o ejecutar el modo U. En el computador del curso, la PMP deja al programa solo la región de 0x000 a 0x1FF, donde están su código y su lista; leer el manejador o el teclado provoca una excepción de acceso (causas 5 y 7). Alcanza porque el programa de la lista no usa pila ni montículo. En el mapa del [capítulo 7](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html) el montículo empieza en 0x400 y la pila baja desde 0x1000: un programa con pila, como la `suma` recursiva de ese capítulo, necesitaría una segunda región PMP de 0x400 a 0xFFF. Tercero, en un sistema con memoria virtual, la **MMU** (*Memory Management Unit*, unidad de gestión de memoria), que se ve más abajo, marca cada página como de usuario o de supervisor.

*Diagrama: **Tres arquitecturas, la misma idea.** Cada fila es un papel (*firmware* y monitor seguro, hipervisor o *hypervisor*, el programa que reparte la máquina entre varios sistemas operativos, núcleo y aplicaciones), con el más privilegiado arriba, y cada columna una arquitectura. RISC-V: M (*firmware*, OpenSBI), HS (hipervisor, con la extensión H), S (núcleo) y U (aplicaciones). x86-64: el modo raíz que agregaron VT-x y AMD-V para el hipervisor, el anillo 0 para el núcleo, los anillos 1 y 2 casi sin uso y el anillo 3 para las aplicaciones. ARM: los niveles de excepción EL3 (monitor seguro), EL2 (hipervisor), EL1 (núcleo) y EL0 (aplicaciones). Las flechas muestran las dos maneras de subir: una instrucción explícita (`ecall`, `syscall`, `svc`) o una excepción; y la única de bajar: la instrucción de regreso (`mret`/`sret`, `sysret`/`iret`, `eret`).* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-diagrama-4))

En x86 los niveles se llaman **anillos** (*rings*), del 0 al 3, aunque los sistemas operativos usan solo el 0 y el 3. En ARM son los **niveles de excepción** (*exception levels*), de EL0 a EL3. La regla es la misma: **se sube solo por una puerta que controla el nivel de arriba**, una trampa que salta a una dirección que el nivel de arriba eligió, y se baja con una instrucción de regreso.

> **Laboratorio interactivo: Cruce de privilegio: un programa intenta una instrucción prohibida y mira la excepción, el cambio de modo y el regreso**
>
> Elige una instrucción y el modo en que corre, U o M, y ejecútala paso a paso. Mira qué revisa el hardware, si toma una trampa, qué queda en `mcause`, `mepc` y `mtval`, y qué decide el manejador: volver después de la instrucción o terminar el programa. Prueba la misma instrucción en los dos modos.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-lab-3

## La instrucción de llamada al sistema y el regreso (qué hace el núcleo con ella está en Sistemas operativos)

Un programa en modo U no puede leer el teclado ni escribir en la pantalla, pero puede pedírselo a quien sí puede, con una instrucción que provoca una trampa a propósito: en RISC-V, **`ecall`** (*environment call*, llamada al entorno), codificada como 0x00000073. Es la base de toda **llamada al sistema** (*system call*).

La secuencia, desde el hardware, es así:

1. El programa pone el número del servicio y sus argumentos en registros. En Linux sobre RISC-V, el número va en `a7` y los argumentos en `a0` a `a5`; `write` es el 64 y `exit`, el 93.
2. Ejecuta `ecall`. El hardware toma una excepción de causa 8 (*ecall* desde el modo U): `mepc` apunta al propio `ecall`, `MPP` = U, el modo pasa a M (o a S, si el modo M la delegó) y el contador salta a `mtvec`.
3. El manejador lee `mcause`, ve que es una llamada al sistema, mira `a7` y hace el servicio.
4. Antes de volver, **suma 4 a `mepc`**. Si no lo hiciera, `mret` volvería al mismo `ecall` y el programa pediría el servicio para siempre.
5. Deja el resultado en `a0` y ejecuta `mret` (o `sret`): el procesador vuelve al modo U, a la instrucción siguiente.

*Diagrama: **Una llamada al sistema de ida y vuelta.** Tres participantes: el programa en modo U, el hardware del núcleo con sus CSR y el manejador en modo M. ① El programa carga `a7` = 64 (`write`) y los argumentos en `a0` a `a2`. ② Ejecuta `ecall`, en la dirección 0x40. ③ El hardware guarda `mepc` = 0x40 y `mcause` = 8, cambia a modo M y salta a `mtvec`. ④ El manejador hace el servicio. ⑤ Suma 4: `mepc` = 0x44. ⑥ Escribe el resultado en `a0`. ⑦ `mret` vuelve al modo U en 0x44. A la derecha, las fases: el cruce de ida, el servicio y el cruce de vuelta, que cuestan aunque el servicio no haga nada.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-diagrama-5))

En una instrucción ilegal, el manejador puede emularla y saltarla, o terminar el programa: lo decide el software.

Con los tres modos, el modo M **delega** (*delegates*) las trampas del modo U al modo S con los registros `medeleg` y `mideleg`. Y el núcleo, en modo S, usa a su vez `ecall` para pedirle servicios al *firmware* en modo M a través de la **SBI** (*Supervisor Binary Interface*, interfaz binaria del supervisor): la misma puerta, un piso más arriba. En x86-64 las instrucciones son `syscall` y `sysret`; en ARM, `svc` y `eret`. Cómo el núcleo despacha la llamada y por qué cruzar cuesta está en el capítulo «Llamadas al sistema» de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

## La MMU y la TLB: traducir direcciones en hardware (la memoria virtual y las tablas de páginas están en Sistemas operativos)

Si dos programas como el de la lista corrieran a la vez, los dos querrían las direcciones 0x00 y 0x100. La solución es que las direcciones de un programa no sean las de la RAM, sino **direcciones virtuales** (*virtual addresses*) que el hardware traduce, en cada acceso, a **direcciones físicas** (*physical addresses*).

> **Imagínalo así.** En una empresa grande, cada área tiene su propia numeración de oficinas: «la oficina 3» de Ventas y «la oficina 3» de Finanzas son oficinas distintas del edificio. Un directorio en la recepción traduce «Ventas, oficina 3» a «piso 7, puerta 12». Como consultar el directorio grande es lento, la recepcionista tiene una libreta con las traducciones que usó hace poco.

La MMU es el circuito que hace esa traducción. Parte la memoria en **páginas** (*pages*), casi siempre de 4 KiB, y traduce el número de página virtual a un número de página física; los 12 bits de abajo, la posición dentro de la página, pasan sin cambio. La tabla de traducción, la **tabla de páginas** (*page table*), vive en la memoria, y un CSR del modo S, `satp`, dice dónde empieza. En RISC-V de 32 bits, el esquema **Sv32** usa una tabla de dos niveles: los 20 bits de página virtual se parten en dos índices de 10 bits. En x86-64 son cuatro niveles, o cinco.

Si cada `lw` tuviera que leer dos o cuatro entradas de la tabla antes de leer el dato, el programa sería varias veces más lento, con las latencias de la memoria del capítulo 11. Por eso la MMU tiene la **TLB** (*Translation Lookaside Buffer*, búfer de traducción anticipada): una caché pequeña y muy rápida, de unas decenas a unos pocos miles de entradas, que guarda las traducciones usadas hace poco. Funciona como las cachés del capítulo 12, con aciertos y fallos.

- Si la traducción está en la TLB (un **acierto**), el acceso casi no se demora.
- Si no está (un **fallo de TLB**), en RISC-V y en x86 el propio hardware recorre la tabla de páginas en la memoria, el **recorrido de la tabla** (*page table walk*), y guarda la traducción en la TLB.
- Si la tabla dice que la página no está o que el modo actual no tiene permiso, la MMU toma una excepción de **fallo de página** (*page fault*, causas 12, 13 y 15) y el sistema operativo decide qué hacer.

Cada entrada lleva bits de permiso (lectura, escritura, ejecución y «de usuario»), así que la MMU es también una defensa de los modos de privilegio: un programa en modo U no puede ni nombrar la memoria del núcleo.

*Diagrama: **Traducir una dirección virtual en Sv32.** Arriba, una dirección virtual de 32 bits partida en tres campos: índice de primer nivel (10 bits), índice de segundo nivel (10 bits) y desplazamiento (12 bits). El camino rápido: la MMU busca la página en la TLB y, si acierta, arma la dirección física con el número de página física y el mismo desplazamiento. El camino lento, si falla: `satp` apunta a la tabla de primer nivel, el primer índice elige una entrada que apunta a la tabla de segundo nivel, el segundo índice elige la entrada con el número de página física y los permisos. Si un permiso falla o la página no está, sale por la derecha una excepción de fallo de página hacia el sistema operativo.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-diagrama-6))

Cuándo se crea una tabla y qué hacer en un fallo de página lo decide el sistema operativo, en los capítulos de memoria virtual de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html). El hardware pone el traductor, su caché y la excepción.

## Encender el equipo: el vector de reinicio, el firmware y el primer código que corre; la virtualización asistida por hardware, en una línea

Al recibir corriente, la RAM tiene basura y ningún dispositivo está configurado. El procesador sale del reinicio en su modo más privilegiado (M, en RISC-V) y empieza en una dirección fija de fábrica, el **vector de reinicio** (*reset vector*). En x86 es 0xFFFFFFF0, 16 bytes antes del final de los primeros 4 GiB, donde está mapeada una memoria flash. En RISC-V la elige cada fabricante; el emulador QEMU arranca en 0x1000, una memoria de solo lectura (ROM, *Read-Only Memory*) que salta a 0x80000000.

El *firmware* es el primer programa que corre: vive en una memoria flash de la placa, inicializa la RAM, los relojes y los buses, y carga lo que sigue. En los PC fue durante décadas la **BIOS** (*Basic Input/Output System*, sistema básico de entrada y salida) del IBM PC de 1981; hoy es **UEFI** (*Unified Extensible Firmware Interface*, interfaz de firmware extensible unificada). En RISC-V es habitual **OpenSBI**, un *firmware* abierto que se queda en modo M para ofrecer la interfaz SBI.

*Diagrama: **La cadena de arranque de un computador RISC-V.** Cinco etapas de izquierda a derecha, cada una con su modo de privilegio y la flecha que pasa el control a la siguiente. ① Reinicio: el procesador empieza en modo M en el vector de reinicio (0x1000 en QEMU). ② Código de la ROM: unas pocas instrucciones que saltan al *firmware*. ③ *Firmware* OpenSBI, en modo M: configura `mtvec`, la PMP y la delegación, y se queda residente. ④ Cargador de arranque, por ejemplo U-Boot, en modo S: lee el núcleo desde el disco. ⑤ Núcleo del sistema operativo, en modo S: configura `stvec` y `satp`, y lanza el primer programa en modo U. Debajo, la regla: cada etapa baja el privilegio con `mret` o `sret` y ninguna puede volver a subir sin pasar por una trampa.* ([ver el diagrama](https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-diagrama-7))

Cada etapa cede el control **bajando** de privilegio. Si alguien cambia el cargador por uno malicioso, todo lo de arriba queda comprometido: por eso existe el **arranque seguro** (*secure boot*), en el que cada etapa verifica la firma digital de la siguiente.

**Virtualización asistida por hardware, en una línea:** para que un hipervisor corra varios sistemas operativos completos, cada uno convencido de que está en modo supervisor, los procesadores agregaron un nivel más, el del hipervisor (Intel VT-x y AMD-V hacia 2005 y 2006, EL2 en ARM y la extensión H en RISC-V), y cómo se usa está en el capítulo de virtualización de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

## El teclado del computador del curso: una tecla de punta a punta

Con todas las piezas, se puede seguir una tecla de punta a punta. El computador del curso ejecuta el programa de la lista en modo U; el *firmware* dejó `mtvec` = 0x200, habilitó la interrupción externa en `mie` y encendió AVISA en el teclado. Tocas la «A»: el teclado guarda 0x41 en DATO y activa su línea; el PLIC marca pendiente la interrupción (`mip.MEIP` = 1); el núcleo, que está en modo U, la acepta sin mirar `MIE` (las del modo M siempre pueden interrumpir a un modo inferior), termina la instrucción en curso y toma la trampa como en la figura del manejador; el manejador deja 0x41 en 0x300 y `mret` devuelve el control. El programa termina con `a2` = 25, como siempre: no se enteró de nada.

> **Laboratorio interactivo: Una tecla en cámara lenta: del dispositivo a la interrupción, al manejador y de vuelta al programa**
>
> Elige una tecla y en qué instrucción del programa de la lista la tocas, y avanza paso a paso. Mira cómo se encienden el teclado, el PLIC, el núcleo y el manejador, y cómo cambian `mepc`, `mcause`, `mstatus` y el modo. Apaga la interrupción del teclado en `mie` y mira qué pasa con la tecla; cambia `mtvec` a modo vectorizado y mira adónde salta el procesador.
>
> Se usa en la página: https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html#13-lab-1

En este recorrido **no hay sistema operativo**: todo lo hace el hardware más seis instrucciones. El sistema operativo agrega la cola de teclas, los *drivers* y a qué programa le llega cada tecla.

### Práctica (en la terminal): Cuenta cuántas interrupciones atiende tu procesador por segundo

Vas a mirar el contador de interrupciones del sistema mientras mueves el ratón y escribes. Son comandos de solo lectura; el de macOS pide la contraseña de administrador.

```
# Windows (PowerShell)
Get-CimInstance Win32_PerfFormattedData_PerfOS_Processor -Filter "Name='_Total'" | Select-Object InterruptsPersec, PercentInterruptTime

# macOS
sudo powermetrics --samplers interrupts -n 1

# Linux
vmstat 1 5
cat /proc/interrupts
```

1. Corre el comando sin tocar nada y anota la cifra. En Linux, `vmstat` da las interrupciones por segundo en la columna `in`; `/proc/interrupts` da totales acumulados desde el arranque (mira la fila del controlador USB, `xhci_hcd`, y la fila `LOC`, el temporizador de cada núcleo), así que léelo dos veces y resta.
2. Córrelo otra vez mientras mueves el ratón sin parar o descargas un archivo grande.

**Qué observar:** que hay miles de interrupciones por segundo aun en reposo: el temporizador de cada núcleo interrumpe seguido para que el sistema reparta el tiempo. En Linux hay una columna por núcleo, y las de un dispositivo suelen caer casi todas en uno. En una máquina de prueba con Windows eran unas 24.000 por segundo y su tiempo (`PercentInterruptTime`) se redondeaba a 0 %: cada una cuesta poco.

> **Un caso real.** En noviembre de 1997 se descubrió que cuatro bytes, `F0 0F C7 C8`, colgaban por completo a los procesadores Pentium de Intel. Era una instrucción inválida (una `cmpxchg8b` con un registro donde debía ir una dirección, y con el prefijo `lock`), y el procesador debía tomar una excepción de instrucción ilegal. Pero el prefijo lo dejaba esperando un bus que nunca se liberaba, justo mientras intentaba atender la excepción. Lo grave: **cualquier programa sin privilegios** podía colgar todo el equipo. La solución inmediata no fue cambiar los chips: los sistemas operativos publicaron parches que reacomodaban en memoria la tabla de manejadores para evitar el bloqueo. El «error F00F» recuerda que toda la protección descansa en que el hardware tome bien cada trampa.

> **En la práctica.** **El teclado USB no interrumpe.** Un teclado USB no tiene una línea de interrupción hacia el procesador: el bus USB lo gobierna el controlador anfitrión, que **sondea** al teclado cada pocos milisegundos para preguntarle si hay teclas, según el intervalo que el teclado pidió al conectarse. Cuando trae algo, el controlador anfitrión lo deja en la memoria por DMA y avisa al procesador con una interrupción (por MSI, en PCIe). Las tres técnicas del capítulo trabajan juntas en cada tecla: sondeo entre el teclado y el controlador, DMA hacia la memoria e interrupción hacia el procesador. Por eso los teclados para videojuegos anuncian su «tasa de sondeo» en hercios.

## La idea clave

El sistema operativo no tiene poderes mágicos: todo lo que puede hacer se lo da el hardware. Los dispositivos se manejan como **registros mapeados en memoria**; el procesador se entera de que pasó algo por **sondeo**, por **interrupción** o, para mover mucho, por **DMA** con una sola interrupción al final. Cualquier evento, sea una tecla, un error o una llamada al sistema, se atiende con el mismo mecanismo: una **trampa** que el hardware hace en un solo paso, guardando `mepc`, `mcause` y el modo, y saltando a `mtvec`, y una instrucción de regreso, `mret`, que lo deshace. Los **modos de privilegio**, la PMP y la **MMU** con su TLB impiden que un programa en modo U toque lo que no le toca, y la única puerta hacia arriba es una trampa que controla el nivel de arriba.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre la E/S por puertos y la E/S mapeada en memoria?**
  Respuesta: En la E/S por puertos (x86) los dispositivos tienen un espacio de direcciones aparte y se usan instrucciones propias, `in` y `out`. En la mapeada en memoria (RISC-V, ARM) los registros de dispositivo tienen direcciones del mismo espacio que la memoria y se usan `lw` y `sw`.
- **¿Por qué el sondeo de un dispositivo rápido es peor que el DMA aunque los dos muevan los mismos bytes?**
  Respuesta: Porque con sondeo el procesador lee cada palabra y tiene que mirar el estado tan seguido como llegan los datos, mientras que con DMA el controlador mueve los datos solo y el procesador gasta ciclos únicamente en preparar el descriptor y en una interrupción al final de cada bloque.
- **¿Qué valores quedan en `mepc` y `mcause` si el teclado interrumpe justo después de `add a2, a2, t0` (en 0x0C)?**
  Respuesta: `mepc` = 0x10, la instrucción siguiente que no llegó a ejecutarse, y `mcause` = 0x8000000B: bit alto en 1 (interrupción) y código 11 (externa del modo M).
- **¿Por qué el manejador de un `ecall` suma 4 a `mepc` y el de una interrupción no?**
  Respuesta: Porque en un `ecall` `mepc` apunta al propio `ecall`, que ya se ejecutó; si no se suma 4, `mret` lo vuelve a ejecutar. En una interrupción, `mepc` ya apunta a la instrucción que faltaba.
- **¿Qué pasa si un programa en modo U ejecuta `csrw mtvec, t0`, y cómo sabe el hardware que no puede?**
  Respuesta: Toma una excepción de instrucción ilegal (causa 2). El hardware lo sabe por la propia dirección del CSR: `mtvec` es 0x305, y sus bits 9 y 8 valen 3, el modo M.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un GT/s (gigatransferencia por segundo) y por qué PCIe expresa su velocidad así y no en Gbit/s?
   Pista: busca «PCIe GT/s encoding 128b/130b».
2. ¿Qué es la extensión AIA de RISC-V y qué problemas del PLIC resuelve?
   Pista: busca «RISC-V Advanced Interrupt Architecture IMSIC APLIC».
3. ¿Qué dicen los requisitos de Popek y Goldberg (1974) y por qué el x86 original no los cumplía?
   Pista: busca «Popek Goldberg virtualization requirements sensitive instructions x86».
4. ¿Cómo funciona el temporizador de RISC-V con `mtime` y `mtimecmp`?
   Pista: busca «RISC-V mtime mtimecmp timer interrupt».
5. ¿Cómo se usa un IOMMU para darle un dispositivo completo a una máquina virtual (*passthrough*)?
   Pista: busca «IOMMU device passthrough VFIO».

## Para saber más

### Para saber más

- [Especificaciones ratificadas de RISC-V](https://riscv.org/specifications/ratified/) · el volumen II, Privileged Architecture, define los modos, los CSR, las trampas y Sv32, en inglés
- [xv6: a simple, Unix-like teaching operating system (RISC-V)](https://pdos.csail.mit.edu/6.828/2023/xv6/book-riscv-rev3.pdf) · el capítulo 4, Traps and system calls, muestra un núcleo real usando stvec, sepc y sret, en inglés
- [Operating Systems: Three Easy Pieces, «I/O Devices»](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf) · sondeo, interrupciones y DMA explicados desde el sistema operativo, en inglés
- [OpenSBI](https://github.com/riscv-software-src/opensbi) · el firmware de referencia de RISC-V en modo M, con su código abierto, en inglés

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
