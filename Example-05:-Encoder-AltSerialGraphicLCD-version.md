![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_glcd_hero_edited_1400.jpg)

Additional documentation for an [example](https://github.com/Spirik/GEM/blob/master/examples) supplied with the GEM library that demonstrates usage of rotary encoder as an input source to navigate and interact with the menu.

* [About](#about)
* [Highlights](#highlights)
* [Parts List](#parts-list)
* [Schematic](#schematic)
* [Breadboard](#breadboard)
* [Sketch](#sketch)
* [Run](#run)

## About

This example extends [[Example 01: basic|Example-01:-Basic]] to use rotary encoder with built-in push-button as an input device. Demonstrates creation of simple one page menu with one editable menu item associated with `int` variable, one with `boolean` variable, and a button, pressing of which will result in `int` variable value printed to Serial monitor if `boolean` variable is set to `true`.

Second menu page with option select is added to better demonstrate operation of the menu with rotary encoder and use of `invertKeysDuringEdit()` method.

[KeyDetector](https://github.com/Spirik/KeyDetector) library (version 1.2.0 or later) is used to detect rotary encoder operation.

Unlinke the other examples, this example does not rely on the default Test bench configuration, please refer to the following sections for schematic and breadboard.

## Highlights

In this example it will be shown how to:

* create editable menu item associated with [`int` variable](https://github.com/Spirik/GEM/wiki/How-to#create-int-menu-item);
* create editable menu item associated with [`boolean` variable](https://github.com/Spirik/GEM/wiki/How-to#create-boolean-menu-item);
* create button with [basic action](https://github.com/Spirik/GEM/wiki/How-to#create-button-basic);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback-basic);
* create [submenu](https://github.com/Spirik/GEM/wiki/How-to#create-submenu);
* use custom input device to [control menu](https://github.com/Spirik/GEM/wiki/How-to#control-menu-from-your-sketch) from sketch.

## Parts List

* Arduino UNO or compatible
* Rotary encoder with built-in button ([e.g.](https://www.sparkfun.com/products/9117))
* 128x64 Graphic LCD based on KS0108B chipset or compatible ([e.g.](https://www.sparkfun.com/products/710))
* [SparkFun Graphic LCD Serial Backpack](https://www.sparkfun.com/products/9352) with [[updated firmware|Initial-setup]]

## Schematic

Schematic is simple. Three signal terminals of rotary encoder (two for rotation direction, one for button) are connected to the input pins of Arduino initilized with `INPUT_PULLUP` mode with internal pullup resistors activated (alternatively it is possible to connect terminals using external pullup 10kOhm resistors and `INPUT` mode). You may wish to implement additional debounce filtering to minify chances of false readings at the moment of button press (or try to increase value of the `debounceDelay` parameter during KeyDetector initialization).

SparkFun Graphic LCD Serial Backpack is attached to LCD screen and connected to the 5V power source and to digital pins 8 and 9 of Arduino for serial communication via SoftwareSerial library.

![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_glcd_schematic_schem_edited.png)

## Breadboard

Connect channel A output (also called channel 1, CLK, etc.) of encoder to Arduino input pin 2, channel B output (also called channel 2, DT, etc.) to pin 3, first button output (usually called SW) to pin 4. Connect second button output (if present) and ground terminals of encoder to ground. Connect power terminal (if present) to 5V or 3.3V (depending on Arduino board being used).

> Note that it may be required to swap channel terminals of encoder if direction of rotation is determined incorrectly.

Connect LCD screen to SparkFun Graphic LCD Serial Backpack through its 20 control pins. Connect TX pin of backpack to digital pin 8 of Arduino, connect RX pin of backpack to digital pin 9 of Arduino. Connect backpack to 5V power source and to ground (through its Vin and GND pins respectively).

![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_glcd_breadboard_bb_edited.png)

## Sketch

Annotated sketch is supplied with the library and can be found at "examples/AltSerialGraphicLCD/Example-05_Encoder/[Example-05_Encoder.ino](https://github.com/Spirik/GEM/blob/master/examples/AltSerialGraphicLCD/Example-05_Encoder/Example-05_Encoder.ino)".

## Run

After compiling and uploading sketch to Arduino, wait while OLED screen boots and menu is being initialized and drawn to the screen. Then start rotating knob of the encoder and pressing its button to navigate and interact with the menu. The following control scheme is implemented.

| Encoder                  | Key identifier   | Action                 |
|--------------------------|------------------|------------------------|
| Rotate CW                | `GEM_KEY_DOWN`   | Navigate down through the menu items list, select previous value of the digit/char of editable variable, or next option in select |
| Rotate CCW               | `GEM_KEY_UP`     | Navigate up through the menu items list, select next value of the digit/char of editable variable, or previous option in select |
| Rotate CW while pressed  | `GEM_KEY_RIGHT`  | Navigate through the link to another (child) menu page, select next digit/char of editable variable, execute code associated with button |
| Rotate CCW while pressed | `GEM_KEY_LEFT`   | Navigate through the Back button to the previous menu page, select previous digit/char of editable variable |
| Short press              | `GEM_KEY_OK`     | Toggle boolean menu item, enter edit mode of the associated non-boolean variable, exit edit mode with saving the variable, execute code associated with button |
| Long press               | `GEM_KEY_CANCEL` | Navigate to the previous (parent) menu page, exit edit mode without saving the variable, exit context loop if allowed within context's settings |

Pressing "Ok" button will trigger edit mode of the "Number" variable, or change state of "Enable print" option, or invoke action associated with "Print" menu button (depending on which menu item is currently selected). If "Enable print" option is checked, then pressing "Print" button will result in `number` variable printed to the Serial Monitor.

Changing option "Chars order" on Settings menu page will result in swapping of `GEM_KEY_DOWN` and `GEM_KEY_UP` actions when looping through characters in edit mode of number (or `char[17]`) variable.

The following is the demonstration recorded on [[U8g2 version|Example-05:-Encoder-U8g2-version]] of this example. Although hardware is different, overall experience is the same.


[![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_video-cover_edited_1792.jpg)](https://www.youtube.com/watch?v=SKZtBnyFZaU)