# Luxometro

> Luxometro: sistema embebido de medición y visualización de iluminancia ambiental

![Foto del dispositivo](fotos/principal1.jpeg)

**Trabajo Final Integrador · Electrónica Aplicada II**
Ingeniería Electrónica · UTN Facultad Regional Córdoba · Cohorte 2026

## Integrantes

| Nombre | 
|---|
| Salas, Joaquin |
| Vega, Tomas| 
| Zacco, Facundo | 
| Airut, David | 

## Descripción

El objetivo es diseñar e implementar de un sistema embebido de medición y visualización de iluminancia ambiental en el rango de 10 lx a 100 lx utilizando un microcontrolador STM32F103C8T6 , integrando una cadena de acondicionamiento analógico activo con amplificadores operacionales para maximizar el rango dinámico del conversor analógico-digital de 12 bits.

![Foto del dispositivo](fotos/cuadro.jpg)

## Componentes utilizados

| Componentes principales | 
|---|
| LDR GL5528|
|TL431 (referencia de tensión)| 
| TL084 (amplificador operacional cuádruple con entrada JFET) | 
|BluePill (STM32F103C8T6)|
|Display LCD 16×2 (controlador HD44780)|

## Diseño

![Foto del dispositivo](fotos/esq.jpg)
![Foto del dispositivo](fotos/pcb.jpg)

## Calculo de Lux
La iluminancia E es el flujo luminoso que llega por unidad de superficie: E = Φ/A,
en lux (1 lx = 1 lm/m2). El rango de trabajo, hasta 800 lx, va desde una habitación en
penumbra hasta un puesto de trabajo muy iluminado (una oficina suele tener unos
500 lx).
Para determinar cuánta luz hay (en **lux**), el sistema mide tres voltajes en simultáneo y los transforma en cuentas digitales: la señal acondicionada que llega al microcontrolador ($N_{ADC}$), el voltaje de offset o "cero" ($N_{OFF}$) y el voltaje de referencia fijo ($N_{REF}$).

Como el circuito analógico modifica la señal original del sensor para poder medirla correctamente, el cálculo matemático simplemente **deshace esos pasos hacia atrás**:

1. **Recuperar la señal original del sensor:**  
   Antes de medirla, el circuito le resta un valor fijo ($N_{OFF}$) y la multiplica por 3 para amplificarla. Para volver al valor original se realiza la operación inversa:

   $$N_{LDR} = \frac{N_{ADC}}{3} + N_{OFF}$$

2. **Calcular la resistencia del sensor de luz (LDR):**  
   El sensor es una resistencia que disminuye su valor al recibir más luz. Forma un divisor de tensión junto con una resistencia fija ($R_4 = 7500\ \Omega$) alimentado por la referencia ($N_{REF}$). Despejando su resistencia en función de las cuentas:

   $$R_{LDR} = R_4 \left(\frac{N_{REF}}{N_{LDR}} - 1\right)$$

   > **Ventaja (medición ratiométrica):** al dividir un valor medido por otro ($N_{REF} / N_{LDR}$), cualquier pequeña variación en el voltaje de alimentación o en la tolerancia de la referencia se cancela sola y no afecta el resultado.

3. **Convertir resistencia a lux:**  
   Por último, se aplica la ley de potencia propia del fotorresistor GL5528, usando su resistencia típica a $10\text{ lux}$ ($R_{10} = 15000\ \Omega$) y su factor de sensibilidad ($\gamma = 0.6$):

   $$E = 10 \cdot \left(\frac{R_{10}}{R_{LDR}}\right)^{1/\gamma}$$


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
