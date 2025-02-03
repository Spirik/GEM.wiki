![](/Spirik/GEM/wiki/images/shields/shield-gem-encoder/PCB-GEM-Encoder-Shield_photo.jpg)

Encoder shield carries rotary encoder with built-in button and configurable pins to connect SH1106 based (or compatible) display with I2C interface.

## Board

![](/Spirik/GEM/wiki/images/shields/shield-gem-encoder/PCB-GEM-Encoder-Shield_v1_v50_canvas.png)

### Components

| Place          | Component                               | Links/Notes            |
|----------------|-----------------------------------------|------------------------|
| EN1            | Rotary encoder with built-in button EC11| [Ali](https://www.aliexpress.com/item/4000669429876.html), [Amazon](https://www.amazon.com/Taiss-Detents-Points-Encoder-Diameter/dp/B07F24TRYG), [SparkFun](https://www.sparkfun.com/products/9117)                       |
| SW1, SW2       | DPDT 6-pin slide switch MS-22D16        | [Ali](https://www.aliexpress.com/item/3256802823354039.html), [Amazon](https://www.amazon.com/Jameco-Valuepro-MS22D16-Switch-Double/dp/B01N6XMKEM) |
| RST            | Push-button (momentary switch), 6x6mm   | Board reset, [Ali](https://www.aliexpress.com/item/32964302857.html), [Amazon](https://www.amazon.com/6X6X4-3-Tactile-Momentary-Arrival-Quality/dp/B0DQGV8C49) |
| J1             | Male pin headers, 1x3                   | Headers to set voltage for display |
| -              | Jumper cap                              | Cap to short headers J1, [Ali](https://www.aliexpress.com/item/3256805978535781.html) |
| J2             | Female or male pin headers, 1x4         | Headers to connect to display |
| PWR            | Female or male pin headers, 2x3         | Spare headers with +5V and GND rails, optional |
| -              | Arduino stackable headers               | To stack on top of other shields |

## Operation

Use rotary encoder as an input method for GEM. Optionally, connect SH1106 based (or compatible) display with I2C interface. Set switches `SW1` and `SW2` according to pinout of the display module (if compatible). Select voltage, required by the display, by shorting `J1` header with jumper cap (for either 5V or 3.3V supply). Connect display module (directly or via jumper wires) to `J2` headers.

Toggle switches `SW1` and `SW2` only when board is powered off to avoid potential short circuit caused by inner contacts bounce!

## Examples

Encoder/SH1106 shield can be used to replicate the following test benches:

* [[AltSerialGraphicLCD|Test-bench-with-rotary-encoder-for-AltSerialGraphicLCD-version]] (as an encoder input device)
* [[U8g2|Test-bench-with-rotary-encoder-for-U8g2-version]] (as both encoder input device and display connection)
* [[Adafruit GFX|Test-bench-with-rotary-encoder-for-Adafruit-GFX-version]] (as both encoder input device and display connection)

## Files

* [Autodesk Fusion .f3z](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-encoder/PCB-GEM-Encoder-Shield_v1_v56.f3z) - project, containing schematic and board views
* [Gerber files .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-encoder/PCB-GEM-Encoder-Shield_v1_v50_2025-01-28_repack.zip) - ZIP-archive of Gerber files (including .xln file for drilling)
* [Schematic .pdf](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-encoder/PCB-GEM-Encoder-Shield_v1_v50_schematic.pdf) - PDF with schematic exported from Fusion project
* [SVGs .zip](https://github.com/Spirik/GEM/wiki/images/shields/shield-gem-encoder/PCB-GEM-Encoder-Shield_v1.0.1.zip) - ZIP-archive of SVG files that can be used for DIY fabrication of boards (including board outline, top and bottom copper layers, silkscreen layer)