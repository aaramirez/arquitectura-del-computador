---
titulo: "La caché por dentro"
curso: "Arquitectura del computador"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
