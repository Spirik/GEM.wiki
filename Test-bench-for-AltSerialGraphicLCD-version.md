![](/Spirik/GEM/wiki/images/test-bench_GEM_hero_edited_1400.jpg)

Support for AltSerialGraphicLCD library should be enabled first, see [Configuration](https://github.com/Spirik/GEM#configuration) section of Readme for details.

The following basic configuration can be prepared in order to follow along with the examples provided with the library.

* [About](#about)
* [Parts List](#parts-list)
* [Schematic](#schematic)
* [Breadboard](#breadboard)
* [Use](#use)

## About

Test bench for AltSerialGraphicLCD version of library consists of 128x64 Graphic LCD screen with properly [[configured|Initial-setup]] SparkFun Graphic LCD Serial Backpack and 6 push-buttons (momentary switches) used to navigate through the menu: four directional controls, one Cancel, and one Ok.

Test bench can be replicated using custom [[shields|Shields]].

## Parts List

* Arduino UNO or compatible
* 128x64 Graphic LCD based on KS0108B chipset or compatible ([e.g.](https://www.sparkfun.com/products/710))
* [SparkFun Graphic LCD Serial Backpack](https://www.sparkfun.com/products/9352) with [[updated firmware|Initial-setup]]
* Six momentary switches
* Six 10kOhm resistors

## Schematic

Schematic is simple. Each switch is connected to the input pin 2 to 7 of Arduino using pulldown resistor (so the HIGH means that the button is pressed). Note, that this is different from how test bench for U8g2 version is wired. You may wish to implement additional debounce filtering to minify chances of false readings at the moment of button press (or try to increase value of the `debounceDelay` parameter of [KeyDetector](https://github.com/Spirik/KeyDetector) library, which is used in provided examples to detect button presses, during its initialization).

SparkFun Graphic LCD Serial Backpack is attached to LCD screen and connected to the 5V power source and to digital pins 8 and 9 of Arduino for serial communication via SoftwareSerial library.

![](/Spirik/GEM/wiki/images/ex_GEM_01_basic_schem_edited_1400_o.png)

## Breadboard

Connect one terminal of each momentary switch both to its corresponding Arduino input pin (2, 3, 4, 5, 6, 7) and to ground through 10kOhm pulldown resistor. Connect the opposite terminal to 5V.

Connect LCD screen to SparkFun Graphic LCD Serial Backpack through its 20 control pins. Connect TX pin of backpack to digital pin 8 of Arduino, connect RX pin of backpack to digital pin 9 of Arduino. Connect backpack to 5V power source and to ground (through its Vin and GND pins respectively).

![](/Spirik/GEM/wiki/images/ex_GEM_01_basic_bb_edited_1776_o.png)

## Use

This test bench is compatible with the [AltSerialGraphicLCD examples](https://github.com/Spirik/GEM/tree/master/examples/AltSerialGraphicLCD) supplied with the GEM library (if not stated otherwise). After compiling and uploading sketch to Arduino, wait while LCD screen boots and menu is being initialized and drawn to the screen. You now may use push-buttons to navigate and interact with the menu. See description of the specific example for details.