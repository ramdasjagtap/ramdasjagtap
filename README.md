<h1 align="center">Ramdas Jagtap</h1>

<p align="center">
  I like finding out how computers work, by building them.<br>
  Mostly Verilog, FPGAs and RISC-V.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wave-dark.svg">
    <img src="assets/wave-light.svg" width="760" alt="A waveform: the clock ticks, 'curious' stays high, and 'building' goes from gates to ALU, CPU, SoC and a question mark">
  </picture>
</p>

### Latest build: [rv32im-soc](https://github.com/ramdasjagtap/rv32im-soc)

A 32-bit RISC-V microcontroller in Verilog. It started as a single-cycle CPU and now runs C programs, without an operating system, on a PYNQ-Z2 board at 50 MHz.

<p align="center">
  <a href="https://github.com/ramdasjagtap/rv32im-soc"><img src="https://raw.githubusercontent.com/ramdasjagtap/rv32im-soc/main/docs/img/ds_block_diagram.svg" width="720" alt="Block diagram of rv32im-soc: the CPU, DMA, memories, bus and peripherals"></a>
</p>

- **CPU:** five-stage RV32IM pipeline with traps and interrupts
- **Around it:** UART, timer, GPIO, SPI, I2C, PWM, ADC and DMA
- **Bootloader:** sends a new C program over UART in seconds, no new bitstream needed
- **Testing:** every block passes in simulation, and the full test suite runs on each push. The CPU, UART, bootloader, timer, GPIO, I2C and PWM also work on the board; SPI, ADC and DMA are next in line
- **Docs:** there's a [datasheet](https://github.com/ramdasjagtap/rv32im-soc/blob/main/docs/DATASHEET.md) with every register, and a [roadmap](https://github.com/ramdasjagtap/rv32im-soc/blob/main/docs/roadmap.md) of what comes next

### Earlier experiments

| Repo | What it is |
|---|---|
| [CPU](https://github.com/ramdasjagtap/CPU) | my first RISC-V processor, a single-cycle one |
| [SPI](https://github.com/ramdasjagtap/SPI) | an SPI master talking to a Winbond chip |
| [fifo](https://github.com/ramdasjagtap/fifo) | a FIFO, checked with a SystemVerilog testbench |
| [System-Verilog](https://github.com/ramdasjagtap/System-Verilog) | interfaces, monitors, memories and an arbiter |
| [100DaysOfRTL](https://github.com/ramdasjagtap/100DaysOfRTL) | one small design a day, up to day 22 so far |
| [ALU](https://github.com/ramdasjagtap/ALU) | an 8-bit ALU, built up from gates |

<details>
<summary>A few more</summary>
<br>

| Repo | What it is |
|---|---|
| [RISC-V_MYTH_workshop](https://github.com/ramdasjagtap/RISC-V_MYTH_workshop) | workshop exercises in TL-Verilog |
| [D-Flip-Flop](https://github.com/ramdasjagtap/D-Flip-Flop) | a D flip-flop and its testbench |
| [7-segment-display](https://github.com/ramdasjagtap/7-segment-display) | a counter on a Basys3 display |
| [MazeSolving-Algorithms](https://github.com/ramdasjagtap/MazeSolving-Algorithms) | a wall-follower maze solver in C |

</details>

### Toolbox

**HDLs & languages**<br>
![Verilog](https://img.shields.io/badge/Verilog-1F6FEB?style=flat)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1F6FEB?style=flat)
![TL-Verilog](https://img.shields.io/badge/TL--Verilog-1F6FEB?style=flat)
![RISC-V Assembly](https://img.shields.io/badge/RISC--V%20Assembly-1F6FEB?style=flat&logo=riscv&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

**EDA tools**<br>
![Vivado](https://img.shields.io/badge/Vivado-555555?style=flat)
![Quartus](https://img.shields.io/badge/Quartus-555555?style=flat)
![ModelSim](https://img.shields.io/badge/ModelSim-555555?style=flat)
![Icarus Verilog](https://img.shields.io/badge/Icarus%20Verilog-555555?style=flat)
![GTKWave](https://img.shields.io/badge/GTKWave-555555?style=flat)
![Yosys](https://img.shields.io/badge/Yosys-555555?style=flat)

**Hardware**<br>
![PYNQ-Z2](https://img.shields.io/badge/PYNQ--Z2%20(Zynq--7020)-0E7C3A?style=flat)
![Basys3](https://img.shields.io/badge/Basys3%20(Artix--7)-0E7C3A?style=flat)
![DE0-Nano](https://img.shields.io/badge/DE0--Nano%20(Cyclone%20IV)-0E7C3A?style=flat)
![DE10-Lite](https://img.shields.io/badge/DE10--Lite%20(MAX%2010)-0E7C3A?style=flat)

---

<p align="center">
  Happy to talk about RTL, RISC-V and FPGAs.<br>
  <a href="mailto:ramdasjagtap2002@gmail.com">ramdasjagtap2002@gmail.com</a>
</p>
