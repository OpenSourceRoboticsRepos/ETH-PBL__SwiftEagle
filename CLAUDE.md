# CLAUDE.md

## What this is

SwiftEagle (Vogt, Jost, Magno, "SwiftEagle: An Advanced Open-Source, Miniaturized FPGA UAS Platform with Dual
DVS/Frame Camera for Cutting-Edge Low-Latency Autonomous Algorithms", IROS 2024): an open-hardware 6" quadrotor
built around an AMD/Xilinx Kria K26 SOM (Zynq UltraScale+ MPSoC) on a custom baseboard, with a frame camera and
an event camera (Prophesee GenX320, EVT 2.1 output, 320x320). The repo holds the PCB designs, the programmable
logic (Verilog/SystemVerilog + a Vivado project-recreation Tcl) and, as a submodule, the R5 real-time firmware
(Crazyflie-derived, FreeRTOS). There is no host-side software, dataset or benchmark script.

## Layout

- `Hardware/` - Altium projects for the baseboard (`Baseboard/`, schematics PDF) and IMU board (`IMUboard/`).
- `ProgrammableLogic/`
  - `top/drone_hw_rev5.tcl` - recreates the Vivado 2023.2 project and the full block design (PS8, MIPI CSI-2 RX,
    VDMA/datamovers, ILA, custom RTL modules); `top/sources/hdl/drone_wrapper.v` is the generated BD wrapper.
  - `sources/hdl/` - custom RTL:
    - `dshot_generator.v` - DShot motor protocol (16-bit frame: 11-bit throttle, telemetry bit, 4-bit CRC),
      `motors_interconnect.v`, `motor_emergency_stop.v`.
    - `sbus_uart.v`, `sbus_decoder.v`, `sbus_top.v` - Futaba S-Bus RC receiver (100 kbaud 8E2 inverted UART, 16
      channels x 11 bit), arming / emergency stop thresholds, AXI-Lite registers.
    - `evt_top.sv` / `evt_top_wrapper.v` -> `evt_decoder.sv` (EVT 2.1 decoder, AXI-Stream in, AXI-Lite regs,
      external trigger), 160 x `column_memory.sv` (per-column BRAM with saturating fixed-point accumulate and
      first-order IIR "filter" step), `video_stream_generator.sv` (160x160 event image -> AXI4-Stream video,
      white = value >= +1, blue = value <= -1).
    - `event_recorder.v`, `frame_recorder.v`, `imu_recorder.v` (AXI datamover recording), `led_controller.v`,
      `axi_to_16_registers_v1_0*.v`.
  - `sources/constraints/*.xdc`, `ip_designs/axi_to_16_registers/` (packaged IP + bare-metal driver).
- `LowlevelController` - submodule https://github.com/ETH-PBL/SwiftEagle-crazyflie-firmware (R5 firmware; needs
  a Vitis BSP generated from the exported `.xsa`).

## Build (upstream)

Vivado/Vitis 2023.2 on Ubuntu 22.04: `cd ProgrammableLogic/top && vivado -source drone_hw_rev5.tcl`, synthesize,
implement, write bitstream, export hardware (.xsa); then `make bsp` / `make all` in the firmware's `src/`.
Requires AMD tools (account download, tens of GB) and the drone hardware to run.

## Docker (replication)

`Dockerfile` (root) builds Verilator v5.036 from source (Ubuntu's 5.020 rejects the simulation-only reset loop
in `column_memory.sv`, BLKLOOPINIT) and compiles three testbenches from `docker/tb/` with `docker/build_sims.sh`:

- `tb_dshot.sv` - arms the generator at 100 MHz, decodes 16 frames from pulse widths, checks throttle/tlm/CRC,
  reports T0H/T1H, bit and frame period.
- `tb_sbus.sv` - sends 5 standard S-Bus frames (ramp + pseudo-random channels, flags) through `sbus_uart` +
  `sbus_decoder`, checks all 16 channels and flags, then a parity-error frame must set the error flags.
- `tb_evt.sv` - drives `evt_top` with a synthetic 320x320 EVT 2.1 stream (positive annulus, negative square),
  captures the 160x160 AXI-Stream video frame, compares it pixel by pixel with the expected image, writes
  `evt_frame.ppm`, then waits for the periodic filter pass and captures again.

`docker/run_demo.sh` (default CMD, runs as user `ubuntu`) also lints every RTL top with Verilator and prints
`[demo] RESULT: PASS|FAIL`. Outputs (PPM frames, logs) go to `$OUT_DIR` (default: a `mktemp -d` dir).

```bash
docker build -t osrr/eth-pbl__swifteagle:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void -e OUT_DIR=/out -v "$PWD/out":/out osrr/eth-pbl__swifteagle:demo
```

Not covered: the Vivado block design (Xilinx IP), synthesis/timing/resource numbers, the R5 firmware, and
anything needing the hardware.
