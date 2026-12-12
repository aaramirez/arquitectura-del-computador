---
titulo: "Funciones, la pila y el montículo"
curso: "Arquitectura del computador"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
