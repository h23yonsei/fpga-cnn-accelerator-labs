# Sobel Edge Filter

A Sobel edge detector as a custom IP for the PYNQ-Z2. Software loads an image into block RAM, starts
the filter and reads back the edge image.

```text
bram1 (102×102 image) → line buffer (3 rows) → 3×3 window → |Gx| + |Gy| → bram2 (100×100 edges)
```

The image is read as 100 overlapping bands of three rows, and edge values saturate at 255. The line
buffer is built like lab 05's, and the register IP is the one from [lab 07](../07-axi-custom-ip/).

Since the course submission, the two gradient sums were registered to meet 100 MHz. The adder no
longer infers latches, and the incomplete sensitivity list of `make_pixel` was fixed.

## Course files

- Provided: `constraints/pynq_z2.xdc`, `host/assignment3.ipynb` (saved outputs cleared) and the test
  image `host/Penguin.jpg`.
- Built on course versions: `rtl/fifo.v`, `rtl/line_buffer.v` and `tb/tb_line_buffer.v` from lab 05,
  and `rtl/top_memory_ctrlr.v` from lab 07.

## Simulation and build

```bash
python tools/run_sims.py 08
vivado -mode batch -nojournal -source tools/build_bd.tcl -tclargs sobel
```

`tb_top_memory_ctrlr` compares the whole edge image with the one `tools/gen_vectors.py` computes.

This version has not been on a board yet. To test it, copy `sobel_ps.bit` and `sobel_ps.hwh` from
`build/bd/sobel/` and the files in `host/` to the board, set SW0 on and run the notebook. The filter
runs once per reset: to start it again, switch SW0 off and on first.
