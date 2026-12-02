# ZOBOV LEGACY

Archivo de preservación del código original de **ZOBOV** (*ZOnes Bordering On
Voidness*) y **VOBOZ** (*VOronoi BOund Zones*), escritos por **Mark Neyrinck**,
tal como fueron distribuidos en el paquete `voboz1.2.tgz` (enero de 2008).

> **Aviso:** este repositorio **no es el sitio oficial** de ZOBOV ni está
> afiliado a su autor. Es una copia pública cuyo único objetivo es
> **preservar y facilitar el acceso** a este código histórico. Todo el
> crédito corresponde a sus autores originales (ver [Créditos](#créditos) y
> [Licencia](#licencia-y-aviso-legal)).

---

## Origen

Este repositorio se basa en:

- El paquete `voboz1.2.tgz` distribuido por Mark Neyrinck
  (SHA-256 `c5abcbef5877612361daaa2828f8a0986dcaaa859437b8ea1c4dc57e22af322d`).
- La documentación oficial de ZOBOV v1.0:
  <http://skysrv.pha.jhu.edu/~neyrinck/voboz/zobovhelp.html>
  (URL antigua: `http://www.ifa.hawaii.edu/~neyrinck/voboz/zobovhelp.html`).

El código fuente se conserva **sin modificaciones**. Lo único agregado en este
repositorio es: este `README.md`, `LICENSE`, `NOTICE`, `.gitignore` y
`bin/.gitkeep` (para que git conserve el directorio vacío `bin/`). El
`README` original del paquete se mantiene intacto en la raíz.

## ¿Qué es ZOBOV?

ZOBOV es un algoritmo **libre de parámetros** para detectar vacíos (*voids*)
en simulaciones cosmológicas de N cuerpos (o en catálogos de partículas/galaxias).
Es la inversión del buscador de halos VOBOZ, desarrollado con la guía de
Andrew Hamilton y Nick Gnedin.

El algoritmo tiene dos etapas:

1. **Teselado de Voronoi** (*voz*): se calcula el diagrama de Voronoi de las
   partículas con condiciones de contorno periódicas, obteniendo el volumen de
   la celda de cada partícula (densidad ∝ 1/volumen) y sus vecinos adyacentes.
2. **Agrupamiento** (*jozov*): se encuentran "zonas" (una por cada mínimo de
   densidad) y se unen en vacíos según un criterio tipo *watershed*,
   asignando a cada vacío un contraste de densidad y una probabilidad de
   haber surgido por ruido de Poisson.

## Contenido

```
.
├── Makefile        # Compila Qhull y luego VOBOZ/ZOBOV
├── README          # README original del paquete voboz1.2 (sin cambios)
├── bin/            # Destino de los ejecutables (vacío en el repo)
├── examples/       # Generadores de datos de prueba y scripts de ejemplo (VOBOZ)
├── qhull/          # Qhull 2002/2003 (incluido sin modificar, por conveniencia)
└── src/            # Código fuente de VOBOZ y ZOBOV
```

Programas que se compilan en `src/`:

| Programa  | Usado por      | Función                                                         |
|-----------|----------------|-----------------------------------------------------------------|
| `vozinit` | VOBOZ y ZOBOV  | Prepara la partición en sub-cajas y genera un script de ejecución |
| `voz1b1`  | VOBOZ y ZOBOV  | Calcula el Voronoi de una sub-caja                               |
| `voztie`  | VOBOZ y ZOBOV  | Une las sub-cajas en archivos únicos de adyacencias y volúmenes  |
| `jozov`   | ZOBOV          | Encuentra zonas y las une en vacíos                              |
| `jovoz`   | VOBOZ          | Encuentra zonas y las une en halos candidatos                   |
| `boz`     | VOBOZ          | Remueve partículas no ligadas de los halos                       |

## Compilación

Requisitos: un compilador de C (por defecto `gcc`) y `make`. Qhull ya viene
incluido, no hace falta instalarlo aparte.

```bash
make
```

Esto compila Qhull (`qhull/src/`) y luego los programas de `src/`, que se
copian a `bin/`. Para limpiar:

```bash
make clean
```

Si hace falta ajustar el compilador o las rutas, editar `src/Makefile`,
`qhull/src/Makefile` y `examples/Makefile`. El paquete compila sin errores con
GCC 12 en Linux (solo aparecen *warnings* por valores de retorno de `fread`
no usados).

### Precisión

Por defecto todo se compila en **doble precisión** (`realT = double`). Para usar
precisión simple, editar `qhull/src/user.h` y poner `REALfloat` en `1`, y
recompilar todo. Esto afecta al formato de los archivos de entrada y salida
(ver abajo).

## Uso de ZOBOV

### 1. Archivo de posiciones

En la versión 1.2, `src/readfiles.c` lee un **binario C sin cabeceras Fortran**:

| Campo | Tipo                 |
|-------|----------------------|
| `np`  | `int` (4 bytes)      |
| `x[np]` | `realT` × np       |
| `y[np]` | `realT` × np       |
| `z[np]` | `realT` × np       |

donde `realT` es `double` (por defecto) o `float` si `REALfloat = 1`.

> La documentación de la v1.0 describe un archivo Fortran 77 *unformatted*
> (con marcadores de registro de 4 bytes). En la v1.2 esas lecturas están
> comentadas en `readfiles.c`; si se tienen datos en formato Fortran, hay que
> adaptar esa función. Ver `examples/uniform_grid.c` como ejemplo de escritura.

Las posiciones deben estar en una caja periódica `[0, box)` en cada dimensión.

### 2. `vozinit`

```
vozinit <posiciones> <buffer> <tamaño_caja> <n_divisiones> <sufijo>
```

| Arg | Significado |
|-----|-------------|
| 1 | Archivo de posiciones |
| 2 | Tamaño del *buffer* alrededor de cada sub-caja, en unidades donde la caja mide 1 (por defecto 0.1) |
| 3 | Tamaño de la caja (rango de posiciones en cada dimensión) |
| 4 | Número de divisiones por dimensión (≥ 2; por defecto 2 → 8 sub-cajas) |
| 5 | Sufijo que identifica la corrida (se usa en los nombres de salida) |

Para limitar el uso de memoria, la caja se divide en sub-cajas. Dentro del
*buffer* se colocan partículas "guardia": si una aparece como vecina de una
partícula real, el *buffer* podría ser insuficiente. Si `vozinit` avisa que
no hay suficientes puntos guardia, aumentar el *buffer* o `NGUARD` en
`src/voz.h` (y recompilar).

`vozinit` genera un script (`scr<sufijo>`) que corre `voz1b1` sobre cada
sub-caja y luego `voztie`. Puede ser necesario editar las rutas a los
ejecutables dentro del script.

### 3. `voz1b1`

```
voz1b1 <posiciones> <buffer> <tamaño_caja> <sufijo> <n_divisiones> <bx> <by> <bz>
```

Calcula el Voronoi de la sub-caja `(bx, by, bz)` (cada índice de `0` a
`n_divisiones-1`). Escribe `part.<sufijo>.<bx>.<by>.<bz>` (índices con dos
dígitos). Si se encuentra un punto guardia, basta con rehacer esa sub-caja con
un *buffer* mayor.

### 4. `voztie`

```
voztie <n_divisiones> <sufijo>
```

Une las sub-cajas y escribe:

- `vol<sufijo>.dat`: `int np` seguido de `np` valores `realT` con el volumen
  de Voronoi de cada partícula.
- `adj<sufijo>.dat`: adyacencias en un formato compacto (ver `voztie.c` o la
  rutina de lectura en `jozov.c`).

### 5. `jozov`

```
jozov <adj.dat> <vol.dat> <zonas.dat> <vacios.dat> <salida.txt> <umbral_densidad>
```

| Arg | Significado |
|-----|-------------|
| 1 | Archivo de adyacencias (`adj<sufijo>.dat`) |
| 2 | Archivo de volúmenes (`vol<sufijo>.dat`) |
| 3 | Salida: partículas en cada zona |
| 4 | Salida: zonas en cada vacío |
| 5 | Salida: tabla de texto con los vacíos |
| 6 | Umbral de densidad (`0` = sin umbral, totalmente libre de parámetros) |

El umbral opcional impide que los vacíos crezcan hacia regiones densas: por
ejemplo `0.2` (contraste −0.8) evita incluir zonas cuya densidad mínima supere
0.2 veces la media. Sin umbral, los vacíos pueden extenderse hacia los halos y
el vacío más grande puede abarcar toda la simulación, ya que los sub-vacíos
también se listan (una partícula puede pertenecer a varios vacíos).

**Formatos binarios** (según `jozov.c`):

- Archivo de zonas: `int np`, `int nzones`; luego, por zona, `int n` seguido
  de `n` índices `int` de partículas.
- Archivo de vacíos: `int nvoids`; luego, por vacío, `int n` seguido de `n`
  índices `int` de zonas.

**Columnas del archivo de texto:**

| Columna | Descripción |
|---------|-------------|
| `Void#` | Rango del vacío, en orden decreciente de `VoidDensContrast` |
| `FileVoid#` | Índice del vacío (desde 0) en los archivos binarios |
| `CoreParticle` | Índice (desde 0) de la partícula de mínima densidad del vacío |
| `CoreDens` | Densidad de esa partícula, en unidades de la media |
| `ZoneVol` | Volumen de la zona central, en unidades del volumen medio por partícula |
| `Zone#Part` | Número de partículas de la zona central |
| `Void#Zones` | Número de zonas del vacío |
| `VoidVol` | Volumen del vacío, en unidades del volumen medio por partícula |
| `Void#Part` | Número de partículas del vacío |
| `VoidDensContrast` | Cociente entre la densidad del borde por donde el vacío "desborda" hacia otro más profundo y su densidad mínima |
| `VoidProb` | Probabilidad de que ese contraste surja por ruido de Poisson (ec. 1 del artículo de ZOBOV) |

`jozov` no lee posiciones; para ubicar el centro de un vacío hay que buscar
`CoreParticle` en el archivo de posiciones original.

### Ejemplo completo

```bash
cd bin
./vozinit ../mis_posiciones.raw 0.1 1000.0 2 test
bash scrtest                       # corre voz1b1 x8 + voztie
./jozov adjtest.dat voltest.dat zonestest.dat voidstest.dat voidstest.txt 0
```

Los ejemplos de `examples/` (`make examples`) ejercitan la cadena de VOBOZ
(`jovoz` + `boz`), pero sirven como referencia de formato de datos y de uso
de `voz1b1`/`voztie`.

## Cómo citar

Si usás este código en un trabajo científico, citá los artículos originales:

- **ZOBOV:** Neyrinck, M. C. (2008), *ZOBOV: a parameter-free void-finding
  algorithm*, MNRAS 386, 2101. [arXiv:0712.3049](https://arxiv.org/abs/0712.3049)
- **VOBOZ:** Neyrinck, M. C., Gnedin, N. Y. & Hamilton, A. J. S. (2005),
  *VOBOZ: an almost-parameter-free halo-finding algorithm*, MNRAS 356, 1222.
  [arXiv:astro-ph/0402346](https://arxiv.org/abs/astro-ph/0402346)
- **Qhull:** Barber, C. B., Dobkin, D. P. & Huhdanpaa, H. (1996), *The
  Quickhull algorithm for convex hulls*, ACM Trans. Math. Softw. 22, 469.
  <http://www.qhull.org>

## Créditos

- **ZOBOV / VOBOZ:** Mark C. Neyrinck, con la guía de Andrew Hamilton y
  Nick Gnedin.
- **Versión 1.2 (modificaciones 1–6, ejemplos y README original):**
  Rick Wagner.
- **Qhull:** The Geometry Center, University of Minnesota
  (Copyright © 1993–2003), <http://www.qhull.org>.

## Licencia y aviso legal

Este repositorio **no cambia ni reemplaza** las licencias originales. Ver
[`LICENSE`](LICENSE) y [`NOTICE`](NOTICE) para el detalle.

- **VOBOZ/ZOBOV** se distribuyen bajo la "mini-licencia" de sus autores
  (incluida en el `README` original): es software libre que puede copiarse,
  modificarse y redistribuirse libremente **siempre que se reconozca a sus
  autores**, sin garantía de ningún tipo.
- **Qhull** se distribuye bajo sus propios términos, en
  [`qhull/COPYING.txt`](qhull/COPYING.txt), que exigen mantener intactos los
  avisos de copyright y distribuir ese archivo junto con cualquier copia.
  Qhull se incluye aquí **sin modificaciones**; el código original puede
  obtenerse en <http://www.qhull.org>.

Este repositorio es una redistribución de buena fe con fines de preservación
y uso científico. **No existe garantía de ningún tipo**: el software se provee
"tal cual". El mantenedor de este repositorio no es autor del código.
Si sos uno de los titulares de derechos y querés que se modifique la
atribución o que se retire este repositorio, abrí un *issue* y se atenderá.
