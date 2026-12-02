# Proyecto final: Juego de la Vida en FPGA

**Integrantes:**

- Daniel Banda Hernández
- Diego Azariel Angelo Fausto Hernández

**Video:** [enlace al video](PENDIENTE)

**Nota sobre la comprobación:** no contamos con la tarjeta AX7Z020B, así que los cambios se comprobaron en simulación. El tablero (`life_core.vhd`, 160×120) se simuló con el simulador de Vivado (xsim), y la imagen, los botones y los LEDs se revisaron en un emulador hecho en HTML que usa las mismas constantes y reglas del VHDL; el video muestra ese emulador. El tablero del emulador coincidió con el de xsim en las 16 generaciones que se compararon. La síntesis, la temporización y el bitstream se generaron en Vivado, pero la salida HDMI, los botones físicos y el bitstream no se han probado en la tarjeta.

## Cambio 1: glider nuevo

**Qué se pidió:** agregar un glider al patrón inicial que se carga con KEY1.

**Dónde:** `life_core.vhd`, constante `GLIDER` y función `init_grid`.

**Antes:**

```vhdl
g := place(g, GOSPER_GUN, 2, 2);
g := place(g, ACORN, COLS*2/3, ROWS*2/3);
```

**Después:**

```vhdl
constant GLIDER : points_t := (
    (1,0),(2,1),(0,2),(1,2),(2,2));
...
g := place(g, GOSPER_GUN, 2, 2);
g := place(g, ACORN, COLS*2/3, ROWS*2/3);
g := place(g, GLIDER, 40, 48);
```

**Por qué funciona:** `init_grid` se evalúa durante la síntesis y su resultado es la constante `INIT_PATTERN`, que es el valor inicial del tablero y el que se vuelve a cargar con `cmd_load` al presionar KEY1. La función `place` pone en '1' cada celda `(x0 + x, y0 + y)` con módulo `COLS` y `ROWS`, así que la nueva llamada solo cambia el contenido de esa constante y no agrega lógica.

**Cómo se comprobó:** en xsim el glider pasó de (40, 48) a (45, 53) en 20 generaciones. En el emulador, al presionar KEY1 aparece debajo del glider gun y avanza en diagonal hacia abajo y a la derecha (segundo PENDIENTE del video).

**¿Qué coordenadas tiene y dónde se colocó?** Sus coordenadas relativas son (1,0), (2,1), (0,2), (1,2) y (2,2). Se colocó con origen en (40, 48), así que ocupa las celdas (41,48), (42,49), (40,50), (41,50) y (42,50). Es una zona libre: el glider gun ocupa las columnas 2 a 37 y las filas 2 a 10, y el acorn empieza en (106, 80).

**¿Hacia dónde avanza y qué pasa en el borde?** Cada 4 generaciones avanza una celda a la derecha y una hacia abajo (sureste). Como los bordes están conectados, al salir por el borde inferior reaparece por la fila 0, y al salir por el borde derecho reaparece por la columna 0.

## Cambio 2: tablero de 160×120

**Qué se pidió:** cuadruplicar el número de celdas reduciéndolas de 8×8 a 4×4 píxeles, sin cambiar la resolución de 640×480.

**Dónde:** `game_of_life_top.vhd`, constantes `COLS` y `ROWS`, asignación de `rd_row` y proceso de generación de píxeles.

**Antes:**

```vhdl
constant COLS : positive := 80;
constant ROWS : positive := 60;
rd_row <= vcount / 8 when vcount < V_VISIBLE else 0;
if x1(2 downto 0) = "111" or y1(2 downto 0) = "111" then
elsif row_data(to_integer(x1(9 downto 3)) mod COLS) = '1' then
```

**Después:**

```vhdl
constant COLS : positive := 160;
constant ROWS : positive := 120;
rd_row <= vcount / 4 when vcount < V_VISIBLE else 0;
if x1(1 downto 0) = "11" or y1(1 downto 0) = "11" then
elsif row_data(to_integer(x1(9 downto 2)) mod COLS) = '1' then
```

**Por qué funciona:** `COLS` y `ROWS` se pasan como genéricos a `life_core`, así que el tablero, `next_row` y el llenado aleatorio toman el nuevo tamaño sin modificar ese archivo. Los otros tres cambios convierten la posición del píxel en celda dividiendo entre 4 en lugar de entre 8, lo que en binario equivale a descartar 2 bits bajos en lugar de 3.

**Cómo se comprobó:** `life_core` se simuló en xsim con 160×120 celdas. En el emulador las celdas miden 4×4 píxeles en una imagen de 640×480, así que se ven de la mitad de ancho y de alto y caben cuatro veces más (segundo PENDIENTE del video).

**¿Por qué es necesario cada cambio?**

1. `COLS := 160`: con celdas de 4 píxeles de ancho caben 640 / 4 = 160 columnas.
2. `ROWS := 120`: con celdas de 4 líneas de alto caben 480 / 4 = 120 filas.
3. `vcount / 4`: cada fila del tablero ocupa ahora 4 líneas de pantalla, así que la fila a leer es la línea entre 4 (0 a 119).
4. `x1(9 downto 2)`: descartar los 2 bits bajos divide la columna del píxel entre 4 y da de 0 a 159; con `9 downto 3` solo se leerían las columnas 0 a 79.
5. `x1(1 downto 0) = "11"` y `y1(1 downto 0) = "11"`: la rejilla va en el último píxel de cada celda, que ahora es el cuarto; con 3 bits saldría una línea cada 8 píxeles, es decir, cada dos celdas.

