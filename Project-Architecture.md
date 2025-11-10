## Architecture and Parameters

This page expands on the high-level description in the repository `README.md`, outlining how the stochastic simulated bifurcation (sSB) accelerator maps to the Zynq-7000 platform and which tunable parameters matter most.

### Platform Overview
- **Target board:** ZedBoard (Zynq-7000, XC7Z020-CLG484-1).
- **Reference clock:** 71 MHz chosen to remain below the on-board regulator (~1.3 W). The design can scale to higher clocks with deeper pipelining or alternative boards.
- **Partitioning:**
  - Programmable logic (PL) implements the sSB kernel, LUTRAM state machine, and BRAM interface.
  - Processing system (PS) is optional; in the reference design, it provides a convenient way to read results via AXI BRAM.

### Memory and Data Flow
- The solver state resides in LUTRAM to maximize bandwidth during iterations.
- After a configured number of steps, the state vector is mirrored into an AXI BRAM mapped at `0x40000000`, enabling PS access.
- The bridge can be replaced by any host (PCIe, custom AXI master) without touching the solver core, since the interface is fully decoupled.

### Parameterization
- **Problem size (`N`):** 2000 spins by default. RTL generics/parameters allow shrinking or enlarging the system as long as the target device has sufficient LUT/BRAM capacity.
- **Coupling matrix (`J`):** Derived from `tools/data.py`, which lazily downloads `k2000.npy`. Swap in alternative matrices for different graphs by editing `data.py` or pointing to new `.npy` files.
- **Iteration budget:** Controlled by PL configuration registers; adjust to explore accuracy vs. runtime trade-offs.
- **Fixed-point format:** Tuned for Zynq resource balance; review the RTL comments and constraints if retargeting to a larger FPGA with more DSP slices.

### Scaling to Other Devices
- Update constraint files under `srcs/constrs_1/` for new pinouts or clocks.
- Regenerate the Vivado project (`make build PROJECT_NAME=<target>`) after copying in updated constraints.
- Validate timing at the new clock target, widening pipelines or adjusting resource sharing as required.

### Power and Thermal Considerations
- At 71 MHz, PL power stays within the ZedBoard regulator budget (~1.3 W).
- When increasing frequency:
  - Re-run power estimation after implementation.
  - Ensure board regulators and cooling solutions support the higher load.

### Further Reading
- Paper: *Conflict-Free Block Pipelining for FPGA-Accelerated Stochastic Simulated Bifurcation on Dense Ising Models*.
- Repository `README.md` for a concise summary and directory map.
- [Vivado hardware flow](Vivado-Hardware-Flow) to deploy the design end-to-end.
