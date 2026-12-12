---
titulo: "El conjunto de instrucciones"
curso: "Arquitectura del computador"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/06-conjunto-de-instrucciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
