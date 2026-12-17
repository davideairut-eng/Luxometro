# Nombre del proyecto

> Luxometro: sistema embebido de medición y visualización de iluminancia ambiental

![Foto del dispositivo](fotos/principal.jpeg)

**Trabajo Final Integrador · Electrónica Aplicada II**
Ingeniería Electrónica · UTN Facultad Regional Córdoba · Cohorte 2026

## Integrantes

| Nombre | GitHub |
|---|---|
| Salas, Joaquin | [@usuario](https://github.com/usuario) |
| Vega, Tomas| [@usuario](https://github.com/usuario) |
| Zacco, Facundo | [@usuario](https://github.com/usuario) |
| Airut, David | [@usuario](https://github.com/usuario) |

## Descripción

El objetivo es diseñar e implementar de un sistema embebido de medición y visualización de iluminancia ambiental en el rango de 10 lx a 100 lx utilizando un microcontrolador STM32F103C8T6 , integrando una cadena de acondicionamiento analógico activo con amplificadores operacionales para maximizar el rango dinámico del conversor analógico-digital de 12 bits.

![Foto del dispositivo](fotos/cuadro.jpeg)

## Componentes utilizados

| Parámetro | Valor de diseño | Valor medido |
|---|---|---|
| Ej.: Ganancia de tensión | 40 dB | 39,2 dB |
| Ej.: Ancho de banda (-3 dB) | 20 Hz – 20 kHz | 18 Hz – 22 kHz |
| Ej.: Potencia de salida | 20 W sobre 8 Ω | 18,5 W |

## Diseño

- Topología elegida y por qué.
- Cálculos principales (o referencia a la sección del informe).
- Componentes clave: por ejemplo TL072, LM317, TIP142/TIP147.

## Calculo de Lux

## Simulación

Herramienta usada (por ejemplo LTspice) y resultados principales. Los archivos están en [`simulaciones/`](simulaciones/).

## Demo

[Video del dispositivo funcionando](https://youtube.com/...)

## Informe técnico

[Informe final (PDF)](informe/informe-tfi.pdf)

## Estructura del repositorio

```text
simulaciones/   Archivos de simulación (.asc, etc.)
hardware/       Esquemático y PCB (KiCad u otro)
firmware/       Código, si el proyecto lo tiene
informe/        Informe técnico final en PDF
fotos/          Fotos del prototipo y de las mediciones
```
