# Vending Machine

A three-item vending machine for the Arty S7-50 with three modes: coins, filling and selling.

| Input | Function |
| --- | --- |
| `SW3` | Turns the machine on; stock and balance are kept while it is off |
| `SW0` | Reset: while high, the machine stops and stock and balance are 0 |
| `SW1`, `SW2` | Mode: coins (`SW1` high), filling (only `SW2` high) or selling (both low) |
| `BTN1`–`BTN3` | Insert a coin of 1, 5 or 10; restock item 1–3; or buy item 1–3 for 3, 5 or 7 |

Stock is limited to 5 per item and the balance to 50. LEDs show the item filled last or the items
sold out, a seven-segment display the stock or the balance.

Since the course submission, `SW0` is the reset, as in the assignment sheet. It used to be `SW3`.

## Course files

Built on course versions: `constraints/arty_s7.xdc`, to which the 50 Hz clock was added, and the
port list of `rtl/vending_machine.v`.

## Simulation and build

```bash
python tools/run_sims.py 03
vivado -mode batch -nojournal -source tools/build_hw.tcl -tclargs vending
```

The testbench does not cover the display.

This version has not been on a board yet.
