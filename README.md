# Proyecto final: Juego de la Vida en FPGA

Tarjeta ALINX AX7Z020B (XC7Z020-2CLG400I), salida HDMI 640×480 a 60 Hz. Proyecto de Vivado en `game_of_life/`.

**Integrantes:**

- Daniel Banda Hernández

**Video:** [enlace al video](PENDIENTE)

**Bitstream:** `game_of_life_top.bit`, se adjunta aparte en la entrega (el `.gitignore` lo excluye del repositorio).

## Cambio 1: glider nuevo

**Qué se pidió:** agregar un glider al patrón inicial que se carga con KEY1.

**Dónde:** `life_core.vhd`, constante `GLIDER` y función `init_grid`.

**Antes y después:**

```vhdl
-- Antes (init_grid)
g := place(g, GOSPER_GUN, 2, 2);
g := place(g, ACORN, COLS*2/3, ROWS*2/3);
```

```vhdl
-- Después
constant GLIDER : points_t := (
    (1,0),(2,1),(0,2),(1,2),(2,2));
...
g := place(g, GOSPER_GUN, 2, 2);
g := place(g, ACORN, COLS*2/3, ROWS*2/3);
g := place(g, GLIDER, 40, 48);
```

**Por qué funciona:** `init_grid` se evalúa durante la síntesis y su resultado es la constante `INIT_PATTERN`, que es el valor inicial del tablero y el que se vuelve a cargar con `cmd_load`. La función `place` pone en '1' cada celda `(x0 + x, y0 + y)` con módulo `COLS` y `ROWS`, así que agregar la llamada solo cambia el contenido de esa constante y no agrega lógica nueva.

**Cómo se comprobó:** al presionar KEY1 aparece el glider debajo del glider gun y avanza en diagonal hacia abajo y a la derecha (segundo PENDIENTE del video).

**¿Qué coordenadas tiene y dónde se colocó?** Las coordenadas relativas son (1,0), (2,1), (0,2), (1,2) y (2,2). Se colocó con origen en (40, 48), así que ocupa las celdas (41,48), (42,49), (40,50), (41,50) y (42,50). Es una zona libre: el glider gun ocupa las columnas 2 a 37 y las filas 2 a 10, y el acorn está en (106, 80) en el tablero de 160×120.

**¿Hacia dónde avanza y qué pasa en el borde?** Cada 4 generaciones se desplaza una celda a la derecha y una hacia abajo (sureste), la misma dirección en que dispara el glider gun con la regla de Conway. El tablero es toroidal: al salir por el borde inferior reaparece en la fila 0 de la misma columna, y al salir por el derecho reaparece en la columna 0.

## Cambio 2: tablero de 160×120

**Qué se pidió:** cuadruplicar el número de celdas reduciéndolas de 8×8 a 4×4 píxeles, sin cambiar la resolución de 640×480.

**Dónde:** `game_of_life_top.vhd`, constantes `COLS` y `ROWS`, asignación de `rd_row` y proceso de generación de píxeles.

**Antes y después:**

```vhdl
-- Antes
constant COLS : positive := 80;
constant ROWS : positive := 60;
rd_row <= vcount / 8 when vcount < V_VISIBLE else 0;
if x1(2 downto 0) = "111" or y1(2 downto 0) = "111" then
elsif row_data(to_integer(x1(9 downto 3)) mod COLS) = '1' then
```

```vhdl
-- Después
constant COLS : positive := 160;
constant ROWS : positive := 120;
rd_row <= vcount / 4 when vcount < V_VISIBLE else 0;
if x1(1 downto 0) = "11" or y1(1 downto 0) = "11" then
elsif row_data(to_integer(x1(9 downto 2)) mod COLS) = '1' then
```

**Por qué funciona:** `COLS` y `ROWS` se pasan como genéricos a `life_core`, así que el tablero, `next_row` y el llenado aleatorio se generan del nuevo tamaño sin tocar ese archivo. Los otros tres cambios ajustan el mapeo de píxel a celda de 8 a 4 píxeles, que en binario es quitar 2 bits bajos en lugar de 3.

**Cómo se comprobó:** las celdas se ven de la mitad de ancho y de alto y caben cuatro veces más en la pantalla (segundo PENDIENTE del video).

**¿Por qué es necesario cada cambio?**

1. `COLS := 160`: con celdas de 4 píxeles caben 640 / 4 = 160 columnas.
2. `ROWS := 120`: con celdas de 4 líneas caben 480 / 4 = 120 filas.
3. `vcount / 4`: cada fila del tablero ahora ocupa 4 líneas de la pantalla, así que la fila que se lee es la línea dividida entre 4 (0 a 119).
4. `x1(9 downto 2)`: quitar los 2 bits bajos divide la columna del píxel entre 4, y los 8 bits restantes alcanzan para 0 a 159; con `9 downto 3` solo se leerían las columnas 0 a 79.
5. `x1(1 downto 0) = "11"` y `y1(1 downto 0) = "11"`: la rejilla se dibuja en el último píxel de cada celda, que ahora es el cuarto (posición 3 dentro de la celda); con 3 bits la línea saldría cada 8 píxeles, una por cada dos celdas.

**¿Cuántos ciclos tarda una generación y el llenado aleatorio?** Una generación se calcula una fila por ciclo en el estado `STEP`, así que tarda `ROWS` = 120 ciclos (antes 60), más el ciclo en que `IDLE` acepta `cmd_step`. El llenado aleatorio mete un bit del LFSR por ciclo en el estado `RAND`, así que tarda `COLS × ROWS` = 19 200 ciclos (antes 4 800).

