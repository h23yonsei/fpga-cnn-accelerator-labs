# Counter and FSM Controller

Two designs for the Arty S7-50 that show a two-digit count on a seven-segment display.

**`counter/`** counts from 0 to 9: `BTN0` up, `BTN1` down, and `SW0` low resets the count.

**`fsm/`** is a four-state controller for a counter from 0 to 15:

| State | Switches | Count, once per second | LED |
| --- | --- | --- | --- |
| IDLE | `SW3` low | Cleared | – |
| READY | `SW3` high, `SW0` and `SW1` low | Held | – |
| UP | `SW3` and `SW0` high | +1 | `LED2` |
| DOWN | `SW3` and `SW1` high, `SW0` low | −1 | `LED3` |

Since the course submission, the counter shows two digits instead of one, and the FSM controller
draws the 9 as in the lecture.

## Course files

None. Both `arty_s7.xdc` files are built on Digilent's pin file for the board.

## Simulation and build

```bash
python tools/run_sims.py 02
vivado -mode batch -nojournal -source tools/build_hw.tcl -tclargs counter    # or fsm
```

The testbenches do not cover the FSM controller's display and 1 Hz divider.

This version has not been on a board yet.
