## Development Guide

This page covers best practices for developers modifying RTL, managing branches, running simulations, and maintaining a clean git history.

### Prerequisites
- **Operating System:** Linux (tested on Ubuntu 22.04). The Makefile uses symbolic links, which are not natively supported on Windows. Use WSL2 or a Linux VM if developing on Windows.
- Vivado 2024.2 sourced in your shell (`source /path/to/Vivado/2024.2/settings64.sh`).
- Git with `worktree` support for parallel branch development.

---

### Initial Setup

#### 1. Clone and Create Your First Branch
```bash
mkdir Simulated-Bifurcation-FPGA
cd Simulated-Bifurcation-FPGA
git clone https://github.com/xsjk/Simulated-Bifurcation-FPGA main
cd main
make build PROJECT_NAME=sb_main
```

- `make build PROJECT_NAME=<name>` **should only be run once per branch** when you first create it.
- This command:
  - Saves `<name>` to `.project-name`.
  - Creates `build/` and symlinks `build/<name>.srcs -> ../srcs` and `build/<name>.xpr -> ../xpr`.
- Choose unique project names per branch to avoid Vivado confusion. For example, use `sb_main`, `sb_feature_x`, `sb_experiment_y`.

#### 2. Install Git Hooks (Developers Only)
```bash
make hooks
```
- Installs a `pre-commit` hook that normalizes `xpr` file paths before each commit.
- **Not needed for reproduction**—only install if you plan to commit changes.

---

### Multi-Branch Development with `git worktree`

Use `git worktree` to keep multiple branches active simultaneously without path conflicts:

```bash
# From the main branch
git worktree add ../feature-branch
cd ../feature-branch
make build PROJECT_NAME=sb_feature
```

Each worktree has its own `build/` directory, so Vivado GUI state never collides.

**Important:**
- Run `make build PROJECT_NAME=<unique_name>` **once** when creating the worktree.
- Do **not** rerun `make build` unless you delete `build/` or need to change the project name.

---

### Vivado Project Best Practices

#### Use Block Designs for IP Wrappers
- **Always wrap custom or vendor IP in a Block Design** instead of directly instantiating customized IP.
- Block Designs store parameters as text (`.bd` files), which are git-friendly.
- Direct IP customization generates large binary `.xci` files that bloat the repository and cause merge conflicts.

#### Keep Sources in `srcs/`
- All RTL, constraints, and testbenches belong in `srcs/`.
- The `build/` directory is **regenerated** from `srcs/` and `xpr/`—do not manually edit files inside `build/`.

#### Normalization
- `make normalize` updates the `xpr` template to use relative paths and environment variables (`$PSRCDIR`).
- The pre-commit hook runs this automatically; manual invocation is rarely needed unless you edit `xpr/` directly.

---

### Running Simulations

#### Small Testbench: `tb_block_sSB.v`
- Located in `srcs/sim_1/new/tb_block_sSB.v`.
- Tests a minimal solver configuration (20–50 steps, small parameter set).
- Ideal for quick functional verification during RTL development.
- Run in Vivado:
  1. Open `build/<project>.xpr`.
  2. **Flow Navigator → Run Simulation → Run Behavioral Simulation**.
  3. Observe waveforms or console output (`$display` statements).

#### Verify Simulation Output
- The testbench prints BRAM contents to the console after execution.
- Copy the console output (starting from `BRAM contents after processing:`) into a text file (e.g., `sim_output.txt`).
- Verify the cut value:
  ```bash
  python tools/evaluate_tb_output.py sim_output.txt
  ```
- The script parses the bit pattern, reconstructs the spin vector, and computes the Max-Cut objective against the coupling matrix `J`.

---

### Git Workflow Summary

1. **Create a new feature branch:**
   ```bash
   git worktree add ../my-feature
   cd ../my-feature
   make build PROJECT_NAME=sb_my_feature
   ```

2. **Develop in Vivado:**
   - Open `build/sb_my_feature.xpr`.
   - Modify RTL in `srcs/`.
   - Run simulations or synthesis as needed.

3. **Commit changes:**
   - Stage only `srcs/`, `scripts/`, and normalized `xpr/`:
     ```bash
     git add srcs/ scripts/ xpr
     git commit -m "Add feature X"
     ```
   - The pre-commit hook normalizes `xpr` automatically.

4. **Clean up completed branches:**
   ```bash
   git worktree remove ../my-feature
   ```

---

### Makefile Targets Reference

| Target | Purpose | When to Use |
|--------|---------|-------------|
| `make build PROJECT_NAME=<name>` | Regenerate `build/` with symlinks | **Once** per new branch/worktree |
| `make hooks` | Install git pre-commit hook | **Once** per developer (not for reproduction) |
| `make normalize` | Normalize `xpr` paths manually | Rarely—hook does this automatically |
| `make clean` | Remove `build/` directory | When you need a fresh regeneration |

---

### Troubleshooting

- **Vivado can't find sources:** Rerun `make build PROJECT_NAME=<name>` to restore symlinks.
- **Git shows large `xpr` diffs:** Ensure hooks are installed (`make hooks`) and rerun `make normalize`.
- **Multiple branches have the same project name:** Delete `.project-name` and rerun `make build` with a unique name.
- **Windows incompatibility:** Use WSL2, a Linux VM, or manually create junction points (not tested).

---

### Next Steps
- For testbench and Python utilities, see [Tools and Utilities](Tools-and-Utilities).
- For hardware architecture and power tuning, see [Project Architecture](Project-Architecture).
- To deploy to hardware, return to the [Hardware Bringup Guide](Hardware-Bringup-Guide).
