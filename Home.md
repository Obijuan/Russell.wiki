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

# Reglas de construcción de circuitos

* [Regla K: Circuitos constantes](https://github.com/Obijuan/Russell/wiki/Regla-K:-Circuitos-constantes)
