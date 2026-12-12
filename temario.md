---
titulo: "Tabla de contenido"
curso: "Arquitectura del computador"
url: https://aaramirez.github.io/arquitectura-del-computador/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
