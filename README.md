

A DIY 3D printer project. This repository contains the CAD models, mechanical components, bill of materials, wiring documentation and Marlin firmware.

## CAD Design

The printer's mechanical design files and STEP models are available in the CAD directory.

- [CAD Files](CAD/)
- [STEP Models](CAD/)
- [Complete 3D Assembly](CAD/Assembly/)
- [Onshape CAD Assembly](https://cad.onshape.com/documents/2d0e4dd7efefab41d7d394a0/w/f666a1eea6e5720e04d2b79e/e/c688e925c2a8141e49cc0002?renderMode=0&uiState=6b190f10d3e727ceb1ee6bc9)

### CAD Assembly

<img width="1447" height="814" alt="Screenshot From 2026-12-09 12-59-47" src="https://github.com/user-attachments/assets/7f142d11-801c-4ac9-af8b-8b5846c538ce" />

<img width="1447" height="814" alt="Screenshot From 2026-12-09 13-00-04" src="https://github.com/user-attachments/assets/61e58e7a-591e-430b-80d6-0b536e713861" />

<img width="1447" height="814" alt="Screenshot From 2026-12-09 13-00-12" src="https://github.com/user-attachments/assets/d4556d68-ae65-4a66-b0be-c2412a9d6f11" />



## Wiring Diagrams

The wiring directory contains electrical connection diagrams and supporting documentation.

- [Wiring Directory](wiring/)
- [Main Wiring Diagram](wiring/wiring.png)

![Wiring Diagram](Images/wiring-diagram.png)

## Firmware

Marlin firmware source files:

- [Marlin Firmware](Fmware/Marlin/)

Firmware configuration must be adapted to the actual controller, motors, drivers, endstops, thermistors and heaters.

## How Assemble

make a frame according to the cad file fited all the coresponding components in it screw them up and next thing is wirring the make wiring according to datasheet as well as [Wiring](Wiring/wiring.png)
after that connect the powersupply to the board as well upload the firmware and adjust the level of the bed and start printing 
## Bill of Materials

The complete component list, quantities, specifications and purchase information are provided below.

- [Download BOM CSV](BOM.csv)
- [BOM Directory](BOM/)

## Repository Structure

```text
3D-printer/
├── README.md
├── BOM.csv
├── BOM/
├── CAD/
├── PCB/
├── Fmware/
│   └── Marlin/
├── wiring/
├── Images/
├── Documentation/
│   ├── Assembly/
│   ├── Electronics/
│   ├── Calibration/
│   └── Build_Guide/
├── LICENSE
└── JOURNAL.md
```

## License

See [LICENSE](LICENSE) for project licensing information.

Marlin firmware retains its original license and copyright notices.

## Bill of Materials

<!-- Add your BOM table here. Include quantities, purchase links,
unit prices, shipping and total cost. -->
