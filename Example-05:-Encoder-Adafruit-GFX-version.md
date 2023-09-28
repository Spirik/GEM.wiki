![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_agfx_hero_edited_1400.jpg)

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

> Note that this example may not work on Arduino UNO R3 and it might be required to use more powerful board with more memory (e.g. Arduino Zero as in this particular case). Compiling for some boards (e.g. SAMD based ones, like Arduino Zero) may require to [disable](https://github.com/Spirik/GEM#configuration) support for AltSerialGraphicLCD version of GEM in config.h.

## Highlights

In this example it will be shown how to:

* create editable menu item associated with [`int` variable](https://github.com/Spirik/GEM/wiki/How-to#create-int-menu-item);
* create editable menu item associated with [`boolean` variable](https://github.com/Spirik/GEM/wiki/How-to#create-boolean-menu-item);
* create button with [basic action](https://github.com/Spirik/GEM/wiki/How-to#create-button-basic);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback-basic);
* create [submenu](https://github.com/Spirik/GEM/wiki/How-to#create-submenu);
* use custom input device to [control menu](https://github.com/Spirik/GEM/wiki/How-to#control-menu-from-your-sketch) from sketch.

## Parts List

* Arduino compatible board with enough memory for reliable operation (e.g. Arduino Zero)
* Rotary encoder with built-in button ([e.g.](https://www.sparkfun.com/products/9117))
* 128x64 OLED display based on SH1106 chipset or compatible with I2C interface ([e.g.](https://www.adafruit.com/product/938))

## Schematic

Schematic is simple. Three signal terminals of rotary encoder (two for rotation direction, one for button) are connected to the input pins of Arduino initilized with `INPUT_PULLUP` mode with internal pullup resistors activated (alternatively it is possible to connect terminals using external pullup 10kOhm resistors and `INPUT` mode). You may wish to implement additional debounce filtering to minify chances of false readings at the moment of button press (or try to increase value of the `debounceDelay` parameter during KeyDetector initialization).

Connect I2C signal lanes of the display to corresponding pins of Arduino. Connect power and ground as required by your display. In case of a particular display used in this example, it is powerd by 3.3V and is compatible with 5V logic, so it is possible to wire it directly to Arduino without the need for power/logic level shifting.

![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_agfx_schematic_schem_edited.png)

## Breadboard

Connect channel A output (also called channel 1, CLK, etc.) of encoder to Arduino input pin 2, channel B output (also called channel 2, DT, etc.) to pin 3, first button output (usually called SW) to pin 4. Connect second button output (if present) and ground terminals of encoder to ground. Connect power terminal (if present) to 5V or 3.3V (depending on Arduino board being used).

> Note that it may be required to swap channel terminals of encoder if direction of rotation is determined incorrectly.

Connect SDA pin of display to SDA pin of Arduino, SCK pin of display to SCL pin of Arduino. Provide power to display.

![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_agfx_breadboard_bb_edited.png)

## Sketch

Annotated sketch is supplied with the library and can be found at "examples/AdafruitGFX/Example-05_Encoder/[Example-05_Encoder.ino](https://github.com/Spirik/GEM/blob/master/examples/AdafruitGFX/Example-05_Encoder/Example-05_Encoder.ino)".

> Note that in order for this example to work it is required to explicitly call `display()` method of Adafruit GFX library at the end of the `loop()` to draw image buffer on screen, as in the case with buffer-equipped displays used in combination with Adafruit GFX library.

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

The following is the demonstration recorded on [[U8g2 version|Example-05:-Encoder-U8g2-version]] of this example. It slightly differs from Adafruit GFX version (in that the latter won't display GEM splash screen - Adafruit splash screen will be displayed instead).


[![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_video-cover_edited_1792.jpg)](https://www.youtube.com/watch?v=SKZtBnyFZaU)