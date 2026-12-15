# After the War MSX2 — parche v15

Parche que convierte la cinta MSX1 original de *After the War* (Dinamic, 1989) en una
**MegaROM de 512 KB para MSX2**, con gráficos nuevos en Screen 5 y un final nuevo.

El parche **no incluye el juego**: hacen falta las dos caras de la cinta original, en `.cas` o en `.tsx`.

![Portada y presentación](captura_v15.png)

## Qué hace falta

Las **dos caras** de una de las cintas de esta tabla (nombres TOSEC): o los dos `.cas` o los dos
`.tsx` de una misma edición. Con otro volcado el parche no se aplica, porque el formato BPS
comprueba el CRC32 del original.

| Fichero | Bytes | SHA-1 | CRC32 |
|---|---:|---|---|
| `After the War (1989)(Dinamic Software)(es)(Side A)[RUN'CAS-'].cas` | 47 886 | `ac724291c33126b5617f47201c4372eec06eff05` | `07c5cb2c` |
| `After the War (1989)(Dinamic Software)(es)(Side B)[RUN'CAS-'].cas` | 48 111 | `10bdf6556de15766c2969cc6afca264a4880f5d6` | `2e254e97` |
| `After the War (1989)(Dinamic Software)(ES)(Side A)[!][RUN'CAS-'][v0.8.1b].tsx` | 48 254 | `82ba0195fade2d8b0716ff03bf396269972e3576` | `5297a7c0` |
| `After the War (1989)(Dinamic Software)(ES)(Side B)[!][RUN'CAS-'][v0.8.1b].tsx` | 48 461 | `47fe6fef4508c74fe51d935ff8d7e7b93c59413e` | `a9d8b5dc` |
| `After the War (1989)(Dinamic)(Jewel)(ES)(Side A)[!][RUN'CAS-'][v0.8.5b].tsx` | 190 874 | `b8c62875f43a52f6fbfbc3b82613be8b078ed47b` | `4f82d5a8` |
| `After the War (1989)(Dinamic)(Jewel)(ES)(Side B)[!][RUN'CAS-'][v0.8.5b].tsx` | 48 451 | `e68b35799a105ce634c8783b8cfd29669e13c98c` | `3551e023` |
| `After the War (1989)(Dinamic-Ibsa)(Jewel)(ES)(Side A)[!][RUN'CAS-'][v0.8.5b].tsx` | 48 228 | `2e4e2b55e775115f5bac9d78e82d9b9206991f91` | `8ea49578` |
| `After the War (1989)(Dinamic-Ibsa)(Jewel)(ES)(Side B)[!][RUN'CAS-'][v0.8.5b].tsx` | 48 453 | `1845780eb83a9c4d8481f2fdb8370b643bcf8d6f` | `ab985a6b` |
| `After The War (1989)(Dinamic)(EU)(en)(Side A)[!][RUN'CAS-'][v0.8.5b].tsx` | 48 216 | `d9f660fcb38de5d8fbc54ac8ec12a00c9fca46ab` | `11451a81` |
| `After The War (1989)(Dinamic)(EU)(en)(Side B)[!][RUN'CAS-'][v0.8.5b].tsx` | 48 441 | `847918476731c08af78197712d1d2a75442a74fe` | `34220ffd` |

Hay un parche para cada edición. Todos dan la misma ROM:

| Parche | Se aplica a |
|---|---|
| `after_the_war_msx2_v15_cas.bps` | los dos `.cas` (Dinamic Software), la cara A y detrás la B |
| `after_the_war_msx2_v15_tsx.bps` | los dos `.tsx` de Dinamic Software `[v0.8.1b]` |
| `after_the_war_msx2_v15_tsx_jewel.bps` | los dos `.tsx` de Dinamic (Jewel) |
| `after_the_war_msx2_v15_tsx_ibsa.bps` | los dos `.tsx` de Dinamic-Ibsa (Jewel) |
| `after_the_war_msx2_v15_tsx_en.bps` | los dos `.tsx` de la edición europea (EU, en inglés) |

