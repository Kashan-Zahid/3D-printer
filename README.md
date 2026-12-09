

A DIY 3D printer project. This repository contains the CAD models, mechanical components, bill of materials, wiring documentation and Marlin firmware.

## CAD Design

The printer's mechanical design files and STEP models are available in the CAD directory.

- [CAD Files](CAD/)
- [STEP Models](CAD/)
- [Complete 3D Assembly](CAD/Assembly/)
- [Onshape CAD Assembly](https://cad.onshape.com/documents/2d0e4dd7efefab41d7d394a0/w/f666a1eea6e5720e04d2b79e/e/c688e925c2a8141e49cc0002?renderMode=0&uiState=6b190f10d3e727ceb1ee6bc9)

### CAD Assembly

![Complete Printer Assembly](Images/full-assembly.png)


## Wiring Diagrams

The wiring directory contains electrical connection diagrams and supporting documentation.

- [Wiring Directory](wiring/)
- [Main Wiring Diagram](wiring/main-wiring-diagram.png)

![Wiring Diagram](Images/wiring-diagram.png)

## Firmware

Marlin firmware source files:

- [Marlin Firmware](Fmware/Marlin/)

Firmware configuration must be adapted to the actual controller, motors, drivers, endstops, thermistors and heaters.

## Assembly and Documentation

- [Assembly Documentation](Documentation/Assembly/)
- [Electronics Documentation](Documentation/Electronics/)
- [Calibration Documentation](Documentation/Calibration/)
- [Build Guide](Documentation/Build_Guide/)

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
