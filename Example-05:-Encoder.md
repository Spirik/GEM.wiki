![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_u8g2_hero_edited_1400.jpg)

Additional documentation for an [example](https://github.com/Spirik/GEM/blob/master/examples) supplied with the GEM library that demonstrates usage of rotary encoder as an input source to navigate and interact with the menu.

* [About](#about)
* [Highlights](#highlights)
* [Schematic and Breadboard](#schematic-and-breadboard)
* [Sketch](#sketch)
* [Simulator](#simulator)
* [Run](#run)

## About

This example extends [[Example 01: basic|Example-01:-Basic]] to use rotary encoder with built-in push-button as an input device. Demonstrates creation of simple one page menu with one editable menu item associated with `int` variable, one with `bool` variable, and a button, pressing of which will result in `int` variable value printed to Serial monitor if `bool` variable is set to `true`.

Second menu page with option select is added to better demonstrate operation of the menu with rotary encoder and use of `invertKeysDuringEdit()` method.

[KeyDetector](https://github.com/Spirik/KeyDetector) library (version 1.2.0 or later) is used to detect rotary encoder operation.

## Highlights

In this example it will be shown how to:

* create editable menu item associated with [`int` variable](https://github.com/Spirik/GEM/wiki/How-to#create-int-menu-item);
* create editable menu item associated with [`bool` variable](https://github.com/Spirik/GEM/wiki/How-to#create-bool-menu-item);
* create button with [basic action](https://github.com/Spirik/GEM/wiki/How-to#create-button-basic);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback-basic);
* create [submenu](https://github.com/Spirik/GEM/wiki/How-to#create-submenu);
* use custom input device to [control menu](https://github.com/Spirik/GEM/wiki/How-to#control-menu-from-your-sketch) from sketch.

## Schematic and Breadboard

This example relies on the Test bench configuration with rotary encoder ([[AltSerialGraphicLCD version|Test-bench-with-rotary-encoder-for-AltSerialGraphicLCD-version]], [[U8g2 version|Test-bench-with-rotary-encoder-for-U8g2-version]] and [[Adafruit GFX version|Test-bench-with-rotary-encoder-for-Adafruit-GFX-version]]).

## Sketch

Annotated sketch is supplied with the library and can be found at:
* "examples/AltSerialGraphicLCD/Example-05_Encoder/[Example-05_Encoder.ino](https://github.com/Spirik/GEM/blob/master/examples/AltSerialGraphicLCD/Example-05_Encoder/Example-05_Encoder.ino)" (AltSerialGraphicLCD version);
* "examples/U8g2/Example-05_Encoder/[Example-05_Encoder.ino](https://github.com/Spirik/GEM/blob/master/examples/U8g2/Example-05_Encoder/Example-05_Encoder.ino)" (U8g2 version);
* "examples/AdafruitGFX/Example-05_Encoder/[Example-05_Encoder.ino](https://github.com/Spirik/GEM/blob/master/examples/AdafruitGFX/Example-05_Encoder/Example-05_Encoder.ino)" (Adafruit GFX version).

## Simulator

Simulation of this example (using U8g2 version of GEM) is available on [Wokwi](https://wokwi.com/projects/385197253571415041). It is possible to interact with the simulation using mouse or keyboard with arrow keys (left and right recommended) and a spacebar (make sure to focus the encoder by clicking on it first).

## Run

After compiling and uploading sketch to Arduino, wait while OLED screen boots and menu is being initialized and drawn to the screen. Then start rotating knob of the encoder and pressing its button to navigate and interact with the menu.

Pressing "Ok" button will trigger edit mode of the "Number" variable, or change state of "Enable print" option, or invoke action associated with "Print" menu button (depending on which menu item is currently selected). If "Enable print" option is checked, then pressing "Print" button will result in `number` variable printed to the Serial Monitor.

Changing option "Chars order" on Settings menu page will result in swapping of `GEM_KEY_DOWN` and `GEM_KEY_UP` actions when looping through characters in edit mode of number (or `char[17]`) variable.

[![](/Spirik/GEM/wiki/images/ex_GEM_05_encoder_video-cover_edited_1792.jpg)](https://www.youtube.com/watch?v=SKZtBnyFZaU)