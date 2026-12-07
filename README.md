# FPGA FFT Spectrum Analyzer

**256-point streaming Radix-2² SDF FFT | Fixed-point DSP | RTL design & verification | Zybo Z7-10**

![Architecture](Images_for_Report/System_Architecture_Diagram.png)

## Overview

A hardware spectrum analyzer implemented in Verilog on the AMD/Xilinx Zynq-7000 FPGA. The design processes complex samples using a four-stage Radix-2² Single-Path Delay-Feedback (SDF) FFT pipeline, estimates spectral magnitude, detects the dominant frequency bin, and provides VGA visualization and UART telemetry.

The architecture combines fixed-point arithmetic, pipelining and Karatsuba-based complex multiplication to reduce DSP resource consumption while targeting continuous one-sample-per-clock operation. The project includes RTL, Python reference models, simulation testbenches, formal verification, bare-metal firmware and FPGA implementation artifacts.

## Key features

- 256-point complex FFT with four Radix-2² SDF stages.
- Signed 16-bit Q1.15 arithmetic and butterfly scaling.
- Three-cycle Karatsuba complex multiplier using three real multiplications instead of four.
- Dual-bank ping-pong buffering and bit-reversal addressing.
- Multiplier-free magnitude approximation: `max(|Re|, |Im|) + 3/8 × min(|Re|, |Im|)`.
- Dominant frequency detection across bins 1–127.
- AXI4-Lite CSR interface and RV32 bare-metal firmware example.
- Internal DDS test-tone generator, UART telemetry and 640×480 VGA spectrum output.
- Python golden model, SQNR analysis and NuSMV formal model checking.

## Architecture

```mermaid
flowchart LR
    DDS[DDS test tone] --> FFT[256-point Radix-2² SDF FFT]
    FFT --> BUF[Ping-pong buffer]
    FFT --> MAG[Magnitude estimator]
    MAG --> PEAK[Peak detector]
    PEAK --> UART[UART telemetry]
    BUF --> VGA[VGA spectrum display]
    CSR[AXI4-Lite CSR] -. Control and readback .-> FFT
    BUF -. Spectral readback .-> CSR
    PEAK -. Peak readback .-> CSR
```

The FFT uses cascaded butterfly units, feedback delay storage and three non-trivial complex twiddle multiplication stages. The final stage does not require a general complex multiplier. The dual-bank buffer supports frame storage and natural-order readback.

## Performance and FPGA utilization

The following results are reported in the project documentation; they have not been independently rerun for this README.

| Metric | Reported result |
|---|---:|
| FPGA | xc7z010clg400-1 |
| Target clock | 125 MHz |
| Streaming throughput at target clock | 125 MSamples/s |
| FFT pipeline latency | 352 cycles (2.816 µs at 125 MHz) |
| Slice LUTs | 5,110 (29.03%) |
| Slice registers | 4,649 (13.21%) |
| DSP48E1 slices | 10 (12.50%) |
| Block RAM tiles | 7 (11.67%) |
| Worst setup slack | −0.057 ns |
| Worst hold slack | +0.027 ns |
| Estimated total on-chip power | 1.624 W |
| Mean single-tone SQNR | 69.05 dB |
| Peak single-tone SQNR | 75.47 dB |
| Mean Gaussian-noise SQNR | 54.91 dB |

Compared with the reported 28-DSP conventional Radix-2 baseline, the complete design uses 10 DSP slices, a **64.3% reduction**. Nine DSPs are attributed to the FFT and one to the rest of the system.

> **Timing note:** Hardware operation at the target clock is reported, but the negative setup slack means strict static timing closure at 125 MHz has not been achieved.

## Hardware demonstration

| FPGA implementation | Spectrum visualization |
|---|---|
| ![Zybo board](Images_for_Report/FPGA_Image.jpeg) | ![Virtual VGA spectrum](Images_for_Report/vga_display_virtual.png) |

The supplied system simulation log records successful detection of bin 32, UART transmission and VGA HSYNC activity. The report also documents board-level ILA and UART observations.

```text
CSR_PEAK_BIN = 32 (expected 32)
CSR_PEAK_MAG = 11325
PEAK:032
tb_system: ALL TESTS PASSED
```

