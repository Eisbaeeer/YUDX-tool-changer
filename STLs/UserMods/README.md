# YUDX Tool Changer – Kidbuild User Mods

## About

This collection contains unofficial Kidbuild user modifications for the YUDX tool changer, focusing on cable retention, contactless tool detection, CAN board mounting, enclosure improvements, dock serviceability and docking detection.

Each modification includes its own documentation, printable STL files and STEP CAD files for further customization.

## Available User Mods

| Preview | Modification | Description |
| --- | --- | --- | --- |
| [<img src="./Kidbuild/Tool/Tool_cable_long.png" width="240" alt="Extended tool cable holder">](./Kidbuild/Tool/) | **[Extended Tool Cable Holder](./Kidbuild/Tool/)** | Extended cable neck with a larger clamping area for improved cable retention. |
| [<img src="./Kidbuild/ToolDetector/HallSensor.png" width="240" alt="Hall sensor fan mount">](./Kidbuild/ToolDetector/) | **[Toolchanger Fan Mount with Hall Sensor](./Kidbuild/ToolDetector/)** | Integrated A3144 Hall sensor mount (flat TO-92S package) for contactless magnetic detection. Includes a magnet positioning guide. |
| [<img src="./Kidbuild/ToolBackplate_CAN-Board/LED-RGB.png" width="240" alt="FlyTool Lite enclosure with RGB LED">](./Kidbuild/ToolBackplate_CAN-Board/) | **[FlyTool Lite Case V02](./Kidbuild/ToolBackplate_CAN-Board/)** | Modified enclosure with Hall sensor mounting for tool docking detection, a chip-type WS2812 RGB status LED and additional ventilation openings. |
| [<img src="./Kidbuild/Extruder_Voron/Preview.png" width="240" alt="PG7 extruder connector and CAN adapter plate">](./Kidbuild/Extruder_Voron/) | **[PG7 Extruder Connector & Mellow Tool Lite CAN Adapter](./Kidbuild/Extruder_Voron/)** | Modified PG7 cable gland mounting, repositioned mounting holes and a dedicated adapter plate for the Mellow Tool Lite CAN board. |
| [<img src="./Kidbuild/Dock/Dock_v01.png" width="240" alt="Dock with latch release holes and magnet mount">](./Kidbuild/Dock/) | **[Dock with Latch Release Holes & Magnet Mount](./Kidbuild/Dock/)** | Non-destructive latch removal using 2 mm pins and an integrated Ø 6 mm × 3.2 mm magnet mount for contactless docking detection with the Hall sensor tool mod. |

## Additional Preview Details

| Tool detection – magnet position | FlyTool Lite – docking sensor | Dock – magnet mount and latch release |
| --- | --- | --- |
| [<img src="./Kidbuild/ToolDetector/MagnetMount.png" width="340" alt="Tool magnet position">](./Kidbuild/ToolDetector/) | [<img src="./Kidbuild/ToolBackplate_CAN-Board/Hall-sensor.png" width="340" alt="Docking Hall sensor position">](./Kidbuild/ToolBackplate_CAN-Board/) | [<img src="./Kidbuild/Dock/Dock_v01.png" width="340" alt="Dock magnet mount and latch release holes">](./Kidbuild/Dock/) |
| Magnet positioned on top of the tool screw. | Integrated Hall sensor mounting position for docking detection. | Dock magnet works with the FlyTool Lite Hall sensor to detect docking; 2 mm release holes allow latch removal. |

## Files & Installation

Open the corresponding modification folder for detailed descriptions, CAD files, previews and installation instructions.

- **STL:** Printable models for slicing and 3D printing.
- **STEP:** Editable CAD models for further customization.
- **PNG:** CAD previews and component positioning guides.

## Compatibility

These modifications are based on the YUDX tool changer design. The CAN board adapter is intended for the Mellow Tool Lite CAN board. Verify mechanical fit, cable routing, sensor switching, magnet alignment and electrical compatibility before operating the tool changer. Refer to the individual modification documentation for details.

## Credits

Based on the original YUDX tool changer design. Thanks to the original YUDX developers and community for their work.

User modifications by **Kidbuild**.

This collection is an unofficial community contribution and is not an official YUDX release.
