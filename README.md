<h1 align="center">Hey, I'm Ramdas 👋</h1>

<p align="center">
  I like building hardware, mostly digital logic in Verilog and SystemVerilog,<br>
  and then getting it to actually run on an FPGA. I started out with gates and a small ALU,<br>
  and somewhere along the way ended up building a RISC-V microcontroller that runs C.
</p>

<p align="center">
  <a href="mailto:ramdasjagtap2002@gmail.com"><img src="https://img.shields.io/badge/Email-ramdasjagtap2002%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

- 🔧 Usually found staring at waveforms or waiting for Vivado to finish
- 🧠 Into computer architecture, FPGAs and chip design
- 💬 Always happy to talk RTL, RISC-V, or why the timing didn't close

---

### 🚀 Latest build: [rv32im-soc](https://github.com/ramdasjagtap/rv32im-soc)

A 32-bit RISC-V microcontroller in Verilog. It started as a single-cycle CPU and now runs C programs, without an operating system, on a PYNQ-Z2 board at 50 MHz.

<p align="center">
  <a href="https://github.com/ramdasjagtap/rv32im-soc"><img src="https://raw.githubusercontent.com/ramdasjagtap/rv32im-soc/main/docs/img/ds_block_diagram.svg" width="720" alt="Block diagram of rv32im-soc: the CPU, DMA, memories, bus and peripherals"></a>
</p>

- **CPU:** five-stage RV32IM pipeline with traps and interrupts
- **Around it:** UART, timer, GPIO, SPI, I2C, PWM, ADC and DMA
- **Bootloader:** sends a new C program over UART in seconds, no new bitstream needed
- **Testing:** every block passes in simulation, and the full test suite runs on each push. The CPU, UART, bootloader, timer, GPIO, I2C and PWM also work on the board; SPI, ADC and DMA are next in line
- **Docs:** there's a [datasheet](https://github.com/ramdasjagtap/rv32im-soc/blob/main/docs/DATASHEET.md) with every register, and a [roadmap](https://github.com/ramdasjagtap/rv32im-soc/blob/main/docs/roadmap.md) of what comes next

### 🌱 Things I've been learning with

Mostly practice projects, picked up while learning digital design. Nothing fancy, but they work!

| Repo | What I tried |
|---|---|
| [CPU](https://github.com/ramdasjagtap/CPU) | my first go at a RISC-V processor, a single-cycle one |
| [SPI](https://github.com/ramdasjagtap/SPI) | an SPI master talking to a Winbond chip |
| [System-Verilog](https://github.com/ramdasjagtap/System-Verilog) | SystemVerilog practice: interfaces, monitors, memories and an arbiter |
| [fifo](https://github.com/ramdasjagtap/fifo) | a FIFO, checked with a SystemVerilog testbench |
| [100DaysOfRTL](https://github.com/ramdasjagtap/100DaysOfRTL) | one small design a day (got to day 22 so far!) |
| [ALU](https://github.com/ramdasjagtap/ALU) | an 8-bit ALU, built up from gates |
| [RISC-V_MYTH_workshop](https://github.com/ramdasjagtap/RISC-V_MYTH_workshop) | exercises from a RISC-V workshop, in TL-Verilog |
| [D-Flip-Flop](https://github.com/ramdasjagtap/D-Flip-Flop) | a D flip-flop, plus a testbench to poke at it |
| [7-segment-display](https://github.com/ramdasjagtap/7-segment-display) | a counter on a Basys3 board's 7-segment display |
| [MazeSolving-Algorithms](https://github.com/ramdasjagtap/MazeSolving-Algorithms) | a wall-follower maze solver in C |

### 🧰 Toolbox

**HDLs & languages**
![Verilog](https://img.shields.io/badge/Verilog-1F6FEB?style=flat)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1F6FEB?style=flat)
![TL-Verilog](https://img.shields.io/badge/TL--Verilog-1F6FEB?style=flat)
![RISC-V Assembly](https://img.shields.io/badge/RISC--V%20Assembly-1F6FEB?style=flat&logo=riscv&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

**EDA tools**
![Vivado](https://img.shields.io/badge/Vivado-555555?style=flat)
![Quartus](https://img.shields.io/badge/Quartus-555555?style=flat)
![ModelSim](https://img.shields.io/badge/ModelSim-555555?style=flat)
![Icarus Verilog](https://img.shields.io/badge/Icarus%20Verilog-555555?style=flat)
![GTKWave](https://img.shields.io/badge/GTKWave-555555?style=flat)
![Yosys](https://img.shields.io/badge/Yosys-555555?style=flat)

**Hardware**
![PYNQ-Z2](https://img.shields.io/badge/PYNQ--Z2%20(Zynq--7020)-0E7C3A?style=flat)
![Basys3](https://img.shields.io/badge/Basys3%20(Artix--7)-0E7C3A?style=flat)
![DE0-Nano](https://img.shields.io/badge/DE0--Nano%20(Cyclone%20IV)-0E7C3A?style=flat)
![DE10-Lite](https://img.shields.io/badge/DE10--Lite%20(MAX%2010)-0E7C3A?style=flat)
