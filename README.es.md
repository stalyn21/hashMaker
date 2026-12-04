# hashMaker: cuánto se tarda en encontrar el nonce de una prueba de trabajo

**[English version](README.md)**

> **Archivado.** Un ejercicio de curso de mayo de 2020, conservado tal como se escribió. El código todavía compila y funciona, pero las mediciones tienen los problemas descritos en [Problemas conocidos](#problemas-conocidos), así que las gráficas no deben leerse como un benchmark.

En una blockchain con prueba de trabajo, un bloque se acepta cuando su hash empieza con cierto número de ceros (la *dificultad*). La única forma de lograrlo es ir cambiando un campo del bloque, el *nonce*, y volver a calcular el hash. Este ejercicio hizo esa búsqueda con tres funciones hash distintas y midió el tiempo con dificultades de 1 a 5.

## Los tres programas

| Carpeta | Función hash | Qué cambia la búsqueda | Dificultad |
|---|---|---|---|
| [`bruteForce/`](bruteForce/code) | Hash didáctico escrito por el Prof. Oscar Chang para la materia (20 dígitos hexadecimales, no criptográfico) | Un carácter imprimible aleatorio en una posición aleatoria de un campo nonce de 20 caracteres | Ceros hexadecimales iniciales; fija en 5 en el código |
| [`keccak/`](keccak) | Keccak-256 | Un contador (`nonce = 1, 2, 3…`) | Ceros hexadecimales iniciales; sube en uno cada 3 bloques |
| [`setTransaction/`](setTransaction) | El algoritmo de hash de [Rytisgit/Hashing](https://github.com/Rytisgit/Hashing) | Un contador, sobre 5 conjuntos de transacciones | Caracteres `0` iniciales en un alfabeto de 64 símbolos |

Los tres son búsquedas por fuerza bruta: lo que de verdad cambia entre ellos es el coste de cada función hash y la probabilidad de que cada hash empiece con ceros.

## Compilar y ejecutar

Cada programa se compila y ejecuta desde su propia carpeta (Linux, g++):

```bash
cd bruteForce/code && g++ -O2 bruteForce.cpp -o bruteForce && ./bruteForce   # lee blockchain_0.txt
cd keccak && g++ -O2 *.cpp -o keccak && ./keccak
cd setTransaction && g++ -O2 setTransaction.cpp -o setTransaction && ./setTransaction
```

Comprobado en 2026 con GCC 16: los tres compilan sin avisos y se ejecutan. `bruteForce` y `keccak` terminan en unos 10 segundos; `setTransaction` sigue minando durante muchos minutos (se detiene con Ctrl+C). Parte de la salida de los programas está en español.

## Resultados de 2020

Los tiempos se escribieron a mano en [`images/graphic.py`](images/graphic.py), que dibuja las gráficas (unas 10 ejecuciones por dificultad, media, escala logarítmica).

| Fuerza bruta | Keccak | Set Transaction |
|---|---|---|
| ![Fuerza bruta](images/bruteForce.png) | ![Keccak](images/keccak.png) | ![Set Transaction](images/setTransaction.png) |

![Los tres juntos](images/comparativeAlgorithms.png)

## Problemas conocidos

Encontrados al revisar el repositorio en 2026. El código y los datos se dejaron como estaban.

**En los datos (`images/graphic.py`):**
- Fuerza bruta, dificultad 4: `4,000` quería ser `4.000`, pero en Python son dos valores, `4` y `0`. Esa fila tiene 11 valores en lugar de 10 y su media da 4,065 s en lugar de 4,472 s.
- Fuerza bruta y Keccak con dificultad 1 comparten 5 tiempos idénticos (0.001236, 0.000148, 0.001646, 0.000633, 0.000332): seguramente se copiaron de una fila a la otra.
- Set Transaction, dificultades 2 y 3: el último valor de ambas filas es `0.06745`, el último de la dificultad 1. En la dificultad 3 aparece junto a valores de 20–300 s, así que parece un relleno.

**En las mediciones:**
- En `keccak/main.cpp`, `t0` se reinicia en cada bloque, así que el tiempo que se imprime por dificultad es el de un solo bloque, no el de los tres.
- Las dificultades no son comparables: un cero inicial es 1 posibilidad entre 16 en un hash hexadecimal y 1 entre 64 en el alfabeto de Set Transaction.
- Cada programa mide algo distinto (en algunos se incluye la impresión en pantalla), con un solo proceso y `clock()`.

**En el código:**
- `bruteForce` imprime `noce: ` sin valor: el nonce se guarda en un `char[1]` sin el cero final, lo que además es comportamiento indefinido.

## Autores

Desarrollado por **Stalyn Chancay**, **Bryan Chamorro** y **Jaime Astudillo** para la materia dictada por el **Prof. Oscar Chang, PhD**, en 2020.

## Código de terceros

La mayor parte del código se adaptó de trabajos de otras personas:

| Archivos | Origen | Licencia |
|---|---|---|
| `bruteForce/code/` | Material de la materia del Prof. Oscar Chang (abril de 2020), modificado por los autores | No indicada |
| `keccak/keccak.cpp`, `keccak/keccak.h` | [Biblioteca de hash de Stephan Brumme](https://create.stephan-brumme.com/hash-library/), modificada por peakstack | Tipo zlib, ver la cabecera del archivo |
| `keccak/block.*`, `keccak/blockchain.*`, `keccak/main.cpp` | [peakstack/Simple-Blockchain](https://github.com/peakstack/Simple-Blockchain), adaptado | MIT |
| `setTransaction/` | [Rytisgit/Hashing](https://github.com/Rytisgit/Hashing) y [Rytisgit/BlockChain](https://github.com/Rytisgit/BlockChain), de Rytis Petronis, adaptados | No indicada |

Como parte del código no indica licencia, este repositorio no añade ninguna: cada archivo conserva los términos de su autor original.

## Referencias

Los enlaces reunidos durante la materia están en [`info/links.txt`](info/links.txt). Especificación de Keccak: [keccak.team](https://keccak.team/keccak_specs_summary.html).
