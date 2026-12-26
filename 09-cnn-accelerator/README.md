# CNN Accelerator

A classifier for handwritten digits (MNIST) that runs entirely in the programmable logic of the
PYNQ-Z2's Zynq-7020. Software loads the weights and three images into block RAM, starts a run and
reads back three predicted digits.

```text
28×28 image → Conv1 3×3 → ReLU → Conv2 3×3 → ReLU → MaxPool 2×2 → FC → ArgMax
               8×26×26           16×24×24            16×12×12      10
```

All values are signed 8-bit. As the course specifies, every convolution and FC sum drops its 10
least significant bits and saturates to [−128, 127].

Conv1 computes its eight feature maps at the same time, Conv2 one of its 16 channels at a time.
Meanwhile the channel before it passes through MaxPool and FC, in three parallel classifiers, one
per image. A run takes 35,549 cycles, or 118 µs per image at 100 MHz. Each multiplication fits one
DSP48 block, 174 in total.

Since the course submission, the dot products were pipelined. Each was one combinational block, 33
logic levels deep, so the core missed 50 MHz in timing analysis. On the board, at 50 MHz, its
predictions agreed with the reference on 87.77% of the 10,000 images. Now the core and the complete
system meet 100 MHz ([results](../README.md#results)). Three faults were also fixed:

- Conv1 stored its feature maps shifted by one pixel.
- ArgMax compared the FC sums at full width, not as 8-bit logits. That alone changes 261
  predictions.
- The last pooled pixel was multiplied by the weights of the first. That alone changes 3.

## Course files

- Provided: `constraints/pynq_z2.xdc` and `reference/mnist_cnn.npz` (trained weights, 10,000 MNIST
  images without labels, reference logits).
- `ip/csrr_1.0` is Vivado's AXI4-Lite template with the start and done logic and the three
  predictions added.

## Simulation and build

```bash
python tools/cnn_reference.py    # golden model against the reference logits
python tools/run_sims.py 09      # RTL against the golden model

vivado -mode batch -nojournal -source tools/build_hw.tcl -tclargs cnn    # core, out of context
vivado -mode batch -nojournal -source tools/build_bd.tcl -tclargs cnn    # complete system
```

The golden model reproduces the reference logits exactly on all 10,000 images, and the simulated
core matches its predictions on 30. Accuracy is not quoted, because the images have no labels.

This version has not been on a board yet. `host/cnn_driver.ipynb` describes the test.
