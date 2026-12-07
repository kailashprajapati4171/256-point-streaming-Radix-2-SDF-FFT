# Pipelined 256-Point Radix-2² SDF FFT Spectrum Analyser
**Course:** VL401 RTL Design and Verification  
**Group 10:** Kovid Agarwal (B24488), Kailash (B24486)  
**Project:** P10 — Communications / Instrumentation  
**Target FPGA:** Digilent Zybo Z7-10 (xc7z010clg400-1)  
**Development Tool:** AMD/Xilinx Vivado 2025.2

## Submission Package Contents

### 1. `rtl/` — Complete Synthesizable Verilog Hardware
- `bf2i.v`: First radix-2 butterfly unit.
- `bf2ii.v`: Second butterfly unit with conditional −j rotation.
- `cmul_q15.v`: Three-cycle pipelined Karatsuba complex multiplier using three real multiplications and Q1.15 fixed-point arithmetic.
- `sdf_stage.v`: Parameterized Radix-2² Single-Path Delay-Feedback stage.
- `fft256_top.v`: Complete four-stage 256-point streaming FFT pipeline.
- `twiddle_rom.v`, `twiddle_rom_r.hex` & `twiddle_rom_i.hex`: Twiddle-factor ROM and fixed-point real/imaginary coefficients.
- `pingpong_buf.v`: Dual-bank spectrum buffer with bit-reversal read addressing.
- `mag_approx.v`: Pipelined magnitude estimator using max + 3/8 min approximation.
- `peak_detector.v`: Dominant frequency bin and magnitude detection across bins 1–127.
- `dds.v` & `dds_cos_rom.hex`: Direct Digital Synthesis test-tone generator and cosine lookup table.
- `fft_system_top.v`: Integrated FFT system with AXI4-Lite control/status register interface.
- `uart_tx.v` & `uart_rx.v`: UART transmission and reception modules.
- `vga_spectrum.v`: 640×480 spectrum display controller.
- `clk_div.v` & `seg7_display.v`: Clock division and diagnostic display logic.
- `zybo_wrapper.v`: Board-level FPGA integration and debug interface.

### 2. `tb/` — Verilog Simulation Testbenches
- `tb_bf2i.v`: Butterfly unit verification.
- `tb_cmul_q15.v`: Fixed-point complex multiplier verification.
- `tb_sdf_stage.v`: Individual SDF pipeline stage verification.
- `tb_fft256.v`: Complete FFT core verification against reference vectors.
- `tb_fft256_debug.v`: Intermediate pipeline stage debugging.
- `tb_pingpong.v`: Ping-pong buffer verification.
- `tb_system.v`: Integrated system verification covering DDS, peak detection, UART and VGA.
- `tb_system_waves.wcfg`: Vivado waveform configuration.
- `uart_vga_sim_results.log`: Recorded system simulation results.
- `vectors/`: Single-tone, two-tone and noise input vectors with expected natural-order and SDF-order FFT outputs in hexadecimal format.

### 3. `golden_model/` — Python Reference Models & Analysis Tools
- `fft_golden.py`: Bit-accurate fixed-point FFT reference model.
- `sqnr_analysis.py`: Signal-to-Quantization-Noise Ratio analysis against NumPy FFT.
- `regenerate_vectors.py`: Generation of simulation stimulus and expected output vectors.
- `diagnose_shift.py`: Fixed-point scaling and shift diagnostics.
- `trace_stage3.py`: Final FFT stage tracing and debugging.
- `render_vga_display.py`: Software rendering of the VGA spectrum display.
- `reference_models/`: Additional Radix-2² FFT reference model and SQNR analysis scripts (`fft_r22_golden.py`, `fft_sqnr_analysis.py`).
- `data/sqnr_csv/`: Numerical SQNR results for frequency sweeps, amplitude sweeps, two-tone signals and Gaussian noise.

### 4. `formal/` — Formal Verification
- `pingpong_buf.smv`: NuSMV model for CTL-based verification of ping-pong buffer safety, bank switching and frame progression.

### 5. `sw/` — Bare-Metal Processor Firmware
- `fft_main.c`: Memory-mapped FFT control, spectral readback and peak detection routines.
- `startup.S`: Bare-metal startup assembly.
- `link.ld`: Processor memory-map linker script.
- `Makefile`: Firmware build configuration.

### 6. `constraints/` — FPGA Board Constraints
- `zybo_z10.xdc`: Target Zybo Z7-10 pin and timing constraints.
- `nexys_a7.xdc`: Additional Nexys A7 board constraints.

### 7. `scripts/` — Project Automation
- `create_vivado_project.tcl`: Vivado project creation script.
- `render_vga_display.py`: VGA spectrum rendering utility.

### 8. `bitstream/` — FPGA Programming Files
- `zybo_wrapper.bit`: Precompiled FPGA programming bitstream.
- `zybo_wrapper.ltx`: Integrated Logic Analyzer debug probe configuration.

### 9. Project Documentation
- `RTL_Report.pdf`: Complete technical report covering FFT architecture, hand-HLS scheduling, RTL optimization, simulation, formal verification, SQNR analysis and FPGA implementation.
