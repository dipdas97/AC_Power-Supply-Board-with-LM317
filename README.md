# AC Power Supply Board with LM317

An AC-to-DC adjustable linear power supply PCB designed in KiCad using the **LM317** voltage regulator.

![3D Board View](AC_Power%20Supply%20Board%20with%20LM317.png)

## Circuit Overview
- **Input & Protection:** AC input via `J1`, protected by fuse `F1` and controlled via switch `SW1`
- **Step-Down & Rectification:** On-board transformer `T1` followed by bridge rectifier `D1` and protection diodes (`D2`, `D3`)
- **Voltage Regulation:** `LM317` (`U1`) adjustable linear regulator with feedback/adjustment network (`R1`, `R2`, `RV1` potentiometer) and filtering capacitors (`C1`, `C2`, bulk electrolytics)
- **Output:** Regulated adjustable DC output via `J2`

## Repository Files
- `Step1A.kicad_pro`, `Step1A.kicad_sch`, `Step1A.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `Step1A.csv` — Bill of Materials (BOM)
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files
- `AC_Power Supply Board with LM317.png` — 3D PCB preview

## Safety Note
- This board interfaces with AC mains voltage at the input stage (`J1`, `F1`, `SW1`, `T1`). Proper mains isolation, creepage/clearance checks, and enclosure precautions are required before powering on.
