# Coffee Machine Controller (FPGA)

## Overview
This repository contains a Verilog-based digital design for a Coffee Machine Controller. The project is implemented using Xilinx Vivado and targets the Zynq UltraScale+ MPSoC architecture. It includes the RTL design for the controller logic and a testbench for functional verification.

## Project Details
- **Project Name:** Coffee_Machine_2
- **Language:** Verilog
- **IDE:** Xilinx Vivado 2025.1
- **Target Device:** Zynq UltraScale+ (`xczu3eg-sbva484-2-e`)

## File Structure
The project directory is structured as follows:

- **`sources_1/new/Coffee_Machine.v`**: The main top-level module containing the coffee machine control logic (FSM/State Machine).
- **`sim_1/new/Test.v`**: The testbench file used to simulate and verify the design functionality.
- **`Coffee_Machine_2.xpr`**: The main Vivado project file.

## Getting Started

### Prerequisites
- **Software:** Xilinx Vivado 2025.1 or later.
- **Hardware (Optional):** Xilinx Zynq UltraScale+ ZCU102 Evaluation Kit (or compatible board with the `xczu3eg` part).

### How to Open
1. Clone this repository to your local machine.
2. Open **Vivado 2025.1**.
3. Select **Open Project** and navigate to `Coffee_Machine_2.xpr`.
4. Allow Vivado to regenerate the block design or IP outputs if prompted.

## Simulation
To verify the logic:
1. Open the project in Vivado.
2. In the **Flow Navigator**, click on **Simulation** > **Run Simulation**.
3. Select **Run Behavioral Simulation**.
4. The simulation waveform window will open, displaying the signals defined in `Test.v`.

## Synthesis & Implementation
To generate the bitstream for the FPGA:
1. Click **Run Synthesis** in the Flow Navigator.
2. Once completed successfully, click **Run Implementation**.
3. Finally, click **Generate Bitstream**.

## License
This project is open-source and available for educational and personal use.