**¿Cuántos ciclos tarda una generación y el llenado aleatorio?** Una generación tarda 120 ciclos (`ROWS`), porque el estado `STEP` calcula una fila por ciclo; antes eran 60. El llenado aleatorio tarda 19 200 ciclos (`COLS × ROWS`), porque el estado `RAND` escribe un bit del LFSR por ciclo; antes eran 4 800.

**¿Caben en el blanking vertical?** Sí. El blanking dura 45 × 800 = 36 000 ciclos; la generación usa 120 y el llenado aleatorio 19 200. Ambos comandos se lanzan con `frame_tick` al inicio del blanking (línea 480), así que terminan antes de que se dibuje la línea 0.

**Recursos y temporización:**

| Versión | LUTs | Registros | WNS (ns) |
|---|---|---|---|
| 80×60 (base) | 4 876 | 5 374 | 17.771 |
| 160×120 | 16 987 | 20 070 | 17.266 |

Los registros crecen porque el tablero se guarda en flip-flops: `grid` tiene `COLS × ROWS` bits, que pasan de 4 800 a 19 200, y `prev_row`, `first_row`, `rand_row` y `rd_row_data` tienen `COLS` bits cada uno, que pasan de 80 a 160. En total son 14 720 bits más, y el aumento medido es de 14 696 registros. Las LUTs crecen por los 160 contadores de vecinas de `next_row` y por los multiplexores que eligen una de 120 filas de 160 bits. El WNS sigue positivo con el reloj de píxel de 40 ns, así que el diseño cumple la temporización.

## Cambio 3: colores

**Qué se pidió:** cambiar los colores de las celdas vivas, las celdas muertas y la rejilla.

**Dónde:** `game_of_life_top.vhd`, constantes `COLOR_ALIVE`, `COLOR_DEAD` y `COLOR_GRID`.

**Antes:**

```vhdl
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"30E060";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"101418";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"000000";
```

**Después:**

```vhdl
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"FFB000";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"0A1A3C";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"2A3F6E";
```

**Por qué funciona:** en la etapa 2 del pipeline de píxel, `rgb` toma una de estas tres constantes según si el píxel es rejilla, celda viva o celda muerta. `rgb` alimenta a los tres codificadores TMDS, así que cambiar las constantes solo cambia los valores fijos de ese multiplexor y el color que llega al monitor.

**Cómo se comprobó:** el emulador, con los mismos valores hexadecimales, muestra las celdas vivas en ámbar sobre fondo azul marino y la rejilla en azul (segundo PENDIENTE del video).

**¿Qué valores se eligieron?**

| Constante | Valor | Color |
|---|---|---|
| `COLOR_ALIVE` | `x"FFB000"` | ámbar |
| `COLOR_DEAD` | `x"0A1A3C"` | azul marino |
| `COLOR_GRID` | `x"2A3F6E"` | azul |

**¿Qué bits van a cada canal TMDS?** `rgb(23 downto 16)` es el rojo y va a `enc_r`, canal 2 (`hdmi_d_p(2)`). `rgb(15 downto 8)` es el verde y va a `enc_g`, canal 1 (`hdmi_d_p(1)`). `rgb(7 downto 0)` es el azul y va a `enc_b`, canal 0 (`hdmi_d_p(0)`), que durante el blanking también transmite hsync y vsync.

## Cambio 4: regla HighLife

**Qué se pidió:** cambiar la regla de Conway por HighLife, en la que una celda muerta con 6 vecinas también nace.

**Dónde:** `life_core.vhd`, función `next_row`.

**Antes:**

```vhdl
if n = 3 or (n = 2 and cur(c) = '1') then
```

**Después:**

```vhdl
if n = 3 or (n = 2 and cur(c) = '1') or (n = 6 and cur(c) = '0') then
```

**Por qué funciona:** `n` es el número de vecinas vivas de la celda `c` y `cur(c)` es su estado actual. El término nuevo pone la celda en '1' cuando está muerta y tiene exactamente 6 vecinas, y los demás casos no cambian. En hardware solo se agrega una comparación con 6 por celda en la lógica combinacional de `next_row`.

**Cómo se comprobó:** en xsim, 100 generaciones desde el patrón inicial y 100 desde un llenado aleatorio coincidieron con un modelo de referencia de HighLife y no con uno de Conway. En el emulador se ve la evolución después de KEY2 (segundo PENDIENTE del video).

**¿Cómo quedó la condición y qué significa B36/S23?** La condición es la de arriba. B36/S23 significa que una celda muerta nace (*born*) con 3 o 6 vecinas y una viva sobrevive (*survives*) con 2 o 3; en cualquier otro caso queda muerta. `n = 3` cubre el nacimiento y la supervivencia con 3, `(n = 2 and cur(c) = '1')` la supervivencia con 2, y `(n = 6 and cur(c) = '0')` el nacimiento con 6.

**¿Qué diferencia se vio entre Conway y HighLife con el llenado aleatorio?** Se comparó en simulación, con las dos reglas desde el mismo tablero aleatorio de 9 569 celdas vivas generado en xsim. Al principio HighLife tiene más celdas vivas, porque en las zonas densas muchas celdas muertas tienen 6 vecinas: en la generación 1 hay 6 297 contra 5 260 con Conway. Después la actividad se apaga antes y queda menos población estable: en la generación 1 000 hay 308 contra 835 con Conway. Además, con HighLife el glider gun se deshace en las primeras 120 generaciones y deja de disparar, mientras que el glider sigue avanzando porque se comporta igual con las dos reglas.

## Cierre

El problema más difícil fue que el Vivado instalado no tenía soporte para la familia Zynq-7000, así que el proyecto no se podía sintetizar y marcaba que la parte `xc7z020clg400-2` no estaba disponible. Se resolvió agregando ese dispositivo con *Add Design Tools or Devices* y volviendo a correr la síntesis.
