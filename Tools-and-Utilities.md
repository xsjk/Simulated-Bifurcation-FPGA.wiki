## Tools and Utilities

Python scripts in `tools/` support result verification, simulation testing, and data preparation. All scripts run from the branch root and require Python 3.8+ with NumPy.

---

### Simulation Output Verification

#### `evaluate_tb_output.py <sim_output.txt>`
- **Purpose:** Parse and verify output from the small testbench `tb_block_sSB.v`.
- **Workflow:**
  1. Run the testbench in Vivado behavioral simulation (`srcs/sim_1/new/tb_block_sSB.v`).
  2. Copy the console output (starting from `BRAM contents after processing:`) into a text file.
  3. Run the script:
     ```bash
     python tools/evaluate_tb_output.py sim_output.txt
     ```
  4. The script prints the Max-Cut objective (cut value) computed from the simulated spin state.
- **Use case:** Quick functional checks during RTL development before committing to synthesis.

---

### Hardware Output Verification

#### `evaluate_bram_output.py <mem_dump.txt>`
- **Purpose:** Verify hardware results captured from Vitis Memory View.
- **Workflow:**
  1. After running the solver on ZedBoard (see [Hardware Bringup Guide](Hardware-Bringup-Guide)), inspect address `0x40000000` in Vitis Memory View.
  2. Copy the hex dump into a text file.
  3. Run:
     ```bash
     python tools/evaluate_bram_output.py mem_dump.txt
     ```
  4. The script reconstructs the spin vector from little-endian hex words and reports the cut value.
- **Example dump format:** See `tools/debug_mem.txt` for reference formatting.

---

### Dataset Management

#### `data.py`
- Defines problem size (`N = 2000`) and lazily downloads the coupling matrix (`k2000.npy`) from the main repository.
- Negates the matrix to match hardware convention: `J = -np.load("k2000.npy")`.
- **To use custom datasets:** Replace the URL or local file path, ensuring the matrix is symmetric and correctly sized.

---

### Coefficient Generation

#### `J_mem_gen.py`
- Generates BRAM initialization files (`.coe`) or other LUT-friendly formats from the coupling matrix.
- Edit the script to adjust matrix scaling or problem size for alternative instances.

---

### Utility Functions

#### `utils.py`
Shared helper functions:
- `pm1_to_bits(arr)` and `bits_to_pm1(x)` – Convert between binary strings and ±1 spin vectors.
- `evaluate_cut(x, J)` – Compute Max-Cut objective: $\frac{-\sum J + x^T J x}{4}$.
- `clog2(x)` – Ceiling log₂ for parameter calculations.

---

### Summary Table

| Script | Input | Output | Use Case |
|--------|-------|--------|----------|
| `evaluate_tb_output.py` | Simulation console log | Cut value | Verify `tb_block_sSB.v` runs |
| `evaluate_bram_output.py` | Vitis memory dump (hex) | Cut value | Verify ZedBoard hardware results |
| `J_mem_gen.py` | Coupling matrix | `.coe` init files | Generate BRAM coefficients |
| `data.py` | (Auto-downloads) | NumPy matrix `J` | Provide dataset for other scripts |

---

### Next Steps
- For simulation and development workflows, see [Development Guide](Development-Guide).
- For architecture and scaling, see [Project Architecture](Project-Architecture).
