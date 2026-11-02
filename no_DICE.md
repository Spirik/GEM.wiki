![](/Spirik/GEM/wiki/images/wiki_GEM_no_DICE_edited_1400.jpg)

[no_DICE](https://github.com/Spirik/no_DICE) is an Arduino-based simulator of dice throws, coin flips, and a score counter. It uses U8g2 version of GEM to draw the menu, and [KeyDetector](https://github.com/Spirik/KeyDetector) to hook up rotary encoder as an input device.

Hardware part of the project (including an optional 3D-printed enclosure) can be used as an alternative to [[Test bench with rotary encoder|Test-bench-with-rotary-encoder-for-U8g2-version]].

## Highlights

Some of the notable GEM features used in the project:
* create [`byte` option select](https://github.com/Spirik/GEM/wiki/How-to#create-byte-option-select);
* create editable menu item associated with [`bool` variable](https://github.com/Spirik/GEM/wiki/How-to#create-bool-menu-item);
* create [`int` value spinner](https://github.com/Spirik/GEM/wiki/How-to#create-int-value-spinner);
* create button with [basic action](https://github.com/Spirik/GEM/wiki/How-to#create-button-basic);
* create button with [context-based action](https://github.com/Spirik/GEM/wiki/How-to#create-button-advanced-with-custom-context);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback-basic);
* [hide and show](https://github.com/Spirik/GEM/wiki/How-to#hide-or-show-menu-item) menu item;
* create [submenu](https://github.com/Spirik/GEM/wiki/How-to#create-submenu);
* set custom [[splash screen|Splash-screen]];
* use [[custom icons|Custom-icons]];
* use [`drawMenu()` callback](https://github.com/Spirik/GEM/wiki/How-to#add-drawmenu-callback);
* use [`drawSprite()` callback](https://github.com/Spirik/GEM/wiki/How-to#add-drawsprite-callback);
* change title of menu items based on chosen language (localization);
* [change options list](https://github.com/Spirik/GEM/wiki/How-to#change-options-list-of-a-select) of a select based on chosen language;
* use custom input device to [control menu](https://github.com/Spirik/GEM/wiki/How-to#control-menu-from-your-sketch) from sketch;
* control menu with [rotary encoder](https://github.com/Spirik/GEM/wiki/How-to#control-menu-with-rotary-encoder).

## Simulator

Simulation of no_DICE is available on [Wokwi](https://wokwi.com/projects/479570450435807233). It is possible to interact with the simulation using mouse or keyboard with arrow keys (left and right recommended) and a spacebar (make sure to focus the encoder by clicking on it first).

There are some limitations of simulation to be aware of, refer to [no_DICE](https://github.com/Spirik/no_DICE) project repository for more details.