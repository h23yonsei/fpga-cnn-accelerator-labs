# AXI Custom IP

A memory controller packaged as a custom IP for the PYNQ-Z2. Software on the Zynq's processor loads
data into one memory over AXI, starts the controller and reads the result from another.

```text
processor ↔ AXI SmartConnect ↔ AXI BRAM controller ↔ sram1 (256 × 16-bit) → memory_ctrlr
                             ↔ AXI BRAM controller ↔ sram2 (192 × 32-bit) ← memory_ctrlr
                             ↔ csr (start, done)                          ↔ memory_ctrlr
```

`memory_ctrlr` packs `sram1` into `sram2`. `csr` is an AXI4-Lite register IP: writing 1 to bit 0 of
register 1 gives a one-cycle start pulse, and bit 0 of register 0 is `done`.

## Course files

- Provided: `memory_ctrlr.v` and `top_memory_ctrlr.v` in `rtl/`, `host/answer_memory.npy`, and the
  same data in `vectors/answer_memory.hex`.
- Built on a course skeleton: `host/pynq_driver.ipynb`.
- `ip/csr_1.0` is Vivado's AXI4-Lite template with the start and done logic added.

## Simulation and build

```bash
python tools/run_sims.py 07
vivado -mode batch -nojournal -source tools/build_bd.tcl -tclargs axi
```

The testbenches compare all 192 output words with the answer file and check `csr` over AXI4-Lite.

This version has not been on a board yet. `host/pynq_driver.ipynb` describes the test.
