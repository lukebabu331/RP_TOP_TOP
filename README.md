# RP_TOP_TOP
The RP_TOP_TOP project in VLSI stands for “Repeater Insertion for Timing Optimization.” It focuses on improving timing performance during the Physical Design phase of ASIC implementation. Byy optimizing repeater placement, the project aims to improve signal quality, reduce delay, and achieve timing closure with minimal violations.

Project Report 

RP_TOP_TOP – Repeater Insertion for Timing Optimization
Name: Bhimavarapu Luke Babu
Institute: Sumedha Institute of Technology
Completion Date: October 2025

Project Overview

The RP_TOP_TOP project in VLSI stands for 'Repeater Insertion for Timing Optimization'. It
focuses on improving timing performance during the Physical Design phase of ASIC
implementation. Repeaters are inserted to enhance signal integrity and mitigate delay, improving
timing closure with minimal violations.

Key Activities

• Synthesized RTL design and mapped to 28nm target library.
• Generated .sdc file and report_metrics from synthesis.
• Floorplanned macros, input/output ports, and core area.
• Standard cell placement, Clock Tree Synthesis, and Routing performed.
• Extracted reports and verified setup/hold timing closure.

Deliverables

Logic Synthesis Outputs: Gate-level netlist, .sdc file, report_metrics
PNR Outputs: DEF, Netlist, SPEF, GDSII, and QRC files
Results: Improved timing performance by minimizing violations

Project PDK Paths

RTL files – /proj1/projects/pd/projects_28nm/rp_top/design/syn_inputs
Netlist – /proj1/projects/pd/projects_28nm/rp_top/design/pnr_inputs
SDC – /proj1/projects/pd/projects_28nm/rp_top/design/pnr_inputs
.lib – /proj1/projects/pd/projects_28nm/common_inputs/synthesis_inputs/ccs/tcbn
Macro libs –
/proj1/projects/pd/projects_28nm/common_inputs/synthesis_inputs/NLDM/macro1_rptop_libs
.tlef – /proj1/projects/pd/projects_28nm/common_inputs/pnr_inputs/techlefs
.std_lef – /proj1/projects/pd/projects_28nm/common_inputs/pnr_inputs/std_lef
.qrc – /proj1/projects/pd/projects_28nm/common_inputs/pnr_inputs/qrc_files
.mmmc – /proj1/projects/pd/projects_28nm/rp_top/innovus_28nm/innovus_mmmc.tcl
.pg –
/proj1/projects/pd/projects_28nm/common_inputs/pnr_inputs/mmmc_pg_scripts/innovus_pg.tcl

Project Outcomes

• Converted technology-independent RTL to GDSII format.
• Optimized Power, Area, and Performance (PPA).
• Reduced congestion using blockages and keepout margins.
• Avoided crosstalk and electromigration via NDRs.
• Fixed setup and hold violations for clean timing closure.
• Enhanced circuit performance and reduced power consumption.
• Improved signal integrity and ensured compliance with 28nm standards.

My Role

As a Physical Design Trainee, Bhimavarapu Luke Babu was responsible for:
• Executing synthesis and PD flow using Genus & Innovus.
• Debugging floorplan and placement violations.
• Analyzing timing reports (setup/hold).
• Inserting repeaters for long nets.
• Achieving design closure through iterative optimization.

Prepared by: Bhimavarapu Luke Babu
Sumedha Institute of Technology
October 2025
