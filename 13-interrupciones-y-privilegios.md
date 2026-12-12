---
titulo: "Entrada y salida, interrupciones y privilegios"
curso: "Arquitectura del computador"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/13-interrupciones-y-privilegios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
