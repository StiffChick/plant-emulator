![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Plant Emulator: emulador de planta de primer orden en silicio

Proyecto del IEEE Open Silicon Bootcamp 2026 (Tiny Tapeout, GF 26c).

- [Documentación del proyecto](docs/info.md)

## Qué hace

Emula en hardware un sistema de primer orden, el equivalente de un RC pasivo:

    y[n+1] = y[n] + (x[n] - y[n]) / 2^k      con k = 1..8

El chip genera su propio escalón, así que no necesita generador de funciones. La respuesta sale en 8 bits por `uo_out`, y se puede comparar contra MATLAB (`step`, `c2d`).

## Pines principales

- `ui[2:0]`: K (constante de tiempo)
- `ui[3]`: escalón manual
- `ui[7:4]`: velocidad de muestreo
- `uio[1:0]`: amplitud del escalón
- `uo[7:0]`: respuesta y

## Autora

Fatima Hernandez, Ingeniería Mecatrónica, ITAP.

## Qué es Tiny Tapeout

Tiny Tapeout es un proyecto educativo que facilita fabricar diseños digitales y analógicos en un chip real. Más información en https://tinytapeout.com.
