---
titulo: "Compuertas lógicas y álgebra de Boole"
curso: "Arquitectura del computador"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/03-compuertas-logicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
