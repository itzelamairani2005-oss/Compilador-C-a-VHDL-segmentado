# Compilador C a VHDL segmentado

Herramienta web de una sola página que compila un subconjunto de **C** a ensamblador
**RISC-V (RV32I)**, codifica las instrucciones en hexadecimal/binario, genera la **ROM en
VHDL** y un **testbench**, y permite visualizar el comportamiento de un **procesador
segmentado** (IF · ID · EX · MEM · WB) ciclo a ciclo.

Todo funciona en el navegador, sin instalación ni servidor: es un único archivo HTML.

## Demostración

Abre [`Compilador C a VHDL segmentado.html`](./Compilador%20C%20a%20VHDL%20segmentado.html)
en cualquier navegador moderno (Chrome, Firefox, Edge o Safari).

No requiere dependencias, compilación ni conexión a internet (solo las fuentes web son
opcionales).

## Características

- **Compilador C → RISC-V** de un subconjunto de C con validación y mensajes de error.
- **Ensamblador y codificación** hexadecimal y binaria con desglose de campos.
- **Verificación cruzada**: compara el intérprete de C, el pipeline y el emulador.
- **Generación de VHDL**: ROM `memoria_de_programa.vhd` y testbench `tb_TOP_1.vhd`
  compatibles con el proyecto de procesador segmentado (Active-HDL).
- **Simulador de pipeline** interactivo: IF · ID · EX · MEM · WB, stalls (riesgo de
  carga) y adelantamientos (forwarding), con diagrama de tiempos y navegación por ciclos.
- **Emulador integrado** paso a paso para **RISC-V**, con registros, memoria y consola,
  puntos de ruptura incluidos.
- **Salidas para herramientas externas**: archivos listos para **RARS** (RISC-V),
  **MARS** (MIPS) y **QEMU** (ARM Cortex-M3), además del proyecto completo en `.zip`.
- **Ejemplos incluidos** (Fibonacci, Collatz, factorial, MCD, burbuja, etc.) y una sección
  de casos que se rechazan con su explicación.

## Arquitecturas

- **RISC-V (RV32I)** es la arquitectura del procesador segmentado y la que se ejecuta en
  el pipeline y en el emulador integrado.
- **MIPS32** y **ARMv7-M (Thumb-2)** se generan de forma didáctica y se pueden verificar
  en sus emuladores, pero el `TOP_1` del proyecto solo ejecuta RISC-V.

## Subconjunto de C admitido

- Solo `int` de 32 bits, variables locales y arreglos unidimensionales (hasta 64 elementos).
- Estructuras de control `if`/`else`, `while` y `for`.
- Operadores aritméticos y lógicos; la multiplicación, división y módulo se resuelven por
  software (sumas y corrimientos).
- El resultado del programa se devuelve con `return` y queda en `mem[0]`.
- **No** se admite: funciones auxiliares, punteros, `float`, `char`, `switch`, `do-while`,
  `goto`, operador ternario, arreglos bidimensionales ni bibliotecas (`printf`, etc.).

## Salidas de la descarga

```
compilado_rv.zip
├─ memoria_de_programa.vhd      ROM con el programa (Active-HDL)
├─ tb_TOP_1.vhd                 Testbench del pipeline (VHDL 2008)
├─ main.c                       Código C de referencia
├─ programa_rv.s                Listado de ensamblador RISC-V
├─ programa_rv_hex.txt          Dirección, hexadecimal, binario y ensamblador
└─ emuladores/
   ├─ programa_rv_RARS.s        RISC-V para RARS
   ├─ programa_mips_MARS.asm    MIPS para MARS
   └─ programa_arm_QEMU.s       ARM Thumb-2 para QEMU / Cortex-M3
```

## Uso rápido

1. Escribe o carga un ejemplo de C y espera el mensaje **“Código aceptado”**.
2. Revisa el ensamblador, el hexadecimal y la verificación cruzada.
3. Abre **Camino de datos** para ver el pipeline ciclo a ciclo (usa ← y →).
4. Usa el **emulador** integrado para ejecutar instrucción por instrucción.
5. Descarga el `.zip` con la ROM, el testbench y los archivos para emuladores.

Para cargar la ROM en el procesador segmentado copia `memoria_de_programa.vhd` sobre
`src/memoria_de_programa.vhd` del proyecto, agrega `tb_TOP_1.vhd`, activa **VHDL 2008** y
simula con `tb_TOP_1` como *top-level*. La propia página incluye una guía paso a paso para
Active-HDL, RARS, MARS y QEMU en el botón **Ayuda**.

## Requisitos

- Navegador moderno con JavaScript habilitado.
- Opcional: Active-HDL (VHDL 2008), RARS, MARS o QEMU + GNU Arm Toolchain para ejecutar
  las salidas en herramientas externas.

## Estructura del repositorio

```
.
├─ Compilador C a VHDL segmentado.html   Aplicación completa (HTML + CSS + JS)
└─ README.md                             Este archivo
```

## Uso educativo

Proyecto pensado para el aprendizaje de compiladores, arquitectura de computadoras y
diseño digital con VHDL.
