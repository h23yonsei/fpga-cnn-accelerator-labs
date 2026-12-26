# Memory Controllers

**`sram/`** packs a 256 × 16-bit SRAM into a 192 × 32-bit one: the first 128 words in pairs, the
others one per address.

**`bram/`** replaces each entry of a 256 × 16-bit block RAM with the running sum of the entries up
to it.

Since the course submission, two faults of the block RAM controller were fixed: it read stale
entries and never wrote the last one.

## Course files

- Provided: `sram/rtl/sram_model.v`, `sram/rtl/top_memory_ctrlr.v`, `bram/rtl/top_memory_wrapper.v`
  and `bram/vectors/initialize_memory.coe`.
- Built on course versions: both testbenches and the port lists of both `memory_ctrlr.v`.

## Simulation

```bash
python tools/run_sims.py 04
```

Every output word is compared with the result computed by `tools/gen_vectors.py`.
