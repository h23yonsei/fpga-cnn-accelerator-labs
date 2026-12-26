# UART Loopback

A PC sends a 128×128 grayscale image over UART to an Arty S7-50, which stores it in block RAM and
sends it back, so the PC can compare every pixel.

`rtl/memory_control.v` is the part written for this assignment. It stores the received bytes and,
when told to, sends them back in order after an extra 0x00 byte.

Since the course submission, two faults were fixed. The first pixel was lost on the board, and the
byte counters were one bit too narrow to reach 16,384.

## Course files

- Provided: the UART (`uart_*.v`), `clock_divider.v`, `meta_harden.v`, `reset_bridge.v`,
  `posedge_detector.v` and `negedge_detector.v` in `rtl/`. The course's test photo is replaced by a
  pattern, `host/images/testpattern.png`.
- Built on course versions: `constraints/arty_s7.xdc`, `rtl/top_loopback.v`, `tb/tb_loopback.v`,
  `tb/tester_loopback.v`, `host/uart_loopback.ipynb` and the port list of `rtl/memory_control.v`.

## Simulation and build

```bash
python tools/run_sims.py 06
vivado -mode batch -nojournal -source tools/build_hw.tcl -tclargs uart
```

`tb_loopback` sends 100 bytes through the UART. `tb_memory_control` runs all 16,384 without it.

This version has not been on a board yet. `host/uart_loopback.ipynb` describes the test.
