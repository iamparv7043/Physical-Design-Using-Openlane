# Physical Design Using OpenLane

This repository documents an open-source digital ASIC implementation flow using **OpenLane** and the **Sky130 PDK**. It covers the RTL-to-GDSII process, standard-cell design and characterization, floorplanning, placement, timing analysis, clock-tree synthesis, power distribution, routing, and physical verification.

## Contents

- [Introduction to RISC-V and Digital ASIC Design](#introduction-to-risc-v-and-digital-asic-design)
- [Open-Source ASIC Design](#open-source-asic-design)
- [RTL-to-GDSII Flow](#rtl-to-gdsii-flow)
- [OpenLane Overview](#openlane-overview)
- [OpenLane Installation](#openlane-installation)
- [Running OpenLane](#running-openlane)
- [Synthesis](#synthesis)
- [Floorplanning and Placement](#floorplanning-and-placement)
- [Standard-Cell Design and Characterization](#standard-cell-design-and-characterization)
- [Inverter Layout and SPICE Simulation](#inverter-layout-and-spice-simulation)
- [Integrating a Custom Standard Cell](#integrating-a-custom-standard-cell)
- [Static Timing Analysis](#static-timing-analysis)
- [Clock Tree Synthesis](#clock-tree-synthesis)
- [Routing and Physical Verification](#routing-and-physical-verification)
- [Power Distribution Network](#power-distribution-network)
- [References](#references)
- [Acknowledgements](#acknowledgements)

---

## Introduction to RISC-V and Digital ASIC Design

### Introduction to RISC-V

RISC-V is an open-source instruction set architecture (ISA) used in computer architecture and processor design. It was originally developed at the University of California, Berkeley, in 2010 and has since grown into a global collaboration of researchers and industry experts.

RISC-V follows the Reduced Instruction Set Computer (RISC) design philosophy, which emphasizes a small and streamlined set of instructions that are easy to decode and execute. It provides a base instruction set, such as RV32I, with optional extensions for additional capabilities. For example, RV32F supports single-precision floating-point operations, while RV64 provides a 64-bit instruction set.

A major advantage of RISC-V is its open specification. The ISA specifications, reference implementations, and software tools are available for designers to study and implement their own processors.

### How Software Applications Run on Hardware

Software applications rely on system software to translate programs into instructions that hardware can execute. Key components include the operating system, compiler, and assembler:

- **Operating System (OS):** Manages resources such as memory, process scheduling, and input/output operations, and provides an environment for applications.
- **Compiler:** Translates a high-level language, such as C, into instructions for the target architecture.
- **Assembler:** Converts assembly-language instructions into machine code that can be executed by the processor.

The generated instructions must match the instruction set architecture of the target processor, such as MIPS, x86, x64, or RISC-V.

## Open-Source ASIC Design

A digital ASIC design flow requires three major elements: **RTL IPs, EDA tools, and a Process Design Kit (PDK)**.

![Open-source ASIC requirements](https://github.com/KanishR1/vsd_openlane_workshop/assets/88330171/7c3b4a4d-ff10-4b12-89db-0e6c8cb6a612)

### RTL IPs

RTL IPs (Register Transfer Level Intellectual Property) are reusable digital hardware blocks described at the register-transfer level using a hardware description language (HDL), such as Verilog or VHDL.

They can be developed in-house or obtained from IP vendors. Reusing verified IP blocks can improve productivity, reduce development time, and support the integration of complex systems.

### EDA Tools

Electronic Design Automation (EDA) tools are software applications used to design, develop, and analyze electronic systems, including integrated circuits, printed circuit boards, and other electronic components. They automate many design tasks and help improve implementation efficiency.

### Process Design Kit (PDK)

A Process Design Kit (PDK) is a collection of files that models a semiconductor fabrication process for use by design tools.

PDKs commonly include technology information, device models, design rules, and libraries. Many foundry PDKs are proprietary, while open-source PDKs make it possible for a wider community to explore and develop ASIC designs.

Examples include **Sky130, GF180MCU, and ASAP7**.

## RTL-to-GDSII Flow

![Simplified RTL-to-GDSII flow](https://github.com/KanishR1/vsd_openlane_workshop/assets/88330171/9ebd56da-1b8f-4f62-8ab0-9a0db0a0a1fc)

The RTL-to-GDSII process takes a hardware description through implementation and verification stages to produce the physical layout data used for fabrication.

1. **RTL Design:** Describe the digital circuit using an HDL such as Verilog or VHDL. The RTL specifies the circuit's functionality, data paths, and register behavior.

2. **RTL Synthesis:** Convert the RTL into a gate-level netlist by mapping the logic to cells in a standard-cell library and optimizing for area, power, and timing.

3. **Floorplanning and Power Planning:** Define the chip and core dimensions, organize the layout, plan major blocks and I/O locations, and establish the power-distribution structure.

4. **Placement:** Assign physical locations to standard cells while considering wirelength, delay, congestion, and design constraints.

5. **Clock Tree Synthesis (CTS):** Build the clock distribution network so that clock signals reach sequential elements with controlled skew and insertion delay.

6. **Routing:** Connect the placed cells and I/O pins using metal wires and vias while observing design rules and managing congestion and signal integrity.

7. **Sign-off:** Perform final checks and analyses to verify functionality, timing, power, and physical correctness.

8. **GDSII Generation:** Generate the final layout database containing the geometric information needed for semiconductor fabrication.

## OpenLane Overview

OpenLane is an automated RTL-to-GDSII flow built from open-source tools, including OpenROAD, Yosys, Magic, Netgen, CVC, SPEF-Extractor, KLayout, and supporting scripts.

It brings together the major ASIC implementation stages and allows users to configure the flow through design configuration files.

The flow integrates tools for the following tasks:

| Stage | Tools / Components |
|---|---|
| RTL synthesis and technology mapping | Yosys and ABC |
| Static timing analysis | OpenSTA |
| Floorplanning | `init_fp`, `ioPlacer`, PDN, and tapcell |
| Global placement | RePlAce |
| Resizing and optimization | Resizer and related optimization components |
| Detailed placement | OpenDP |
| Clock tree synthesis | TritonCTS |
| Global routing | FastRoute |
| Detailed routing | TritonRoute |
| Parasitic extraction | OpenRCX / SPEF-Extractor |
| GDSII streaming and layout viewing | Magic and KLayout |
| DRC checks | Magic and KLayout |
| LVS checks | Netgen |
| Antenna checks | Magic |
| Circuit validity checks | CVC |

![OpenLane flow](https://github.com/KanishR1/vsd_openlane_workshop/assets/88330171/87ecc681-ab20-4c14-adae-a72c5cacfc70)

## OpenLane Installation

The following commands document the installation environment used for this flow. Package names and installation steps may differ across operating-system and OpenLane versions.

### Install Dependencies

Run in an Ubuntu terminal:

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt install -y build-essential python3 python3-venv python3-pip make git
```

### Install Docker

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update

sudo apt install docker-ce docker-ce-cli containerd.io

sudo docker run hello-world

sudo groupadd docker
sudo usermod -aG docker $USER
sudo reboot
```

After restarting, verify Docker:

```bash
sudo docker run hello-world
```

### Install OpenLane and Prepare the Designs

```bash
cd "$HOME"

git clone https://github.com/The-OpenROAD-Project/OpenLane --recurse-submodules

cd OpenLane

make
make test
```

The original setup instructions then copy the example CI designs into the designs directory:

```bash
cd /home/kanish/OpenLane/designs/ci

cp -r * ../
```

Change `/home/kanish/` to the relevant path for your system.

## Running OpenLane

Enter the OpenLane directory, start the container, and launch the interactive flow:

```bash
cd ~/OpenLane

make mount

./flow.tcl -interactive
```

In the OpenLane interactive shell, load the flow and prepare the example design:

```tcl
package require openlane 0.9

prep -design picorv32a
```

The individual implementation stages can then be run from the interactive shell.

## Synthesis

Run synthesis from the OpenLane interactive shell:

```tcl
run_synthesis
```

The synthesized Verilog netlist is written under the design's run directory. The following is an example path and run tag; the actual run directory on your system will differ:

```bash
cd /home/kanish/OpenLane/designs/picorv32a/runs/RUN_2023.09.08_13.53.29/results/synthesis

vim picorv32a.v
```

![Synthesized PicoRV32 netlist](./images/pic_net.png)

### Synthesis Report

To inspect the synthesis report:

```bash
cd /home/kanish/OpenLane/designs/picorv32a/runs/RUN_2023.09.08_13.53.29/reports/synthesis

vim 1-synthesis.AREA_0.stat.rpt
```

The recorded synthesis report contains the following summary:

```text
Number of wires:               9824
Number of wire bits:          10206
Number of public wires:        1512
Number of public wire bits:    1894
Number of memories:               0
Number of memory bits:            0
Number of processes:              0
Number of cells:              10104
```

The cell breakdown recorded in the report includes:

```text
sky130_fd_sc_hd__a2111o_2       2
sky130_fd_sc_hd__a211o_2      101
sky130_fd_sc_hd__a211oi_2       4
sky130_fd_sc_hd__a21bo_2       19
sky130_fd_sc_hd__a21boi_2       7
sky130_fd_sc_hd__a21o_2       414
sky130_fd_sc_hd__a21oi_2      127
sky130_fd_sc_hd__a221o_2       65
sky130_fd_sc_hd__a221oi_2       1
sky130_fd_sc_hd__a22o_2       197
sky130_fd_sc_hd__a22oi_2        2
sky130_fd_sc_hd__a2bb2o_2      16
sky130_fd_sc_hd__a311o_2       38
sky130_fd_sc_hd__a31o_2        90
sky130_fd_sc_hd__a31oi_2       10
sky130_fd_sc_hd__a32o_2        89
sky130_fd_sc_hd__a41o_2         2
sky130_fd_sc_hd__and2_2       283
sky130_fd_sc_hd__and2b_2       32
sky130_fd_sc_hd__and3_2        77
sky130_fd_sc_hd__and3b_2       76
sky130_fd_sc_hd__and4_2        46
sky130_fd_sc_hd__and4b_2        6
sky130_fd_sc_hd__and4bb_2       3
sky130_fd_sc_hd__buf_1       2735
sky130_fd_sc_hd__buf_2         16
sky130_fd_sc_hd__conb_1        106
sky130_fd_sc_hd__dfxtp_2      1596
sky130_fd_sc_hd__inv_2          83
sky130_fd_sc_hd__mux2_2       1817
sky130_fd_sc_hd__mux4_2        323
sky130_fd_sc_hd__nand2_2       250
sky130_fd_sc_hd__nand2b_2        2
sky130_fd_sc_hd__nand3_2        18
sky130_fd_sc_hd__nand3b_2        3
sky130_fd_sc_hd__nand4_2         2
sky130_fd_sc_hd__nor2_2        185
sky130_fd_sc_hd__nor3_2         11
sky130_fd_sc_hd__nor3b_2         3
sky130_fd_sc_hd__nor4_2          4
sky130_fd_sc_hd__nor4b_2         3
sky130_fd_sc_hd__o2111a_2         1
sky130_fd_sc_hd__o211a_2       224
sky130_fd_sc_hd__o211ai_2         6
sky130_fd_sc_hd__o21a_2         154
sky130_fd_sc_hd__o21ai_2         94
sky130_fd_sc_hd__o21ba_2         15
sky130_fd_sc_hd__o21bai_2         3
sky130_fd_sc_hd__o221a_2         19
sky130_fd_sc_hd__o221ai_2         1
sky130_fd_sc_hd__o22a_2           26
sky130_fd_sc_hd__o22ai_2           1
sky130_fd_sc_hd__o2bb2a_2          7
sky130_fd_sc_hd__o311a_2          31
sky130_fd_sc_hd__o311ai_2          2
sky130_fd_sc_hd__o31a_2            21
sky130_fd_sc_hd__o31ai_2            2
sky130_fd_sc_hd__o32a_2            14
sky130_fd_sc_hd__o41a_2             1
sky130_fd_sc_hd__or2_2           337
sky130_fd_sc_hd__or2b_2            20
sky130_fd_sc_hd__or3_2           102
sky130_fd_sc_hd__or3b_2            17
sky130_fd_sc_hd__or4_2             29
sky130_fd_sc_hd__or4b_2              6
sky130_fd_sc_hd__xnor2_2             78
sky130_fd_sc_hd__xor2_2              29

Chip area for module '\picorv32': 102957.494400
```

### Flop Ratio

The recorded flop ratio is:

```text
Flop ratio = Number of D flip-flops / Total number of cells
           = 1596 / 10104
           = 0.1579
```

## Floorplanning and Placement

### Utilization Factor and Aspect Ratio

- **Utilization Factor** is the ratio of the area occupied by the netlist to the total core area.

```text
Utilization Factor = Area occupied by netlist / Total area of the core
```

- **Aspect Ratio** is the ratio of core height to core width.

```text
Aspect Ratio = Height of Core / Width of Core
```

An aspect ratio of 1 corresponds to a square core.

<img width="307" alt="Utilization and floorplan illustration" src="https://github.com/KanishR1/vsd_openlane_workshop/assets/88330171/357c02fa-b849-41a1-8720-8c47094c220e">

### Pre-placed Cells and Decoupling Capacitors

Pre-placed cells are larger or predefined blocks, such as memory blocks and other functional units, that are positioned before standard-cell placement and routing. They can support performance optimization, IP integration, and power optimization.

Decoupling capacitors are placed close to power-hungry blocks to provide a local charge reservoir during switching events. They help reduce supply-voltage fluctuations and noise by supplying transient current locally and replenishing their charge from the power supply between switching events.

![Pre-placed cell illustration](https://github.com/KanishR1/vsd_openlane_workshop/assets/88330171/6b36fb30-980c-48ab-8c27-895f9e740867)

### Power Planning

Power planning defines how power and ground are distributed throughout the IC. Multiple VDD and GND connection points help distribute current across the design and can reduce the impact of voltage drop, ground bounce, and supply noise.

![Power planning illustration](https://github.com/KanishR1/vsd_openlane_workshop/assets/88330171/2ba3adcf-8a1d-4ef6-9e14-11a9e5cb0608)

### Pin Placement

Pin placement determines where input, output, power, and ground pins are located. Placement affects signal connectivity, routing complexity, signal integrity, power delivery, and the ease of manufacturing and testing.

### Run Floorplanning and Placement

From the OpenLane interactive shell, run:

```tcl
run_floorplanning

run_placement
```

![Floorplanning result](./images/floorplan_op.png)

To view the floorplan in Magic, use the relevant technology file, LEF, and DEF for your run. The following command shows the original example paths:

```bash
cd /home/kanish/Physical-Design-Using-Openlane/OpenLane/designs/picorv32a/runs/RUN_2023.09.10_16.53.19/results/floorplanning

magic -T /home/kanish/.volare/sky130A/libs.tech/magic/sky130A.tech lef read ../../tmp/merged.nom.lef def read picorv32.def &
```

![Floorplan in Magic](./images/magic_fp_view.png)

The placement stage assigns legal locations to standard cells. It seeks to reduce wirelength and delay while meeting placement and design constraints.

![Placement result](./images/placement_op.png)

To view the placement in Magic:

```bash
cd /home/kanish/Physical-Design-Using-Openlane/OpenLane/designs/picorv32a/runs/RUN_2023.09.10_16.53.19/results/placement

magic -T /home/kanish/.volare/sky130A/libs.tech/magic/sky130A.tech lef read ../../tmp/merged.nom.lef def read picorv32.def &
```

![Placement in Magic](./images/placement_magic.png)

## Standard-Cell Design and Characterization

A standard-cell library contains information about the cells available for implementation, including their function, dimensions, drive strength, and threshold-voltage options.

A typical standard-cell design and characterization flow includes:

1. **Inputs:** PDK files, DRC and LVS rules, SPICE models, library information, and user-defined specifications.
2. **Design:** Circuit design, layout design, parasitic extraction, and characterization for timing, noise, and power.
3. **Outputs:** CDL, LEF, GDSII, extracted SPICE netlists, and timing, noise, and power `.lib` files.

### Standard-Cell Characterization Flow

A typical characterization sequence includes:

1. Read the model and technology files.
2. Read the extracted SPICE netlist.
3. Recognize the behavior of the cells.
4. Read the subcircuits.
5. Attach power sources.
6. Apply the characterization stimulus.
7. Specify output capacitance loads.
8. Provide the simulation commands.

The source material identifies **GUNA** as the characterization software used to process these inputs and generate timing, noise, and power models.

### Timing Thresholds

Timing libraries use threshold definitions to specify where input and output transitions are measured.

| Timing Definition | Value |
|---|---:|
| `slew_low_rise_thr` | 20% |
| `slew_high_rise_thr` | 80% |
| `slew_low_fall_thr` | 20% |
| `slew_high_fall_thr` | 80% |
| `in_rise_thr` | 50% |
| `in_fall_thr` | 50% |
| `out_rise_thr` | 50% |
| `out_fall_thr` | 50% |

### Propagation Delay and Transition Time

**Propagation Delay** is the difference between the time when the input reaches its specified threshold and the time when the output reaches its specified threshold.

```text
Propagation delay = time(out_thr) - time(in_thr)
```

**Transition Time** measures how long a signal takes to move between logic levels. It is commonly measured between 10% and 90%, or between 20% and 80%, of the signal range.

```text
Rise transition time = time(slew_high_rise_thr) - time(slew_low_rise_thr)

Fall transition time = time(slew_high_fall_thr) - time(slew_low_fall_thr)
```

## Inverter Layout and SPICE Simulation

### Switching Threshold

The switching threshold, `Vm`, of a CMOS inverter is the input voltage at which the inverter changes its output state. It is an important characteristic when evaluating inverter behavior.

Static analysis examines stable operating conditions, while dynamic analysis examines switching behavior, delays, and transitions.

![Inverter switching threshold](./images/img.png)

### View an Inverter Layout in Magic

The following commands clone the standard-cell design example and open the inverter layout:

```bash
git clone https://github.com/nickson-jose/vsdstdcelldesign.git

magic -T ./libs/sky130A.tech sky130_inv.mag &
```

![Inverter standard-cell layout](./images/vsd_std_cell.png)

### Summary of the 16-mask CMOS Process

The documented 16-mask CMOS process includes the following stages:

1. Substrate preparation.
2. N-well formation.
3. P-well formation.
4. Gate-oxide deposition.
5. Polysilicon deposition.
6. Polysilicon masking and etching.
7. N-well masking and implantation.
8. P-well masking and implantation.
9. Source/drain implantation.
10. Gate formation.
11. Source/drain masking and etching.
12. Contact and via formation.
13. Metal deposition.
14. Metal masking and etching.
15. Passivation-layer deposition.
16. Final testing and packaging.

![16-mask CMOS fabrication process](./images/16_step.png)

### SPICE Extraction from Magic

Run the following commands in the Magic `tkcon` window to extract the circuit and its parasitics:

```tcl
extract all

ext2spice cthresh 0 rthresh 0

ext2spice
```

The `ext2spice` command converts the extracted `.ext` file into a SPICE netlist. The `cthresh` and `rthresh` settings in this example request extraction of parasitic capacitance and resistance.

The extracted SPICE netlist is then prepared for simulation. The following is the example inverter netlist from the source material:

```spice
* SPICE3 file created from sky130_inv.ext - technology: sky130A

.option scale=0.01u
.include ./libs/pshort.lib
.include ./libs/nshort.lib

* .subckt sky130_inv A Y VPWR VGND
M1000 Y A VGND VGND nshort_model.0 w=35 l=23
+ ad=1.44n pd=0.152m as=1.37n ps=0.148m
M1001 Y A VPWR VPWR pshort_model.0 w=37 l=23
+ ad=1.44n pd=0.152m as=1.52n ps=0.156m

VDD VPWR 0 3.3V
VSS VGND 0 0V
Va A VGND PULSE(0V 3.3V 0 0.1ns 0.1ns 2ns 4ns)

C0 A VPWR 0.0774f
C1 VPWR Y 0.117f
C2 A Y 0.0754f
C3 Y VGND 2f
C4 A VGND 0.45f
C5 VPWR VGND 0.781f
* .ends

.tran 1n 20n
.control
run
.endc
.end
```

Run the simulation from a terminal:

```bash
ngspice sky130_inv.spice
```

Plot the waveform:

```text
plot y vs time a
```

![NGSpice waveform](./images/ngspice_plt.png)

### Inverter Timing Measurements

The source material records four timing parameters for the inverter:

- **Rise Transition:** Output transition from 20% to 80% of its maximum value.
- **Fall Transition:** Output transition from 80% to 20% of its maximum value.
- **Cell Rise Delay:** Difference between the 50% output-rise time and the 50% input-fall time.
- **Cell Fall Delay:** Difference between the 50% output-fall time and the 50% input-rise time.

The recorded measurements are:

| Parameter | Calculation | Recorded Value |
|---|---|---:|
| Rise transition | `2.25421 - 2.18636` | `0.006785 ns / 67.85 ps` |
| Fall transition | `4.09605 - 4.05554` | `0.04051 ns / 40.51 ps` |
| Cell rise delay | `2.21701 - 2.14989` | `0.06689 ns / 66.89 ps` |
| Cell fall delay | `4.07816 - 4.05011` | `0.02805 ns / 28.05 ps` |

## Integrating a Custom Standard Cell

### Naming the Cell and Generating LEF

In Magic's `tkcon` window, save the custom cell using the name:

```text
sky130_vsdinv.mag
```

Generate the LEF file with:

```tcl
lef write
```

This creates `sky130_vsdinv.lef`.

### Configure the Custom Cell for an ASIC Design

Copy the custom LEF and the relevant typical, slow, and fast Liberty files into the `src` directory of the `picorv32a` design.

The source material uses the following `config.tcl` settings:

```tcl
# Design
set ::env(DESIGN_NAME) "picorv32a"
set ::env(VERILOG_FILES) "$::env(DESIGN_DIR)/src/picorv32a.v"

set ::env(CLOCK_PORT) "clk"
set ::env(CLOCK_NET) $::env(CLOCK_PORT)

set ::env(GLB_RESIZER_TIMING_OPTIMIZATIONS) {1}

set ::env(LIB_SYNTH) "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__typical.lib"
set ::env(LIB_SLOWEST) "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__slow.lib"
set ::env(LIB_FASTEST) "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__fast.lib"
set ::env(LIB_TYPICAL) "$::env(OPENLANE_ROOT)/designs/picorv32a/src/sky130_fd_sc_hd__typical.lib"

set ::env(EXTRA_LEFS) [glob $::env(OPENLANE_ROOT)/designs/$::env(DESIGN_NAME)/src/*.lef]

set filename $::env(DESIGN_DIR)/$::env(PDK)_$::env(STD_CELL_LIBRARY)_config.tcl

if { [file exists $filename] == 1} {
    source $filename
}
```

After `make mount`, integrate the LEF and run synthesis:

```tcl
prep -design picorv32a -tag RUN_2023.09.09_20.37.18 -overwrite

set lefs [glob $::env(DESIGN_DIR)/src/*.lef]

add_lefs -src $lefs

run_synthesis
```

![Custom LEF integration](./images/my_lef.png)

### Delay Tables

Cell delay depends on both the input transition (slew) and the output load capacitance.

Even when two instances use the same cell, their delays can differ because their input slews and output loads differ. For example, a long interconnect can degrade the input transition compared with a short interconnect.

Timing libraries represent this behavior using delay tables indexed by input slew and output load. When a requested value lies between characterized table entries, the timing engine uses interpolation to estimate the corresponding delay.

![Delay table](./images/delay_tab.png)

### Custom-Cell Flow Observations

The source material records that synthesis completed with positive slack and that the timing constraints were met.

During floorplanning, the run placed 504 endcaps and 6,731 tapcells across 275 original rows.

After placement, the layout can be checked in Magic. The example command is:

```bash
magic -T /home/kanish/OpenLane/vsdstdcelldesign/libs/sky130A.tech lef read tmp/merged.nom.lef def read results/floorplan/picorv32a.def &
```

![Custom-cell placement view](./images/my_lef.png)

## Static Timing Analysis

### Post-Synthesis Timing Analysis with OpenSTA

The source material performs timing analysis outside the OpenLane flow using OpenSTA and a `pre_sta.conf` configuration file:

```bash
sta pre_sta.conf
```

The base SDC file is copied into the design's source directory. The example command is:

```bash
cp my_base.sdc /home/kanish/OpenLane/designs/picorv32a/src/
```

![Base SDC file](./images/my_base.png)

Before CTS, the clock is treated as ideal because the clock distribution network has not yet been built. The source material therefore discusses setup analysis at the placement stage.

### Setup Time and Setup Slack

- **Setup Time:** The minimum time for data to be stable before the active clock edge so that a sequential element can capture it correctly.
- **Setup Slack:** The difference between data required time and data arrival time.

```text
Setup slack = Data required time - Data arrival time
```

### Clock Uncertainty, Jitter, and Skew

Clock uncertainty represents variation in clock arrival or the clock period that must be considered during timing analysis. The source material identifies jitter, skew, and margin as contributors to clock uncertainty.

- **Clock Jitter:** Deviation of a clock edge from its ideal or expected position.
- **Clock Skew:** Difference in clock arrival time between clock sinks.

The source material also notes that cell upsizing (replacing a cell with a higher-drive-strength version) can improve slack in some paths. Any optimization must still be checked against area, power, and other timing constraints.

## Clock Tree Synthesis

Clock tree synthesis builds the clock distribution network so the clock reaches sequential elements with controlled skew and insertion delay.

The choice of topology depends on the design's physical dimensions, clock requirements, power goals, and implementation constraints.

### Common CTS Topologies

- **Balanced Tree:** Distributes the clock through a tree structure intended to provide similar path delays to clock sinks.
- **H-tree:** Uses a hierarchical H-shaped structure and is useful for distributing clocks across large, regular regions.
- **Star:** Distributes the clock from a central point to the sinks; it can simplify distribution but may require many buffers near the source.
- **Global-Local:** Uses a global network to reach major clock regions and local trees within each region.
- **Mesh:** Uses a grid of clock wires, with sinks connected to nearby portions of the mesh. It can be useful in regular structures such as memory arrays.
- **Adaptive CTS:** Adjusts the clock-tree structure according to timing and congestion constraints.

### Clock Crosstalk and Shielding

Crosstalk can cause data corruption, timing violations, and additional power consumption. Layout and routing optimization, shielding, and suitable clock-distribution strategies can help reduce coupling and interference.

Clock shielding is used to isolate clock routes from nearby signal wires and reduce unwanted coupling.

Multiple clock domains also require appropriate domain handling to prevent unintended clock interactions and synchronization problems.

### Run CTS

The source material describes implementing an H-tree using a midpoint strategy and using clock buffers or inverters to balance clock arrival times.

It also notes that if earlier timing optimization modifies the netlist, the updated Verilog should be written out and the synthesis, floorplanning, and placement stages rerun before CTS.

Run CTS from the OpenLane interactive shell:

```tcl
run_cts
```

The recorded post-CTS slack values are:

```text
Setup: 12.97
Hold:   0.23
```

The source material reports that neither value was violating in that run. After CTS, timing analysis uses propagated clocks rather than ideal clocks.

### Post-CTS Timing Analysis in OpenROAD

The following commands are the recorded example for loading the design database and reporting timing:

```tcl
openroad

read_lef <path of merged.nom.lef>

read_def <path of def>

write_db pico_cts.db

read_db pico_cts.db

read_verilog /home/kanish/OpenLane/designs/picorv32a/runs/RUN_09-09_11-20/results/synthesis/picorv32a.v

read_liberty $::env(LIB_SYNTH_COMPLETE)

read_sdc /home/kanish/OpenLane/designs/picorv32a/src/my_base.sdc

set_propagated_clock [all_clocks]

report_checks -path_delay min_max -format full_clock_expanded -digits 4
```

![Post-CTS slack report](./images/slack.png)

![Post-CTS slack report](./images/slack1.png)

## Routing and Physical Verification

### Maze Routing and Lee's Algorithm

Routing establishes physical connections between source and target pins.

The Lee maze-routing algorithm explores a routing grid by expanding from a source point and assigning increasing labels to neighboring grid cells until the target is reached. The resulting labels can be used to trace a path between the pins.

The algorithm can find a route through a grid, but its search can become time-consuming for very large routing problems with millions of pins.

![Maze routing illustration](./images/rt.PNG)

### Design Rule Check (DRC)

Design Rule Check (DRC) verifies that the layout obeys the manufacturing rules defined by the process technology.

Examples of physical routing rules include:

- Minimum wire width.
- Minimum spacing between wires.
- Minimum wire pitch.
- Via width and via spacing.

A short violation may be addressed by changing the routing layer, subject to the applicable via and metal-layer design rules.

### Global and Detailed Routing

Routing in EDA tools is commonly divided into two stages:

- **Global Routing:** Divides the routing region into coarse grid cells and estimates routing paths and guides. The documented OpenLane flow uses FastRoute for this stage.
- **Detailed Routing:** Uses finer routing geometry and the global-routing guides to create actual wire and via connections. The documented flow uses TritonRoute.

### TritonRoute

TritonRoute performs detailed routing while respecting the preprocessed route guides and design constraints.

Its documented operations include:

- Analyzing route-guide directions.
- Splitting non-directional guides into smaller segments.
- Merging touching or orthogonal guides where appropriate.
- Bridging parallel guides using another routing layer when needed.
- Maintaining connectivity between pins, routing guides, and adjacent metal layers through access points and vias.

**Access Point (AP):** An on-grid point on a metal route guide used to connect to lower-layer segments, pins, I/O ports, or upper-layer segments.

**Access Point Cluster (APC):** A group of access points derived from the same lower-layer segment, pin, I/O port, or upper-layer guide.

The source material describes TritonRoute as using a mixed-integer linear programming (MILP)-based panel-routing scheme with intra-layer parallel and inter-layer sequential routing.

#### TritonRoute Inputs and Outputs

```text
Inputs:  LEF, DEF, and preprocessed route guides

Output:  Detailed routing solution with optimized wirelength and via count

Constraints: Route-guide honoring, connectivity, and design rules
```

### Run Routing

Before routing, ensure that `CURRENT_DEF` points to the PDN DEF file.

Then run the routing stage from the OpenLane interactive shell:

```tcl
run_routing
```

Routing options and optimization strategies can be configured in `config.tcl`. Different routing strategies can trade off optimization quality and runtime.

The source material records an approximate runtime of 30 minutes for the default `picorv32a` configuration in the version used for that exercise, and reports zero DRC violations for the documented run.

### View the Routed Layout in Magic

The routed design can be opened in Magic from the routing results directory. The following command is the recorded example:

```bash
magic -T /home/kanish/OpenLane/vsdstdcelldesign/libs/sky130A.tech lef read tmp/merged.nom.lef def read results/routing/picorv32a.def &
```

![Final routed layout](./images/final.png)

## Power Distribution Network

In the documented OpenLane flow, Power Distribution Network (PDN) generation is performed after CTS and post-CTS timing analysis.

The source material checks the current DEF using:

```tcl
echo $::env(CURRENT_DEF)
```

It then prepares the design and generates the PDN:

```tcl
prep -design picorv32a -tag Run_12.07.10.11

gen_pdn
```

The PDN generation step creates the power structures used to distribute supply and ground connections through the design:

- Power rings, straps, and standard-cell rails are created.
- Power is drawn from the VDD and VSS pads to the power rings.
- Horizontal and vertical straps distribute power from the rings.
- The straps connect to standard-cell rails, which supply the standard cells.
- Vias connect the required metal layers.

The recorded example uses metal layers 4 and 5 for straps and metal layer 1 for standard-cell rails. It also notes a track pitch of 2.72 for the standard-cell arrangement described in that design.

![Power distribution layout](./images/lay.png)

## References

1. https://www.eng.biu.ac.il/temanad/digital-vlsi-design/
2. https://github.com/bhargav-vlsi/Physical_design_open_lane
3. https://github.com/alwinshaju08/Physicaldesign_openlane

## Acknowledgements

The source material acknowledges the contributions and guidance of:

1. Kunal Ghosh, Founder, VSD Corp. Pvt. Ltd.
2. Sumanto Kar, Senior Project Technical Assistant, IIT Bombay.
3. Alwin Shaju, IIIT Bangalore.
4. Adam Teman, Associate Professor, Bar-Ilan University, Israel.

---

**Note:** Some command examples contain machine-specific paths, run tags, and tool-version details from the original environment. Update those values to match your own OpenLane installation and run directories before executing the commands.

The image references under `./images/` require the corresponding files to exist in the repository's `images` folder.
