# Contenido

* [Descripción](#descripci%C3%B3n)  
* [Circuito constante 0](#circuito-constante-0)  
* [Circuito constante 1](#circuito-constante-1)  
* [Circuito constante k](#circuito-constante-k)  

## Descripción

* **Regla K**: Los circuitos constantes 0, 1 y k son **circuitos válidos**
* **Colección**: [iceK](https://github.com/FPGAwars/iceK): Definición de las constantes 0 y 1. Ejemplos de los circuitos constantes

## Circuito constante 0

* **Descripción**: Circuito que saca 0 a su salida, todo el tiempo
* **Notación formal**: 0
* **Representación gráfica del circuito**:

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-0-1.png)

* **Implementación en verilog**: (en bloque de icestudio)

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-0-verilog.png)

* **Código verilog**

```verilog
assign q = 1'b0;
```

* **Circuito de pruebas**: Al cargarlo en la FPGA se saca un 0 por el pin LED7, lo que hace que el **LED 7** esté **apagado** todo el rato. 
**Fichero**: [01-bit-0.ice](https://github.com/FPGAwars/iceK/raw/main/examples/TESTs/bits/Alhambra-II/01-bit-0.ice)
![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-0.png)

Este es el resultado al probarlo en la placa **Alhambra II**: El LED7 debe estar apagado  

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-0-2.png)

## Circuito constante 1

* **Descripción**: Circuito que saca 1 a su salida, todo el tiempo
* **Notación formal**: 1
* **Representación gráfica del circuito**:

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-1-1.png)

* **Implementación en verilog**: (en bloque de icestudio)

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-1-verilog.png)

* **Código verilog**

```verilog
assign q = 1'b1;
```

* **Circuito de pruebas**: Al cargarlo en la FPGA se saca un 1 por el pin LED7, lo que hace que el **LED 7** esté **encendido** todo el rato. 
**Fichero**: [02-bit-1.ice](https://github.com/FPGAwars/iceK/raw/main/examples/TESTs/bits/Alhambra-II/02-bit-1.ice)

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-1.png)

Este es el resultado al probarlo en la placa **Alhambra II**: El LED7 debe estar **encendido**  

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-1-02.png)

## Circuito constante k

* **Descripción**: Circuito que saca la **constante binaria k** (0/1) por su salida, todo el tiempo
* **Notación formal**: k
* **Representación gráfica del circuito**:

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-k-1.png)

* **Implementación en verilog**: (en bloque de icestudio)

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-k-verilog.png)

* **Código verilog**

```verilog
localparam VALUE = 1;
assign k = VALUE;
```
* **Circuito de pruebas**: Al cargarlo en la FPGA se saca un 1 por el pin LED7, lo que hace que el **LED 7** esté **encendido** todo el rato. Este valor 1 se ha introducido como un **parámetro** del **circuito k**. **Fichero**: [03-generic-bit.ice](https://github.com/FPGAwars/iceK/raw/main/examples/TESTs/bits/Alhambra-II/03-generic-bit.ice)

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-k-2.png)


