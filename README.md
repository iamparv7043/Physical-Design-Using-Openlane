# Physical Design of picorv32 Core on sky130 PDK

This repository documents an open-source digital ASIC implementation flow using **OpenLane** and the **Sky130 PDK**. It covers the RTL-to-GDSII process, floorplanning, placement, timing analysis, clock-tree synthesis, power distribution, routing, and physical verification.

## Contents

- [Introduction to RISC-V and Digital ASIC Design](#introduction-to-risc-v-and-digital-asic-design)
- [Open-Source ASIC Design](#open-source-asic-design)
- [RTL-to-GDSII Flow](#rtl-to-gdsii-flow)
- [OpenLane Overview](#openlane-overview)
- [OpenLane Installation](#openlane-installation)
- [Running OpenLane](#running-openlane)
- [Synthesis](#synthesis)
- [Floorplanning and Placement](#floorplanning-and-placement)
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

### Pre-placed Cells and Decoupling Capacitors

Pre-placed cells are larger or predefined blocks, such as memory blocks and other functional units, that are positioned before standard-cell placement and routing. They can support performance optimization, IP integration, and power optimization.

Decoupling capacitors are placed close to power-hungry blocks to provide a local charge reservoir during switching events. They help reduce supply-voltage fluctuations and noise by supplying transient current locally and replenishing their charge from the power supply between switching events.

### Power Planning

Power planning defines how power and ground are distributed throughout the IC. Multiple VDD and GND connection points help distribute current across the design and can reduce the impact of voltage drop, ground bounce, and supply noise.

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
