---
titulo: "Representar información con bits"
curso: "Arquitectura del computador"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/02-representar-informacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