- [Hardware demonstration video](Images_for_Report/FPGA_Video.mp4)
- [ILA capture](Images_for_Report/ila_capture.png)
- [UART output](Images_for_Report/Uart_Result.png)
- [Full project report](RTL_Report.pdf)

## Verification and numerical accuracy

The verification flow includes butterfly, complex multiplier, SDF stage, FFT core, ping-pong buffer and integrated system testbenches. Python models provide fixed-point reference results and comparison against NumPy FFT. The supplied NuSMV model checks buffer safety and temporal properties, including the mutual-exclusion invariant `AG(wr_bank != rd_bank)`.

![SQNR frequency sweep](golden_model/data/plots/sqnr_vs_frequency.png)

![Fixed-point spectrum comparison](golden_model/data/plots/spectrum_comparison_dbfs.png)

## Repository structure

```text
.
├── rtl/                 # Synthesizable Verilog and ROM initialization files
├── tb/                  # Testbenches, simulation log and hex test vectors
├── golden_model/        # Python reference models, SQNR data and plots
├── formal/              # NuSMV ping-pong buffer model
├── constraints/         # Zybo Z7-10 and legacy Nexys A7 XDC files
├── scripts/             # Vivado project creation and visualization scripts
├── sw/                  # RV32 firmware, startup code and linker script
├── bitstream/           # Prebuilt bitstream and ILA probes
├── Images_for_Report/   # Architecture, waveforms and hardware demonstration
├── RTL_Report.pdf       # Project report
└── README.md
```

## Getting started

### Requirements

- AMD/Xilinx Vivado 2025.2 (project development version).
- Digilent Zybo Z7-10 for physical demonstration.
- Python 3 with NumPy and Matplotlib.
- NuSMV for formal model checking.
- Optional RISC-V cross-compiler for the firmware example.

### 1. Recreate the Vivado project

Extract the submission and open Vivado. From the Tcl console, navigate to the directory containing this README and run:

```tcl
source scripts/create_vivado_project.tcl
```

The script creates `vivado_proj/fft_spectrum.xpr`, targeting `xc7z010clg400-1`, with `zybo_wrapper` as the synthesis top and `tb_fft256` as the default simulation top.

### 2. Run RTL simulation

In Vivado, select `tb_fft256` for FFT verification or `tb_system` for integrated system verification. Run **Behavioral Simulation**. The project creation script imports ROM initialization files and test vectors. A saved waveform configuration is available at `tb/tb_system_waves.wcfg`.

### 3. Run the Python SQNR analysis

From the repository root:

```bash
python -m pip install numpy matplotlib
python golden_model/sqnr_analysis.py
```

Generated CSV results and plots are stored under `golden_model/data/`.

### 4. Run formal verification

With NuSMV installed and available on PATH:

```bash
NuSMV formal/pingpong_buf.smv
```

The expected safety result is that the read and write banks never coincide.

### 5. Program the FPGA

1. Connect and power the Zybo Z7-10 board.
2. Open Vivado Hardware Manager and auto-connect to the target.
3. Select **Program Device** and load `bitstream/zybo_wrapper.bit` with `bitstream/zybo_wrapper.ltx` as the debug probes file.
4. Observe the diagnostic LEDs, ILA signals and VGA output using the appropriate board connections.
5. For UART telemetry, use PMOD JE TX (H17) with a compatible 3.3 V USB-UART adapter and common ground, configured for 115200 baud, 8N1.

## Limitations and future work

- The demonstrated build uses internally generated DDS test tones; live external analog acquisition requires additional ADC and analog front-end integration.
- Improve setup slack to achieve strict timing closure at 125 MHz.
- Explore block floating-point arithmetic to improve dynamic range.
- Extend external streaming interfaces and hardware/software integration.

## Authors and acknowledgements

Developed jointly as the **VL401: RTL Design and Verification** course project (Group 10, P10), Indian Institute of Technology Mandi, 2026.

- **Kovid Agarwal**
- **Kailash**

Course instructor: Dr. Bikram Paul.

Architecture reference: S. He and M. Torkelson, *Designing pipeline FFT processor for OFDM*, IEEE Transactions on Consumer Electronics, 1998. [DOI: 10.1109/30.713230](https://doi.org/10.1109/30.713230).

See the project report for detailed references, contribution statements and acknowledgements.

## License

No license is specified here. Confirm licensing and redistribution permissions with both project authors before assigning an open-source license.
