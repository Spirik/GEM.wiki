![](/Spirik/GEM/wiki/images/ex_GEM_02_blink_hero_edited_1400.jpg)

Additional documentation for an [example](https://github.com/Spirik/GEM/blob/master/examples) supplied with the GEM library that demonstrates creation of submenu, validation callback and button actions with custom [context](https://github.com/Spirik/GEM#gemcontext).

* [About](#about)
* [Highlights](#highlights)
* [Schematic and Breadboard](#schematic-and-breadboard)
* [Sketch](#sketch)
* [Simulator](#simulator)
* [Run](#run)

## About

This example demonstrates creation of two page menu with one editable menu item associated with `int` variable, one with `char[17]` variable, and two buttons, pressing of which will result in flashing of label on the screen (and blinking with internal LED for AltSerialGraphicLCD version): one button will launch `delay()` based routine and create context with `context.allowExit` set to `true`, and the second one - `millis()` based routine with `context.allowExit` set to `false`, that will require manual exit from the context's loop with explicit call to `context.exit()` routine.

Callback function is attached to menu item linked to `int` variable, making sure that variable is within allowable range.

Another version of this example with additional option select for menu color scheme presets selection (for Adafruit GFX version of GEM only) can be found [here](https://github.com/Spirik/GEM/blob/master/examples/AdafruitGFX/Example-04_Blink_Recolor/Example-04_Blink_Recolor.ino).

## Highlights

In this example it will be shown how to:

* create editable menu item associated with [`int` variable](https://github.com/Spirik/GEM/wiki/How-to#create-int-menu-item);
* create editable menu item associated with [`char[17]` variable](https://github.com/Spirik/GEM/wiki/How-to#create-char17-aka-chargem_str_len-menu-item);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback-basic);
* create [submenu](https://github.com/Spirik/GEM/wiki/How-to#create-submenu);
* create button with [context-based action](https://github.com/Spirik/GEM/wiki/How-to#create-button-advanced-with-custom-context).

In additional Adafruit GFX version of this sketch also will be shown how to:

* create [`byte` option select](https://github.com/Spirik/GEM/wiki/How-to#create-byte-option-select);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback-basic) for aforementioned select;
* change text (foreground) and background [colors](https://github.com/Spirik/GEM/wiki/Menu-appearance#Changing-color-Adafruit-GFX-version-only) of the menu.

## Schematic and Breadboard

This example relies on the Test bench configuration ([[AltSerialGraphicLCD version|Test-bench-for-AltSerialGraphicLCD-version]], [[U8g2 version|Test-bench-for-U8g2-version]] and [[Adafruit GFX version|Test-bench-for-Adafruit-GFX-version]]).

## Sketch

Annotated sketch is supplied with the library and can be found at:
* "examples/AltSerialGraphicLCD/Example-02_Blink/[Example-02_Blink.ino](https://github.com/Spirik/GEM/blob/master/examples/AltSerialGraphicLCD/Example-02_Blink/Example-02_Blink.ino)" (AltSerialGraphicLCD version);
* "examples/U8g2/Example-02_Blink/[Example-02_Blink.ino](https://github.com/Spirik/GEM/blob/master/examples/U8g2/Example-02_Blink/Example-02_Blink.ino)" (U8g2 version);
* "examples/AdafruitGFX/Example-02_Blink/[Example-02_Blink.ino](https://github.com/Spirik/GEM/blob/master/examples/AdafruitGFX/Example-02_Blink/Example-02_Blink.ino)" (Adafruit GFX version).

Additional version of this example is available for Adafruit GFX version of GEM at "examples/AdafruitGFX/Example-04_Blink_Recolor/[Example-04_Blink_Recolor.ino](https://github.com/Spirik/GEM/blob/master/examples/AdafruitGFX/Example-04_Blink_Recolor/Example-04_Blink_Recolor.ino)".

## Simulator

Simulation of this example (using U8g2 version of GEM) is available on [Wokwi](https://wokwi.com/projects/385209865537892353). It is possible to interact with the simulation using mouse or keyboard: keys <kbd>w</kbd>, <kbd>a</kbd>, <kbd>s</kbd>, <kbd>d</kbd>, <kbd>e</kbd>, <kbd>q</kbd> are bound to the corresponding buttons on the breadboard (make sure to focus simulation window by clicking on it first).

## Run

After compiling and uploading sketch to Arduino, wait while LCD screen boots and menu is being initialized and drawn to the screen. Then start pressing the push-buttons and navigate through the menu. Pressing "Ok" button (attached to pin 7) will trigger edit mode of the "Interval" or "Label" variable, or invoke action associated with "Blink v1" and "Blink v2" menu buttons.

Setting "Interval" variable to the value less then 50 will result in it set to the value of 50 automatically. Launching then one of the "Blink" actions will result in flashing of "Label" variable value on the screen (and blinking with internal LED of Arduino board for AltSerialGraphicLCD version) with specified interval (in ms).

To exit Blink loop press "Cancel" button (attached to pin 6).

`delay()` based Blink ("Blink v1" button) makes it harder to exit the loop due to the blocking nature of the [`delay()`](https://www.arduino.cc/reference/en/language/functions/time/delay/) function - carefully match timing of exit key presses with the blink cycles. [`millis()`](https://www.arduino.cc/en/Tutorial/BlinkWithoutDelay) based blink ("Blink v2" button) has no such restriction - program flow is not paused and key press allows to exit Blink routine immediately.

![](/Spirik/GEM/wiki/images/gem-ex-02-blink-run-1400.gif)