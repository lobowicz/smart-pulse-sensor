# smart-pulse-sensor

Firmware, analysis, and hardware assets for a MAX86916-based heart-rate (HR) sensing project. The repository includes Arduino-compatible code, signal filtering utilities, PCB files, and measurement data.

## What’s inside

- `Code/` — MAX86916 driver and filtering implementation (C++).
- `Use_examples/` — Arduino sketches that show how to read values and apply filtering.
- `Assets/` — diagrams and flowcharts used in documentation.
- `Datasheets/` — sensor and board datasheets (PDFs).
- `Measurements/` — sample measurement captures and plots.
- `PCB/` — board layout and schematic files.

## Hardware

- MAX86916 optical sensor
- Arduino Nano 33 BLE (or compatible)
- Supporting components per the schematic in `PCB/`

## Build & upload (Arduino)

1. Open the Arduino IDE.
2. Install the board package for the Arduino Nano 33 BLE.
3. Connect the board and select the correct port.
4. Open an example sketch from `Use_examples/`.
5. Upload and monitor the serial output.

## Notes

- Filtering utilities live in `cmFilter.*` and are used by the MAX86916 driver.
- The measurement data and plots are included for reference only.