Para jugar con joystick hay un parche opcional: ver [Extra: jugar con joystick](#extra-jugar-con-joystick).

Con la cinta en inglés la ROM sale igual que con las otras, con los textos en castellano.

## Cómo aplicarlo

### Con PatchFX

[PatchFX](https://github.com/MSXFX/PatchFX), del mismo GitHub (macOS y Windows), admite
varios ficheros de origen y los junta él mismo: no hace falta unir las caras antes. Se le dan
el `.bps` y las dos caras, **la A y detrás la B**.

En la versión de línea de órdenes (`patchfx` en macOS, `patchfx-cli.exe` en Windows), por ejemplo
con los `.cas` o con los `.tsx` de Dinamic Software:

```sh
patchfx apply after_the_war_msx2_v15_cas.bps "After the War (1989)(Dinamic Software)(es)(Side A)[RUN'CAS-'].cas" "After the War (1989)(Dinamic Software)(es)(Side B)[RUN'CAS-'].cas" -o after_the_war_msx2_v15.rom
patchfx apply after_the_war_msx2_v15_tsx.bps "After the War (1989)(Dinamic Software)(ES)(Side A)[!][RUN'CAS-'][v0.8.1b].tsx" "After the War (1989)(Dinamic Software)(ES)(Side B)[!][RUN'CAS-'][v0.8.1b].tsx" -o after_the_war_msx2_v15.rom
```

Con las otras ediciones es igual, con su parche y sus dos caras. `patchfx check` con los mismos
ficheros dice si son los que espera el parche. En la versión con ventana se añaden las dos caras
en ese orden.

### Con el script incluido

Hace falta Python 3; no hay que instalar nada más. Se le pasan las dos caras y el script las
junta. Da igual el orden.

```sh
python3 parche_bps.py aplica after_the_war_msx2_v15_cas.bps after_the_war_msx2_v15.rom "After the War (1989)(Dinamic Software)(es)(Side A)[RUN'CAS-'].cas" "After the War (1989)(Dinamic Software)(es)(Side B)[RUN'CAS-'].cas"
```

Con los `.tsx` de la edición europea, por ejemplo:

```sh
python3 parche_bps.py aplica after_the_war_msx2_v15_tsx_en.bps after_the_war_msx2_v15.rom "After The War (1989)(Dinamic)(EU)(en)(Side A)[!][RUN'CAS-'][v0.8.5b].tsx" "After The War (1989)(Dinamic)(EU)(en)(Side B)[!][RUN'CAS-'][v0.8.5b].tsx"
```

En Windows suele ser `python` o `py` en vez de `python3`. Si las caras no son las de la tabla,
el script lo dice y no genera nada.

### Con Flips, beat o Rom Patcher JS

Estos programas solo admiten un fichero de origen, así que primero hay que juntar las dos caras
en uno, **la A y detrás la B**. Las órdenes se escriben en la carpeta donde están las caras.
Por ejemplo, con los `.cas`:

**Windows** (en la consola, `cmd`):

```
copy /b "After the War (1989)(Dinamic Software)(es)(Side A)[RUN'CAS-'].cas" + "After the War (1989)(Dinamic Software)(es)(Side B)[RUN'CAS-'].cas" after_AB.cas
```

**macOS / Linux** (en el terminal):

```sh
cat "After the War (1989)(Dinamic Software)(es)(Side A)[RUN'CAS-'].cas" "After the War (1989)(Dinamic Software)(es)(Side B)[RUN'CAS-'].cas" > after_AB.cas
```

Con los `.tsx` es igual, con las dos caras de la edición que se tenga (`after_AB.tsx`). Después:

- **Rom Patcher JS** (en el navegador): en *ROM file* elegir `after_AB.cas` (o `.tsx`), en
  *Patch file* el `.bps` de esa edición, y pulsar *Apply patch*.
- **Flips**: *Apply Patch*, elegir el `.bps`, luego `after_AB.cas` (o `.tsx`) y guardar la
  salida como `after_the_war_msx2_v15.rom`.

Si el programa dice que el CRC no coincide, las caras no son las de la tabla, se ha elegido el
parche de otra edición o se han juntado en orden B, A.

El fichero juntado debe tener estos datos:

| Juntado (A + B) | Parche | Bytes | SHA-1 | CRC32 |
|---|---|---:|---|---|
| `.cas` Dinamic Software | `_cas.bps` | 95 997 | `59d186ccf9953c7e74e010b9ba052a9b10d16bcf` | `612505a7` |
| `.tsx` Dinamic Software `[v0.8.1b]` | `_tsx.bps` | 96 715 | `344c5f35fa8a6c68824d6d0517eaf82611a7b385` | `def6d788` |
| `.tsx` Dinamic (Jewel) | `_tsx_jewel.bps` | 239 325 | `639f1118f823da225f98e914ac2246005cf260dd` | `7a873257` |
| `.tsx` Dinamic-Ibsa (Jewel) | `_tsx_ibsa.bps` | 96 681 | `1f5ec3fd3571bbd01c14499049f4027916f13d36` | `c7e94aeb` |
| `.tsx` EU (en) | `_tsx_en.bps` | 96 657 | `0cfd5ddf1155deda377a880ebebc2a3425b5e40e` | `33cc7742` |

### La ROM que sale

Debe ser esta, con cualquiera de los parches:

| | |
|---|---|
| Fichero | `after_the_war_msx2_v15.rom` (524 288 bytes) |
| SHA-1 | `4fa8d6fc024da9ed4847764800b72f3d657c51e7` |
| CRC32 | `563d2ef6` |
| SHA-256 | `457b7fe20b7775a022dc0c416da14ce32ad590296cb4a7e4b33c8dcbcb875b96` |

### Por qué BPS y no IPS

La ROM no se parece byte a byte a la cinta, porque el código del juego va en otras posiciones.
Un IPS solo puede escribir bytes, así que ocuparía más de 500 KB con todo el juego dentro. El
BPS copia esos trozos de la cinta de quien lo aplica: cada parche ocupa unos 225 KB.

## Extra: jugar con joystick

Parche opcional, `joystick/after_the_war_msx2_v15_joy.ips`. Se aplica **encima de la ROM que
sale del parche normal** (`after_the_war_msx2_v15.rom`), con Flips, Rom Patcher JS, PatchFX o
cualquier programa de IPS. Con el joystick 1:

- El disparo (botón A o B) vale para seguir en la portada, saltar la presentación y seguir tras
  el GAME OVER y el TO BE CONTINUED.
- En el menú del principio, el botón A elige la parte I y el botón B la parte II.
- En el menú de cada parte, el disparo (o la tecla 3) elige el joystick sin preguntar teclas y
  empieza la partida: botón A golpe (en la parte II, disparo) y botón B patada (en la parte II,
  agacharse). La pausa (P) y volver a empezar (ESC) siguen en el teclado.
- Las esperas vuelven al soltar el disparo, para que no se cuele en la pantalla siguiente.
- La clave de la parte II se sigue escribiendo con el teclado.

| ROM que sale | Bytes | SHA-1 | CRC32 | SHA-256 |
|---|---:|---|---|---|
| `after_the_war_msx2_v15_joy.rom` | 524 288 | `678eb9dba060ab8f392b8fbb935fdb390e6e6258` | `e975ed98` | `60244cdbd8f03acf8e72bef816ede7653e3be268f0fd3150ba1ae49d44d7a38b` |

## La ROM

- **MegaROM con mapper Konami SCC**, de 512 KB. El SCC solo se usa como mapper y el sonido
  es el PSG. En emuladores, elegir el mapper *Konami SCC* si no lo detectan solo.
- Necesita **MSX2 con 128 KB de VRAM**.
- Probada en openMSX (Philips NMS 8245, 50 Hz). Una versión anterior se probó también en
  turboR (Panasonic FS-A1GT); la v15 todavía no.

## Cómo se juega

Al arrancar sale la portada; con ESPACIO se pasa a la presentación, y con ESPACIO otra vez se
salta. Después, el menú: **1** para la parte I, **2** para la parte II. La parte II pide la
clave que da la parte I al acabarla, como en la cinta.

Teclas por defecto (en la cinta eran Q A O P, ESPACIO, GRAPH, H y ESC):

| Tecla | Parte I | Parte II |
|---|---|---|
| Cursores | moverse | moverse |
| M | golpe | disparo |
| N | patada | agacharse |
| P | pausa | pausa |
| ESC | volver a empezar | volver a empezar |

El menú del juego permite también redefinir las teclas o usar joystick, como en la cinta.

## Novedades frente a la cinta MSX1

- **Portada nueva** en Screen 8 antes de la presentación.
- **Presentación** de la versión de disco, redibujada en Screen 5, con su música por el PSG.
- **Menú** en Screen 5 con las letras de las dos partes.
- **Gráficos MSX2 en Screen 5** (16 colores por píxel) en las dos partes:
  - parte I: decorado, héroe, enemigos, disparos, explosiones, rótulos y marcador nuevo;
  - parte II: decorado, figuras (derechas y espejadas), impactos y marcador nuevo.

  La lógica del juego es la de la cinta.

  ![Partes I y II](captura_juego_v15.png)
- **Doble búfer**: sin parpadeos al mover las figuras, con el cambio de página sincronizado con
  la interrupción y a ritmo fijo (parte I al ritmo del original).
- **Final nuevo** al acabar la parte II.
- **Carga** desde la ROM, sin las esperas de la cinta.

## Créditos

- Juego original: *After the War*, © 1989 Dinamic Software. Programa: Enrique Cervera.
  Versión MSX: Marcos Jourón. Gráficos: Snatcho.
- Gráficos MSX2: Guantxip.
- Port: FX, con ayuda de Claude (Anthropic).
