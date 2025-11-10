## Hardware Bringup Guide (Vivado/Vitis 2024.2 on Ubuntu 22.04)

This guide walks through reproducing the hardware results: cloning, building, exporting, deploying to ZedBoard, and verifying the Max-Cut solver output. Tested on Ubuntu 22.04 with Vivado/Vitis 2024.2.

[output_av1.webm](https://github.com/user-attachments/assets/68ac022e-369e-4b7c-a469-45d985feefd3)


### 1. Prerequisites
- Vivado 2024.2 and Vitis 2024.2 installed and sourced in your shell.
- ZedBoard powered and connected over USB JTAG/UART.
- Python 3.8+ (NumPy required) for evaluation scripts.
- Git with `worktree` support for multi-branch setups (optional).

### 2. Clone the Repository and Build the Project
```bash
mkdir Simulated-Bifurcation-FPGA
cd Simulated-Bifurcation-FPGA
git clone https://github.com/xsjk/Simulated-Bifurcation-FPGA main
cd main
make build PROJECT_NAME=sb_main
```
- `make build` regenerates `build/sb_main.xpr` while leaving RTL in `srcs/` and project templates under `xpr/`.
- Launch Vivado and open the regenerated project (`build/sb_main.xpr`).

### 3. Run Synthesis, Implementation, and Generate Bitstream
- In Vivado (open `build/sb_main.xpr`):
  - Run **Synthesis** (`Flow Navigator → Run Synthesis`).
  - Run **Implementation** (`Flow Navigator → Run Implementation`).
  - Choose **Generate Bitstream**. Confirm that timing meets or exceeds the 71 MHz baseline.

![Vivado run screenshots](https://github.com/user-attachments/assets/d19af183-4781-4f24-aa6f-abb8a56757a1)

### 4. Export the Hardware Handoff (XSA)
- After bitstream completion, select **File → Export → Export Hardware...**.
- Enable **Include Bitstream** and export to `build/top.xsa`.
- This `.xsa` defines the platform for Vitis.

### 5. Create a Vitis Platform and Hello World Application
1. Launch Vitis 2024.2 and open a workspace.
2. **File → New Component → Platform**, set a component name (for example `sb_main_platform`), and select the exported `.xsa`.

![Platform creation screenshot](https://github.com/user-attachments/assets/b8ca9247-df2c-425c-883f-7d85ac0e6534)

3. **File → New Example → Hello World → Create Application Component from Template**, choose a name (for example `sb_main_hello`), and target the platform created above.

![Application creation screenshot](https://github.com/user-attachments/assets/f4f79260-64ef-4749-bee7-5238b4c8b0a1)

4. Build the application component in Vitis.

![Build screenshot](https://github.com/user-attachments/assets/85237243-5f8a-4ad6-8304-46ca2892e938)

### 6. Program the ZedBoard and Observe LEDs
- Connect and power the ZedBoard.
- Use **Run → Debug** on the Hello World application.

![Debug screenshot](https://github.com/user-attachments/assets/cbb168b0-21bb-49fe-be63-6dfeec3073c1)

- Vitis programs the PL bitstream and loads the PS application.
- The red LED bank illuminates; LD1 (second from the right) blinks to indicate the design is alive.

### 7. Trigger the Simulated Bifurcation Algorithm
- Press the `BTNC` pushbutton (center button) to start the PL algorithm; releasing the button triggers execution.

![Button press screenshot](https://github.com/user-attachments/assets/c62fd63e-4810-4d57-a6c1-e71809c5258f)

- LD0 (rightmost LED) turns off while the solver runs; LD1 returns solid-on at completion.
- Execution is ~1.1 ms, so LD1 typically appears steady immediately after releasing `BTNC`.

### 8. Inspect Results in Vitis Memory View
- Open **Memory View** and inspect address `0x40000000` (AXI BRAM shared between PS and PL).

![Memory view screenshot](https://github.com/user-attachments/assets/31c5b1bb-459e-47a8-9e44-d75da4ad4a53)

- Refresh manually after each run (change the address offset and switch back) to retrieve the latest spin state and metadata.
- Copy the memory contents into a text file (for example `mem.txt`) for offline checks.

### 9. Verify the Solution with `tools/evaluate_bram_output.py`
- Save the BRAM dump from Memory View into a text file.
- Run the evaluation utility:
```bash
python tools/evaluate_bram_output.py mem.txt
```
- The script parses the dump, reconstructs the spin configuration, and reports the Max-Cut objective (cut value).
- Re-trigger `BTNC`, refresh memory, and repeat to collect multiple samples.

---

### Tips
- This flow uses symbolic links created by `make build`, which **requires Linux**.
- Keep RTL changes in `srcs/` to maintain version control hygiene.
- For development workflows and multi-branch management, see the [Development Guide](Development-Guide).
