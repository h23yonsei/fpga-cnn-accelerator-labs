# FPGA Accelerator Labs

[![checks](https://github.com/h23yonsei/fpga-cnn-accelerator-labs/actions/workflows/checks.yml/badge.svg)](https://github.com/h23yonsei/fpga-cnn-accelerator-labs/actions/workflows/checks.yml)

Nine Verilog labs that lead from a decoder to a CNN accelerator for handwritten digits. They are the
assignments of EEE3551 Intelligent System Design and Applications at Yonsei University, Spring 2025.
Labs 07–09 were team projects with Jaesik Jang and Junhee Cho.

- **A CNN at 100 MHz:** lab 09 runs entirely in programmable logic and meets timing on a Zynq-7020.
  In simulation, its predictions for 30 images match a golden model that reproduces the course's
  reference logits exactly on all 10,000 images.
- **21 testbenches** pass, each checked automatically, and GitHub runs them on every push.
- **Run on boards in the course:** labs 02, 03 and 06–09. The corrected versions here have not been
  on a board yet.

## Labs

| | Lab | Target | Provided by the course |
| --- | --- | --- | --- |
| 01 | [74LS138 Decoder](01-decoder-74ls138/) | Simulation | Testbench |
| 02 | [Counter and FSM Controller](02-counter-and-fsm/) | Arty S7-50 | – |
| 03 | [Vending Machine](03-vending-machine/) | Arty S7-50 | Constraints, port list |
| 04 | [Memory Controllers](04-memory-controller/) | Simulation | SRAM model, top levels, testbenches, RAM initialization file, port lists |
| 05 | [FIFO and Line Buffer](05-fifo-line-buffer/) | Simulation | FIFO, testbenches, line buffer skeleton |
| 06 | [UART Loopback](06-uart-loopback/) | Arty S7-50 | Constraints, UART and helper modules, top-level skeleton, testbench, host notebook, port list |
| 07 | [AXI Custom IP](07-axi-custom-ip/) | PYNQ-Z2 | Memory controller, top level, answer file, notebook skeleton |
| 08 | [Sobel Edge Filter](08-sobel-filter/) | PYNQ-Z2 | Constraints, host notebook, test image |
| 09 | [CNN Accelerator](09-cnn-accelerator/) | PYNQ-Z2 | Constraints, trained weights, MNIST images, reference logits |

## Results

Vivado 2022.1, 100 MHz clock, on the PYNQ-Z2's Zynq-7020:

| Design | LUTs | FFs | BRAM tiles | DSPs | Worst setup slack (ns) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 07 memory controller, system | 6,301 | 7,554 | 5 | 0 | +2.327 |
| 08 Sobel filter, system | 6,524 | 7,514 | 11.5 | 0 | +1.224 |
| 09 CNN core, out of context | 7,811 | 11,497 | 31.5 | 174 | +0.839 |
| 09 CNN, system | 20,517 | 22,811 | 31.5 | 174 | +0.373 |

The system rows include the processor's support logic, the AXI interconnect and, in labs 07 and 08,
a logic analyzer. Labs 02, 03 and 06 also meet timing, on the Arty S7-50. The reports are in each
lab's `reports/`.

## Running it

```bash
python tools/run_sims.py    # all testbenches, or only some labs: run_sims.py 08 09

vivado -mode batch -nojournal -source tools/build_hw.tcl -tclargs <counter|fsm|vending|uart|cnn>
vivado -mode batch -nojournal -source tools/build_bd.tcl -tclargs <axi|sobel|cnn>
```

The simulations need Python 3, NumPy, and Vivado or Icarus Verilog 12 on the `PATH`. The
builds need Vivado 2022.1 and write to `build/`: `build_hw.tcl` a single design, `build_bd.tcl` the
complete system of lab 07, 08 or 09.

## Credits and license

The labs table lists what the course provided. Seven testbenches, lab 08's FIFO, line buffer and
top level, and the notebooks of labs 06 and 07 are built on its versions, the AXI register IPs on
Vivado's AXI4-Lite template, and lab 02's pin files on Digilent's. Seven of lab 06's modules
(`uart_*.v`, `meta_harden.v` and `reset_bridge.v`) and both `pynq_z2.xdc` files carry Xilinx
copyright notices.

The work written here is released under the [MIT License](LICENSE). The course-provided material
remains the course's.
