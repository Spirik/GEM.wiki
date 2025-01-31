![](/Spirik/GEM/wiki/images/shields/shield-gem-keydetector/PCB-KeyDetector-Shield_photo.jpg)

Keys shield carries 6 push-buttons (momentary switches) with a self locking switch to toggle between pull-up and pull-down resistor connection modes.

## Board

![](/Spirik/GEM/wiki/images/shields/shield-gem-keydetector/PCB-KeyDetector-Shield_v1_v78_canvas.png)

### Components

| Place          | Component                               | Links/Notes            |
|----------------|-----------------------------------------|------------------------|
| R1-R6          | 10K resistor, SMD 1206                  |                        |
| SW1-SW6, RST   | Push-button (momentary switch), 6x6mm   | [Ali](https://www.aliexpress.com/item/32964302857.html), [Amazon](https://www.amazon.com/6X6X4-3-Tactile-Momentary-Arrival-Quality/dp/B0DQGV8C49) |
| SW0            | DPDT 6-pin self locking switch, 8x8mm   | [Ali](https://www.aliexpress.com/item/1795585531.html), [Amazon](https://www.amazon.com/Locking-Switch-Miniature-Self-Locking-Rectangle/dp/B07VNF9FDJ) |
| PWR            | Female or male pin headers, 2x3         | Spare headers with +5V and GND rails, optional |
| -              | Arduino stackable headers               | To stack on top of other shields |

## Operation

Push-buttons can be used either in pull-up mode (so the LOW means that the button is pressed - e.g. when using U8g2 library for key presses detection in provided examples) or pull-down mode (so the HIGH means that the button is pressed - e.g. when using KeyDtector library for key presses detection in provided examples) based on the position of `SW0` switch (not pressed - pull-up, pressed - pull-down).

Toggle switch `SW0` only when board is powered off to avoid potential short circuit caused by inner contacts bounce!

Silkscreen markings on the board indicate which GEM key identifier is sent when button is pressed when using with examples provided with the library.

## Examples

Keys shield can be used to replicate the following test benches:

* [[AltSerialGraphicLCD|Test-bench-for-AltSerialGraphicLCD-version]]
* [[U8g2|Test-bench-for-U8g2-version]]
* [[Adafruit GFX|Test-bench-for-Adafruit-GFX-version]]

## Files

* [Autodesk Fusion .f3z](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-keydetector/PCB-KeyDetector-Shield_v1_v82.f3z) - project, containing schematic and board views
* [Gerber files .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-keydetector/PCB-KeyDetector-Shield_v1_v79_2025-01-28_repack.zip) - ZIP-archive of Gerber files (including .xln file for drilling)
* [Schematic .pdf](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-keydetector/PCB-KeyDetector-Shield_v1_v78_schematic.pdf) - PDF with schematic exported from Fusion project
* [SVGs .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-keydetector/PCB-KeyDetector-Shield_v1.0.1.zip) - ZIP-archive of SVG files that can be used for DIY fabrication of boards (including board outline, top and bottom copper layers, silkscreen layer)