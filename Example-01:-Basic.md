![](/Spirik/GEM/wiki/images/ex_GEM_01_basic_hero_edited_1400.jpg)

Additional documentation for an [example](https://github.com/Spirik/GEM/blob/master/examples) supplied with the GEM library that demonstrates basic usage of a library.

* [About](#about)
* [Highlights](#highlights)
* [Schematic and Breadboard](#schematic-and-breadboard)
* [Sketch](#sketch)
* [Simulator](#simulator)
* [Run](#run)

## About

This example demonstrates creation of simple one page menu with one editable menu item associated with `int` variable, one with `bool` variable, and a button, pressing of which will result in `int` variable value printed to Serial monitor if `bool` variable is set to `true`.

More detailed walkthrough of this example can be found in Readme ([AltSerialGraphicLCD version](https://github.com/Spirik/GEM#how-to-use-with-altserialgraphiclcd), [U8g2 version](https://github.com/Spirik/GEM#how-to-use-with-u8g2) and [Adafruit GFX version](https://github.com/Spirik/GEM#how-to-use-with-adafruit-gfx)).

Cyrillic version of this example (for U8g2 version of GEM only) can be found [here](https://github.com/Spirik/GEM/blob/master/examples/U8g2/Example-04_Basic_Cyr/Example-04_Basic_Cyr.ino).

## Highlights

In this example it will be shown how to:

* create editable menu item associated with [`int` variable](https://github.com/Spirik/GEM/wiki/How-to#create-int-menu-item);
* create editable menu item associated with [`bool` variable](https://github.com/Spirik/GEM/wiki/How-to#create-bool-menu-item);
* create button with [basic action](https://github.com/Spirik/GEM/wiki/How-to#create-button-basic).

## Schematic and Breadboard

This example relies on the Test bench configuration ([[AltSerialGraphicLCD version|Test-bench-for-AltSerialGraphicLCD-version]], [[U8g2 version|Test-bench-for-U8g2-version]] and [[Adafruit GFX version|Test-bench-for-Adafruit-GFX-version]]).

## Sketch

Annotated sketch is supplied with the library and can be found at:
* "examples/AltSerialGraphicLCD/Example-01_Basic/[Example-01_Basic.ino](https://github.com/Spirik/GEM/blob/master/examples/AltSerialGraphicLCD/Example-01_Basic/Example-01_Basic.ino)" (AltSerialGraphicLCD version);
* "examples/U8g2/Example-01_Basic/[Example-01_Basic.ino](https://github.com/Spirik/GEM/blob/master/examples/U8g2/Example-01_Basic/Example-01_Basic.ino)" (U8g2 version);
* "examples/AdafruitGFX/Example-01_Basic/[Example-01_Basic.ino](https://github.com/Spirik/GEM/blob/master/examples/AdafruitGFX/Example-01_Basic/Example-01_Basic.ino)" (Adafruit GFX version).

Additional Cyrillic version of this example is available for U8g2 version of GEM at "examples/U8g2/Example-04_Basic_Cyr/[Example-04_Basic_Cyr.ino](https://github.com/Spirik/GEM/blob/master/examples/U8g2/Example-04_Basic_Cyr/Example-04_Basic_Cyr.ino)". 

## Simulator

Simulation of this example (using U8g2 version of GEM) is available on [Wokwi](https://wokwi.com/projects/385210105119685633). It is possible to interact with the simulation using mouse or keyboard: keys <kbd>w</kbd>, <kbd>a</kbd>, <kbd>s</kbd>, <kbd>d</kbd>, <kbd>e</kbd>, <kbd>q</kbd> are bound to the corresponding buttons on the breadboard (make sure to focus simulation window by clicking on it first).

## Run

After compiling and uploading sketch to Arduino, wait while LCD screen boots and menu is being initialized and drawn to the screen. Then start pressing the push-buttons and navigate through the menu. Pressing "Ok" button (attached to pin 7) will trigger edit mode of the "Number" variable, or change state of "Enable print" option, or invoke action associated with "Print" menu button (depending on which menu item is currently selected). If "Enable print" option is checked, then pressing "Print" button will result in `number` variable printed to the Serial Monitor.

![](/Spirik/GEM/wiki/images/gem-ex-01-basic-run-1400.gif)