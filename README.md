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

### From idea to board

| Step | What I use |
|---|---|
| **Design** it | Verilog, SystemVerilog, TL-Verilog |
| **Simulate** it | Icarus Verilog, ModelSim, and GTKWave for the waveforms |
| **Synthesize** it | Vivado, Quartus, Yosys |
| **Run** it | PYNQ-Z2 (Zynq-7020), Basys3 (Artix-7), DE0-Nano (Cyclone IV), DE10-Lite (MAX 10) |
| **Program** it | C and RISC-V assembly, with Python for the scripts around it |

---

<p align="center">
  Always happy to talk RTL, RISC-V, or why the timing didn't close.<br>
  <a href="mailto:ramdasjagtap2002@gmail.com">ramdasjagtap2002@gmail.com</a>
</p>
