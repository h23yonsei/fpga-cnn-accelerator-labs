# FIFO and Line Buffer

The two structures a sliding-window image filter needs. Lab 08 has its own versions of both, at
image width.

The line buffer holds three image rows in three FIFOs. Once all are full, `ready` rises, and each
read returns one pixel of every row.

Since the course submission, the line buffer ignores writes while `ready` is high and reads after
the last column. Either one used to corrupt or block the next three rows.

## Course files

- Provided: `rtl/fifo.v`, changed to wrap at `FIFO_DEPTH` instead of the next power of two. It works
  at any depth from 2 to 8.
- Built on course versions: `rtl/line_buffer.v` (ports and FIFO instances) and both testbenches.

## Simulation

```bash
python tools/run_sims.py 05
```