**¿Caben en el blanking vertical?** Sí. El blanking dura 45 × 800 = 36 000 ciclos de reloj de píxel. La generación usa 120 ciclos (0.33 %) y el llenado aleatorio 19 200 (53 %). Los comandos se lanzan con `frame_tick`, al inicio del blanking (línea 480), por lo que ambos terminan antes de que empiece a dibujarse la línea 0.

**Recursos y temporización** (reportes de utilización y de timing de la implementación):

| Versión | LUTs | Registros | WNS (ns) |
|---|---|---|---|
| 80×60 (base) | 4 876 | 5 374 | 17.771 |
| 160×120 | 16 987 | 20 070 | 17.266 |

Los registros crecen porque el tablero vive en flip-flops: `grid` tiene `COLS × ROWS` bits, que pasan de 4 800 a 19 200. Además `prev_row`, `first_row`, `rand_row` y `rd_row_data` tienen `COLS` bits cada uno y pasan de 80 a 160. Eso suma 14 720 bits más, y el aumento medido es de 14 696 registros. Las LUTs crecen porque `next_row` ahora tiene 160 contadores de vecinas en lugar de 80, y los multiplexores que eligen `grid(row)` y `grid(rd_row)` seleccionan entre 120 filas de 160 bits. El WNS bajó de 17.771 ns a 17.266 ns, con un periodo de 40 ns del reloj de píxel (25 MHz). En la versión grande la ruta crítica es la habilitación que el estado de `life_core` reparte a los 160 bits de `rand_row`, y casi todo su retardo es ruteo, así que el diseño sigue cumpliendo con margen.

## Cambio 3: colores

**Qué se pidió:** cambiar la paleta de las celdas vivas, las muertas y la rejilla.

**Dónde:** `game_of_life_top.vhd`, constantes `COLOR_ALIVE`, `COLOR_DEAD` y `COLOR_GRID`.

**Antes y después:**

```vhdl
-- Antes
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"30E060";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"101418";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"000000";
```

```vhdl
-- Después
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"FFB000";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"0A1A3C";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"2A3F6E";
```

**Por qué funciona:** en la etapa 2 del pipeline de píxel, `rgb` toma una de estas tres constantes según si el píxel es rejilla, celda viva o celda muerta. Como son constantes, la síntesis solo cambia los valores fijos que entran al multiplexor de `rgb` y a los codificadores TMDS.

**Cómo se comprobó:** el monitor muestra celdas vivas ámbar sobre fondo azul marino con rejilla azul (segundo PENDIENTE del video).

**Valores elegidos:**

| Constante | Valor | Color |
|---|---|---|
| `COLOR_ALIVE` | `x"FFB000"` | ámbar |
| `COLOR_DEAD` | `x"0A1A3C"` | azul marino |
| `COLOR_GRID` | `x"2A3F6E"` | azul |

**¿Qué bits van a cada canal TMDS?** `rgb(23 downto 16)` es el rojo y entra a `enc_r`, que sale por el canal 2 (`hdmi_d_p(2)`). `rgb(15 downto 8)` es el verde y entra a `enc_g`, canal 1. `rgb(7 downto 0)` es el azul y entra a `enc_b`, canal 0, que durante el blanking también lleva hsync y vsync en sus bits de control.

## Cambio 4: regla HighLife

**Qué se pidió:** cambiar la regla de Conway por HighLife para que una celda muerta con 6 vecinas también nazca.

**Dónde:** `life_core.vhd`, función `next_row`.

**Antes y después:**

```vhdl
-- Antes
if n = 3 or (n = 2 and cur(c) = '1') then
```

```vhdl
-- Después
if n = 3 or (n = 2 and cur(c) = '1') or (n = 6 and cur(c) = '0') then
```

**Por qué funciona:** `n` es el número de vecinas vivas de la celda `c`. El término nuevo pone la celda en '1' cuando está muerta y tiene exactamente 6 vecinas; los demás casos quedan igual. En hardware solo se agrega una comparación con 6 y una compuerta por celda dentro de la lógica combinacional de `next_row`.

**Cómo se comprobó:** con KEY2 el tablero evoluciona distinto que con la regla de Conway (segundo PENDIENTE del video).

**¿Cómo quedó la condición y qué significa B36/S23?** La condición quedó como se muestra arriba. B36/S23 significa que una celda muerta nace (*born*) con 3 o 6 vecinas y una viva sobrevive (*survives*) con 2 o 3; en cualquier otro caso la celda queda muerta. `n = 3` cubre el nacimiento con 3 y la supervivencia con 3, `n = 2 and cur(c) = '1'` la supervivencia con 2, y `n = 6 and cur(c) = '0'` el nacimiento con 6.

**¿Qué diferencia se vio con el llenado aleatorio?** Partiendo del mismo llenado aleatorio, con HighLife nacen más celdas al principio porque en las zonas densas muchas celdas muertas tienen 6 vecinas: en la generación 1 quedan 6 297 celdas vivas contra 5 260 con Conway. Después la actividad se apaga antes y queda menos población estable: en la generación 1 000 quedan 308 celdas contra 835 con Conway. Con el patrón inicial también hay diferencia: el glider gun de Gosper no funciona en HighLife y se deshace en las primeras 120 generaciones sin disparar planeadores, mientras que el glider nuevo sigue avanzando porque ese patrón se comporta igual en las dos reglas.

## Cierre

El problema más difícil fue que el Vivado instalado no tenía soporte para la familia Zynq-7000, así que el proyecto no se podía sintetizar y marcaba que la parte `xc7z020clg400-2` no estaba disponible. Se resolvió agregando el dispositivo con *Add Design Tools or Devices*. Después del cambio 4, el modelo de referencia `check_life.py` ya no coincidía con el testbench porque calcula la regla de Conway. Para verificar HighLife se usó una copia del modelo con el nacimiento con 6 vecinas y el testbench con el tablero de 160×120, y las 200 generaciones coincidieron.
