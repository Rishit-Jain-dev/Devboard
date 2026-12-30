# Devboard
A custom devboard made in KiCad.

<img width="242" height="388" alt="Screenshot 2026-12-30 173959" src="https://github.com/user-attachments/assets/2a408fd9-7961-4c92-b399-d92d7d768a48" />

### Features

The devboard features:

- an ESP32 S3 WROOM 1 microcontroller
- addressable GPIO pins
- onboard indicator LED
- protected USB-C connection
- high-current power lines

### PCB

<img width="397" height="673" alt="Screenshot 2026-12-30 174013" src="https://github.com/user-attachments/assets/8e492137-8aa6-44ef-a320-4a875419cb5c" />

### Schematic

<img width="1116" height="780" alt="Screenshot 2026-12-30 174036" src="https://github.com/user-attachments/assets/8e0fdaea-8365-440f-8693-e85286e06860" />

## Ordering

1. Clone and extract this repository. All production files are found in the /productions directory.
2. Open up JLCPCB, and get to the "Order Now" screen.
3. Drag-and-drop or select through the file menu the orphkicad.zip file in production under the Gerber box at the top.
4. Set PCB settings as desired. We suggest:
    - Quantity - however much you please
    - PCB Color - Black
    - Surface Finish - ENIG (for that gold-colored look)
5. Scroll to the bottom and check "PCB Assembly"
6. Ensure PCBA type is set to Standard (or set to Economic if you don't want the neopixel)
7. Set PCBA Quantity as desired
8. Press "Next" on the right (x2)
9. Upload bom.csv and positions.csv to their corresponding file uploads (BOM File & CPL File)
10. _**Check D2, D3, SW1, SW2, and SW3**_ in BOM confirmation and press "Next"
11. Press "Next" in Component Placements confirmation.

