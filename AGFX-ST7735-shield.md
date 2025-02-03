![](/Spirik/GEM/wiki/images/shields/shield-gem-agfx-st7735/PCB-GEM-Adafruit-ST7735-Shield_photo.jpg)

AGFX/ST7735 shield carries pins to connect ST7735 based (or compatible) display and pins for selection of required voltage and backlight connection.

## Board

![](/Spirik/GEM/wiki/images/shields/shield-gem-agfx-st7735/PCB-GEM-Adafruit-ST7735-Shield_v1_v33_canvas.png)

### Components

| Place          | Component                               | Links/Notes            |
|----------------|-----------------------------------------|------------------------|
| R1-R3          | 1K resistor, SMD 1206                   | Optional resistors (if required by display, otherwise these connections can be bridged)                       |
| RST            | Push-button (momentary switch), 6x6mm   | Board reset, [Ali](https://www.aliexpress.com/item/32964302857.html), [Amazon](https://www.amazon.com/6X6X4-3-Tactile-Momentary-Arrival-Quality/dp/B0DQGV8C49) |
| J1             | Male or female pin headers, 1x8         | Headers to connect to display |
| J2             | Male pin headers, 1x3                   | Headers to set voltage for display |
| J3             | Male pin headers, 1x3                   | Headers to set backlight connection |
| -              | Jumper caps                             | Caps to short headers J2 and J3, [Ali](https://www.aliexpress.com/item/3256805978535781.html) |
| -              | Arduino stackable headers               | To stack on top of other shields |

## Operation

Select voltage, required by the display, by shorting `J2` header with jumper cap (for either 5V or 3.3V supply). Select backlight connection by shorting `J3` header with jumper cap (for either VCC or GND connection; may also work if not connected depending on the display module; custom voltage value can be supplied to BL header directly if required). Сonnect ST7735 based (or compatible) display to headers `J1` according to silkscreen markings.

Note that `R1`-`R3` resistors may not be required by every display module (or another value should be used), so it is advised to check applicable configuration on breadboard beforehand. If not required, these pads can be bridged by piece of wire or solder blob (or resistor with minimal value).

## Examples

AGFX/ST7735 shield can be used to replicate the following test benches:

* [[Adafruit GFX|Test-bench-for-Adafruit-GFX-version]]

## Files

* [Autodesk Fusion .f3z](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-agfx-st7735/PCB-GEM-Adafruit-ST7735-Shield_v1_v35.f3z) - project, containing schematic and board views
* [Gerber files .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-agfx-st7735/PCB-GEM-Adafruit-ST7735-Shield_v1_v33_2025-01-28_repack.zip) - ZIP-archive of Gerber files (including .xln file for drilling)
* [Schematic .pdf](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-agfx-st7735/PCB-GEM-Adafruit-ST7735-Shield_v1_v33_schematic.pdf) - PDF with schematic exported from Fusion project
* [SVGs .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-agfx-st7735/PCB-GEM-AGFX-ST7735-Shield_v1.0.0.zip) - ZIP-archive of SVG files that can be used for DIY fabrication of boards (including board outline, top and bottom copper layers, silkscreen layer)