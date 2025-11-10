## Tools and Utilities

Python helpers in `tools/` accelerate verification, data preparation, and regression checks. This page summarizes the most commonly used scripts and how to run them.

### Shared Conventions
- All scripts expect to run from a branch root (`main/`, `dev/`, etc.).
- Dependencies: Python 3.8+, `numpy`. The provided `data.py` lazily downloads the dense coupling matrix when first needed.
- Dumps captured from hardware should remain in plain-text so the parsers can ingest them directly.

### BRAM Debug Evaluation
- `evaluate_bram_output.py <dump.txt>`
  - Input: raw memory view copied from Vitis at address `0x40000000`.
  - Output: Max-Cut objective (cut value) for the captured spin state.
  - Internals: converts little-endian hex words into ±1 spin values (`utils.bits_to_pm1`), then scores against the Ising matrix `J` via `utils.evaluate_cut`.
  - Pair with `debug_mem.txt` for sample formatting.

### Testbench Output Checking
- `evaluate_tb_output.py`
  - Parses waveforms or text dumps produced by Vivado simulation (see `srcs/sim_1/`).
  - Verifies that simulated outputs match the analytical cut value computed from `data.J`.
  - Useful before burning bitstreams to catch logic regressions.

### J-Matrix Generation
- `J_mem_gen.py`
  - Emits BRAM initialization coefficients (`.coe`) or other LUT-friendly formats derived from the coupling matrix.
  - Configure matrix size or scaling factors within the script to target alternative problem sizes.

### Utility Functions (`utils.py`)
- `pm1_to_bits` and `bits_to_pm1` convert between binary strings and ±1 spin vectors.
- `clog2` (ceiling log₂) and `evaluate_cut` support synthesis parameter calculation and Max-Cut scoring.

### Dataset Management (`data.py`)
- Defines the problem size (`N = 2000`) and downloads `k2000.npy` on demand from the main repository.
- Negates the loaded matrix to match the sSB hardware convention (`J = -np.load(...)`).
- Automatically asserts the matrix shape; extend or replace with alternate datasets when scaling the design.

### Suggested Workflow
1. Capture a BRAM dump after triggering the solver (see [Vivado hardware flow](Vivado-Hardware-Flow)).
2. Save the hex dump to `run1.txt`.
3. `python tools/evaluate_bram_output.py run1.txt` → view the cut value.
4. Iterate multiple runs to gauge solver variance or to compare parameter sweeps.

For build automation details, see [Build and repository workflow](Build-and-Repo-Workflow). To understand the hardware/PS partitioning and tuning options, continue to [Architecture and parameters](Architecture-and-Parameters).
