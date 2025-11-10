## Simulated Bifurcation FPGA Wiki

This wiki provides comprehensive documentation for the FPGA-accelerated Stochastic Simulated Bifurcation (sSB) solver targeting fully connected 2000×2000 Max-Cut problems on ZedBoard.

### 🚀 For Users: Reproduce the Hardware Results

**If you want to replicate the paper results on ZedBoard, start here:**
- **[Hardware Bringup Guide](Hardware-Bringup-Guide)** – Complete walkthrough from cloning to bitstream generation to Vitis deployment and result verification.

This is a self-contained guide tested on Ubuntu 22.04 with Vivado/Vitis 2024.2.

---

### 🔧 For Developers: Extend and Modify

If you are developing new features, porting to other FPGAs, or modifying the RTL:
- [Development Guide](Development-Guide) – Best practices for Vivado project hygiene, git workflows, testbench usage, and IP management.
- [Tools and Utilities](Tools-and-Utilities) – Python scripts for simulation output parsing, BRAM verification, and coefficient generation.
- [Project Architecture](Project-Architecture) – Hardware partitioning, power considerations, parameter tuning, and scaling notes.

---

### About the Project
- Implements the sSB accelerator from *Conflict-Free Block Pipelining for FPGA-Accelerated Stochastic Simulated Bifurcation on Dense Ising Models*.
- Solves dense 2000×2000 Ising instances in ~1.1 ms at 71 MHz on ZedBoard (Zynq-7000 XC7Z020).
- Pure PL implementation; PS is optional and used only for result readback via shared BRAM at `0x40000000`.

### Repository Structure
- `srcs/` – Verilog RTL, block designs, constraints, testbenches.
- `xpr/` – Vivado project template (normalized for version control).
- `scripts/` – Makefile helpers: project regeneration, git hooks, path normalization.
- `tools/` – Python utilities for data generation and output verification.

Refer to the sidebar for complete navigation. Contributions welcome via issues or pull requests.
