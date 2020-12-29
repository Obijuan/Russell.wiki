Cimientos de los circuitos digitales en FPGAs libres

# Introducción

* Asunciones iniciales
  * Todos los circuitos tienen al menos **una salida**, que irá conectada a un **pin físico** de la FPGA. O dicho de otro modo: si no hay al menos una salida hacia el exterior, no se considera que es un circuito útil

* Alfabeto:
  * Constantes: 0,1  
  * Entradas: I0, I1: constantes que indican valores provenientes de pines de entrada
  * Operador NOT: ¬
  * Opeardor AND: ⋀
  * Operador OR: V
  * Variables de circuito: φ, ψ

# Regla K: Circuitos constantes

* **Regla**: Los circuitos constantes, 0 y 1, son **circuitos válidos**

## Circuito constante 0

* **Descripción**: Circuito que saca 0 a su salida, todo el tiempo
* **Notación formal**: 0
* **Representación gráfica del circuito**:

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-0.png)

* **Implementación en verilog**: (en bloque de icestudio)

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-0-verilog.png)

* **Código verilog**

```verilog
assign q = 1'b0;
```

## Circuito constante 1

* **Descripción**: Circuito que saca 1 a su salida, todo el tiempo
* **Notación formal**: 1
* **Representación gráfica del circuito**:

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-1.png)

* **Implementación en verilog**: (en bloque de icestudio)

![](https://github.com/Obijuan/Russell/raw/main/wiki/Rule-K/circuit-1-verilog.png)

* **Código verilog**

```verilog
assign q = 1'b1;
```

* Pruebas en la placa **Alhambra II**. Circuito: [02-bit-1.ice](https://github.com/FPGAwars/iceK/raw/main/examples/TESTs/bits/Alhambra-II/02-bit-1.ice)

(Foto)

## Colecciones

* [iceK](https://github.com/FPGAwars/iceK): Definición de las constantes 0 y 1. Ejemplos de los circuitos constantes

