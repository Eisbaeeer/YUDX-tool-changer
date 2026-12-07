# YUDX User Mod – FlyTool Lite Case V02

## Description

This user modification for the YUDX toolchanger introduces an updated FlyTool Lite enclosure with an integrated Hall sensor mount for tool docking detection, a mounting position for a WS2812 RGB LED, and additional ventilation openings.

## Features

- **Hall sensor mount:** Integrated mounting position for detecting whether the tool is docked.
- **WS2812 RGB LED:** Integrated mounting position at the top of the enclosure for a chip-type addressable RGB LED, enabling customizable tool status indication.
- **Ventilation openings:** Additional slots on the enclosure walls to improve airflow and support heat dissipation.
- **Editable CAD model:** STEP and STL files are provided for further customization and 3D printing.

## Preview

### WS2812 RGB LED

The integrated mounting position accommodates a chip-type WS2812 RGB LED at the top of the enclosure.

![WS2812 RGB LED mounting position](./LED-RGB.webp)

### Hall Sensor – Tool Docking Detection

The integrated Hall sensor mounting position is intended to detect the docked tool using a suitable magnet.

![Hall sensor mounting position](./Hall-sensor.webp)

## Files

| File | Description |
| --- | --- |
| [FlyToolLite_Case_v02.stl](./FlyToolLite_Case_v02.stl) | Printable enclosure model |
| [FlyToolLite_Case_v02.step](./FlyToolLite_Case_v02.step) | Editable CAD model |
| [LED-RGB.png](./LED-RGB.png) | RGB LED mounting preview |
| [Hall-sensor.png](./Hall-sensor.png) | Hall sensor mounting preview |

## Installation

1. Print the modified enclosure using the provided STL file.
2. Install the Hall sensor in its designated mounting position.
3. Install the chip-type WS2812 RGB LED in the dedicated mounting position.
4. Install the FlyTool Lite board and route the wiring without obstructing the ventilation openings.
5. Connect the sensor and LED according to the board documentation and configure the corresponding firmware functions.
6. Verify Hall sensor switching, magnet alignment, LED operation, and mechanical clearance before using the toolchanger.

## Credits

Based on the original YUDX toolchanger design. Thanks to the YUDX developers and community for their work.

This is an unofficial user modification.
