# 74LS138 Decoder

The 74LS138 3-to-8 decoder, described from gates (`rtl/decoder_74ls138_gates.v`) and behaviorally
(`rtl/decoder_74ls138.v`). Two gate-level chips also form a 4-to-16 decoder
(`tb/tb_decoder_4to16.v`).

## Course files

Built on the course version: `tb/tb_decoder_74ls138.v`.

## Simulation

```bash
python tools/run_sims.py 01
```

Both testbenches check all 64 input combinations.
