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
- The bridge can be replaced by any host without touching the solver core, since the interface is fully decoupled.

### Parameterization
- **Problem size (`N`):** 2000 spins by default. RTL generics/parameters allow shrinking or enlarging the system as long as the target device has sufficient LUT/BRAM capacity.
- **Coupling matrix (`J`):** Derived from `tools/data.py`, which lazily downloads `k2000.npy`. Swap in alternative matrices for different graphs by editing `data.py` or pointing to new `.npy` files.
- **Iteration budget:** Controlled by PL configuration registers; adjust to explore accuracy vs. runtime trade-offs.
- **Fixed-point format:** Tuned for best performance; review the RTL comments and constraints if retargeting to a larger FPGA with more DSP slices.

### Scaling to Other Devices
- Ensure compute and memory resources (LUTs, BRAMs) are sufficient for the desired problem size and performance.
- Update constraint files under `srcs/constrs_1/` for new pinouts or clocks.
- Validate timing at the new clock target, widening pipelines or adjusting resource sharing as required.

### Power and Thermal Considerations

#### ZedBoard Power Budget
The ZedBoard VCCINT rail (1 V) is supplied by the [MAX15021](https://files.digilent.com/resources/programmable-logic/zedboard/ZedBoard_HW_UG_v2_2.pdf) (page 28–29), which is specified for **1.3 A continuous current** (~1.3 W).

**Observed Behavior:**
- At **71 MHz**, Vivado power analysis reports **~1.6 W** (1.6 A at 1 V).
- Despite exceeding the datasheet specification by ~23%, the board operates **stably** at this frequency in practice.
- **Higher clock frequencies** (e.g., 100 MHz or above) push power consumption further, causing the regulator to saturate. This leads to **voltage droop and immediate system reset** during algorithm execution.

**Important Clarification:**
- This is a **board-level power supply limitation**, not an FPGA or algorithm limitation.
- The Zynq-7000 XC7Z020 FPGA itself is capable of much higher operating frequencies with adequate power delivery.
- With boards featuring robust VCCINT supplies (e.g., ZCU102, custom designs with upgraded regulators), this design can **easily scale to 200+ MHz** with deeper pipelining, trading power for performance.

**Recommendations:**
- **For ZedBoard:** Keep clock ≤ 71 MHz for reliable operation.
- **For higher performance:** Migrate to boards with beefier VCCINT rails:
  - Xilinx ZCU102/ZCU104 (Zynq UltraScale+)
  - Kintex/Virtex platforms with multi-amp regulators
  - Custom carrier boards with proper power budgeting

### Further Reading
- [Hardware Bringup Guide](Hardware-Bringup-Guide) to deploy the design end-to-end.
