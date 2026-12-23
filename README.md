# Smart Serial Controller v2 for ZedBoard

A Verilog-2001 controller that connects UART, SPI and I²C devices through a six-node network-on-chip (NoC) on the Zynq-7020. It can forward a PC command to an SPI flash chip or collect timestamped sensor readings while the processor is idle.

**[Setup guide](GETTING_STARTED.md) · [RTL walkthrough](docs/CODE_WALKTHROUGH.md) · [Register map](docs/REGISTER_MAP.md) · [Verification guide](docs/VERIFICATION.md)**

## How it works

The controller separates configuration from data transfer. The ARM processor or a hardware boot sequencer configures registers over APB. Once configured, the network interfaces exchange packets directly.

```mermaid
flowchart TB
    SE["0 · Programmable serial engine"] <--> HUB["1 · Sensor hub"] <--> DMA["2 · DMA writer"]
    UART["3 · UART"] <--> SPI["4 · SPI"] <--> I2C["5 · I²C"]
    SE <--> UART
    HUB <--> SPI
    DMA <--> I2C
    DMA --> MEM["Block RAM or DDR"]
```

The six numbered nodes form a 2 × 3 mesh. Each link connects neighboring routers. A separate [pin crossbar](rtl/xbar/xbar.v) routes signals to JA, JB, JC, JD, the OLED and LEDs. It waits for a safe handover before changing an active connection.

- **PC-to-flash bridge.** The UART interface receives a frame, sends a request to the SPI interface and returns the flash response to the PC.
- **Autonomous sensor logging.** The hub schedules I²C reads and builds 16-byte records. The DMA writer saves them in memory. In the system test, 32 readings produce one interrupt and require zero CPU register accesses during collection.
- **Programmable protocols.** Two state machines execute short programs for UART, SPI, I²C, Manchester encoding and OLED transfers. The dedicated UART, SPI and I²C engines remain available.

## Run a simulation first

No board is required. Run commands from the repository root so the testbenches can find the assembled programs.

### Vivado on Windows

Run `windows\1_simulate.bat` for two system tests and four selected unit tests. To run just the standalone demo, open a Vivado command prompt and enter

```powershell
vivado -mode batch -source vivado/run_sim.tcl -tclargs tb_zed2_standalone
```

Look for `ALL 8 CHECKS PASSED`. The test checks boot, the flash ID, sensor records, LED activity, pin switching and an addressed I²C read.

### Icarus Verilog on Linux or WSL

Install Icarus Verilog with `iverilog` and `vvp` available on PATH. Run the following in a POSIX shell.

```sh
sh sim/run_unit.sh       # 12 controller tests and one interconnect study
sh sim/run_system.sh     # both end-to-end tests
```

To capture a waveform for the processor-facing design, run `sh sim/run_system.sh system vcd` and open `build/tb_ssc2_system.vcd` in GTKWave.

## Reference simulation results

The [archived logs](docs/sim_results/) record passing runs for all 15 testbenches. These are simulation results. FPGA timing, resource use and physical measurements require a board build and the [measurement procedure](docs/MEASUREMENTS.md).

| Test | Checks passed | What to look for |
| --- | ---: | --- |
| [Standalone ZedBoard](docs/sim_results/tb_zed2_standalone.log) | 8 | SPI ID, BRAM records and UART output on JD2 |
| [Processor-facing system](docs/sim_results/tb_ssc2_system.log) | 36 | Register access, packet forwarding and DMA writes to modeled DDR |
| [Serial programs](docs/sim_results/tb_se_programs.log) | 69 | Protocol waveforms and Manchester CRC |
| [Pin crossbar](docs/sim_results/tb_xbar.log) | 1,217,806 | Switching during traffic and idle periods |

## Build for ZedBoard

Target device **xc7z020clg484-1**. Use Vivado with Zynq-7000 support. Choose one configuration.

| Configuration | Top module | Startup and storage | Build output |
| --- | --- | --- | --- |
| FPGA only | `zed2_top_standalone` | Hardware boot sequencer and block RAM | `build/standalone/zed2_top_standalone.bit` |
| ARM + FPGA | `zed2_top_ps` | ARM software and DDR through S_AXI_HP0 | `build/ps_system/ssc2_system.xsa` for Vitis |

```sh
# FPGA only
vivado -mode batch -source vivado/build_standalone.tcl

# ARM + FPGA
vivado -mode batch -source vivado/build_ps_system.tcl
```

For the ARM build, use the exported XSA to create a Vitis standalone application for `ps7_cortexa9_0` and import [sw/](sw/). The [setup guide](GETTING_STARTED.md) covers board connections, programming and the C console.

## Try the SPI flash demo

1. With the board powered off, connect PmodUSBUART to JA (top row, JP1 on LCL), PmodSF3 to JB and PmodTMP2 to JC as shown in the setup guide.
2. Program the standalone bitstream. Set SW7 low for frame mode and press BTNC to reset.
3. Replace `COM5` with the PmodUSBUART port and run

```sh
python -m pip install pyserial
python tools/pc_frame.py COM5 01 9F 03
```

The first byte (`01`) requests one write byte. The controller sends the JEDEC ID command (`9F`) over SPI and reads three bytes (`03`). The supplied flash model replies **`20 BA 19`**. A different flash chip may return a different ID.

For a temperature read, set SW7 high for addressed mode and run `python tools/pc_frame.py COM5 05 4B 01 00 02 --temp`. The simulation model returns `0C 80`. A physical sensor reports its current temperature.

## Repository guide

| Path | Contents |
| --- | --- |
| [rtl/](rtl/) | [Controller core](rtl/top/ssc2_core.v), AXI wrappers, routers, protocol engines, crossbar, hub and DMA |
| [boards/zedboard/](boards/zedboard/) | Board wrappers, pad logic and XDC constraints |
| [sim/](sim/) | Testbenches, device models and Icarus scripts |
| [programs/](programs/) and [tools/](tools/) | Serial programs, assembled images, listings, Python assembler and PC client |
| [sw/](sw/) | Bare-metal drivers, console and demo applications |
| [vivado/](vivado/) and [windows/](windows/) | Tcl build flows and Windows launchers |
| [noc_study/](noc_study/README.md) | Bus, crossbar and mesh comparison at 4, 8 and 16 nodes |
| [docs/](docs/) | [Design specification](docs/SPEC.md), [block descriptions](docs/blocks/) and test evidence |

After editing a `.se` program, run `sh tools/build_programs.sh` with Python 3 installed. Commit the updated `.hex`, `.lst` and `sw/se_programs.h` alongside the source so simulation and software use the same instructions.
