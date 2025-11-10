## Simulated Bifurcation FPGA Wiki

This wiki extends the repository `README.md` with task-focused guides covering project regeneration, branch hygiene, hardware bring-up, and verification utilities. Start here to choose the workflow that matches what you want to achieve on the ZedBoard or a Vivado-supported FPGA.

### Quick Links
- [Vivado hardware bring-up](Vivado-Hardware-Flow) – clone-to-bitstream-to-Vitis walkthrough on Ubuntu 22.04 with Vivado/Vitis 2024.2.
- [Build and repository workflow](Build-and-Repo-Workflow) – how `make`, the git hooks, and `git worktree` keep XPRs reproducible across branches.
- [Tools and data utilities](Tools-and-Utilities) – Python helper scripts for BRAM dumps, coefficient generation, and debugging.
- [Architecture and tuning](Architecture-and-Parameters) – PL/PS partitioning, timing targets, and scaling knobs for different devices.

### About the Project
- Implements the stochastic simulated bifurcation (sSB) accelerator described in *Conflict-Free Block Pipelining for FPGA-Accelerated Stochastic Simulated Bifurcation on Dense Ising Models*.
- Targets a fully connected 2000×2000 Max-Cut instance on ZedBoard (Zynq-7000), but constraints and parameters are portable to other FPGAs.
- The programmable logic (PL) runs the solver; the processing system (PS) is optional and can be replaced by other host interfaces.

### Repository At a Glance
- `srcs/` – RTL, block designs, constraints, testbenches; source of truth for Vivado regeneration.
- `xpr/` and `build/` – template project and regenerated Vivado workspace per branch (`build/<project>.xpr`).
- `scripts/` – shell helpers for reproducible builds and git hygiene (`setup_build.sh`, `normalize_xpr.sh`, `install_git_hooks.sh`).
- `tools/` – Python utilities for BRAM evaluation, coefficient generation, and simulation log checks.

### Getting Started
1. Install Vivado/Vitis 2024.2 and set up your shell environment (`settings64.sh`).
2. Clone the repo into a dedicated workspace with one folder per branch (see [Build and repository workflow](Build-and-Repo-Workflow)).
3. Regenerate the Vivado project with `make build PROJECT_NAME=<name>` before launching the GUI.
4. Follow the [Vivado hardware bring-up](Vivado-Hardware-Flow) guide when you are ready to generate a bitstream and run Vitis.

Refer to the sidebar for the full navigation. Contributions are welcome—open issues or PRs if additional flows or clarifications are needed.
