![](/Spirik/GEM/wiki/images/shields/shield-gem-u8g2-ks0108/PCB-GEM-U8g2-KS0108-Shield_photo.jpg)

U8g2/KS0108 shield carries pins to connect KS0108 based (or compatible) display and a potentiometer for contrast adjustment.

## Board

![](/Spirik/GEM/wiki/images/shields/shield-gem-u8g2-ks0108/PCB-GEM-U8g2-KS0108-Shield_v1_v18_canvas.png)

### Components

| Place          | Component                               | Links/Notes            |
|----------------|-----------------------------------------|------------------------|
| RST            | Push-button (momentary switch), 6x6mm   | Board reset, [Ali](https://www.aliexpress.com/item/32964302857.html), [Amazon](https://www.amazon.com/6X6X4-3-Tactile-Momentary-Arrival-Quality/dp/B0DQGV8C49) |
| J1-J5          | Male or female pin headers              | Headers to connect to display |
| R1             | 10K potentiometer, RM065                | Contrast adjustment, [Ali](https://www.aliexpress.com/item/3256802196400256.html), [Amazon](https://www.amazon.com/a14052600ux1117-Horizontal-Trimmer-Resistor-Potentiometer/dp/B00SWK15KE) |
| -              | Arduino stackable headers               | To stack on top of other shields |

## Operation

Сonnect KS0108 based (or compatible) display to headers `J1`-`J5` according to pinout printed on the silkscreen. Adjust contrast of the display (if necessary) by rotating `R1` potentiometer.

## Examples

U8g2/KS0108 shield can be used to replicate the following test benches:

* [[U8g2|Test-bench-for-U8g2-version]]

## Files

* [Autodesk Fusion .f3z](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-u8g2-ks0108/PCB-GEM-U8g2-KS0108-Shield_v1_v20.f3z) - project, containing schematic and board views
* [Gerber files .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-u8g2-ks0108/PCB-GEM-U8g2-KS0108-Shield_v1_v18_2025-01-28_repack.zip) - ZIP-archive of Gerber files (including .xln file for drilling)
* [Schematic .pdf](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-u8g2-ks0108/PCB-GEM-U8g2-KS0108-Shield_v1_v18_schematic.pdf) - PDF with schematic exported from Fusion project
* [SVGs .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-u8g2-ks0108/PCB-GEM-U8g2-KS0108-Shield_v1.0.0.zip) - ZIP-archive of SVG files that can be used for DIY fabrication of boards (including board outline, top and bottom copper layers, silkscreen layer)