![](/Spirik/GEM/wiki/images/ex_GEM_06_todo-list_hero-v2_edited_1400.jpg)

Additional documentation for an [example](https://github.com/Spirik/GEM/blob/master/examples) supplied with the GEM library that demonstrates dynamic menu items management, population of [`GEMCallbackData`](https://github.com/Spirik/GEM#gemcallbackdata) object associated with menu item, use of [`GEMAppearance`](https://github.com/Spirik/GEM#GEMAppearance) objects to style individual menu pages and custom [[splash screen|Splash-screen]].

* [About](#about)
* [Highlights](#highlights)
* [Schematic and Breadboard](#schematic-and-breadboard)
* [Sketch](#sketch)
* [Simulator](#simulator)
* [Run](#run)

## About

This example demonstrates creation of GEM-based Todo list. Using controls, provided within the menu, it is possible to populate Todo list with tasks (menu items associated with `bool` variables), mark them completed, clear completed (or all) Todo items. Amount of available free RAM is displayed for supported boards (please refer to comments in source code). Additionaly, it is possible to change menu pointer style and order of characters in edit mode.

[KeyDetector](https://github.com/Spirik/KeyDetector) library (version 1.2.0 or later) is used to detect rotary encoder operation.

> Note that for Adafruit GFX version of this example it may be required to [disable](https://github.com/Spirik/GEM#configuration) some extra features in config.h (e.g. support for editable [floating-point variables](https://github.com/Spirik/GEM#floating-point-variables)) in order to fit in Arduino UNO R3 board or even use board with more available memory.

## Highlights

In this example it will be shown how to:

* use [`GEMAppearance`](https://github.com/Spirik/GEM#GEMAppearance) object to style individual menu pages and change appearance settings at a runtime;
* create editable menu item associated with [`char[GEM_STR_LEN]` variable](https://github.com/Spirik/GEM/wiki/How-to#create-char17-aka-chargem_str_len-menu-item);
* dynamically create (add) and destroy ([remove](https://github.com/Spirik/GEM/wiki/How-to#remove-menu-item)) editable menu item associated with [`bool` variable](https://github.com/Spirik/GEM/wiki/How-to#create-bool-menu-item);
* add menu item at a [specified position](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-at-a-specified-position);
* [traverse](https://github.com/Spirik/GEM/wiki/How-to#traverse-menu-items) menu items;
* populate [`GEMCallbackData`](https://github.com/Spirik/GEM#gemcallbackdata) object associated with menu item;
* create [`byte` option select](https://github.com/Spirik/GEM/wiki/How-to#create-byte-option-select);
* create button with [basic action](https://github.com/Spirik/GEM/wiki/How-to#create-button-basic);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback-basic);
* [hide and show](https://github.com/Spirik/GEM/wiki/How-to#hide-or-show-menu-item) menu item;
* create [submenu](https://github.com/Spirik/GEM/wiki/How-to#create-submenu);
* set custom [[splash screen|Splash-screen]];
* use custom input device to [control menu](https://github.com/Spirik/GEM/wiki/How-to#control-menu-from-your-sketch) from sketch;
* control menu with [rotary encoder](https://github.com/Spirik/GEM/wiki/How-to#control-menu-with-rotary-encoder).

## Schematic and Breadboard

This example relies on the Test bench configuration with rotary encoder ([[AltSerialGraphicLCD version|Test-bench-with-rotary-encoder-for-AltSerialGraphicLCD-version]], [[U8g2 version|Test-bench-with-rotary-encoder-for-U8g2-version]] and [[Adafruit GFX version|Test-bench-with-rotary-encoder-for-Adafruit-GFX-version]]).

## Sketch

Annotated sketch is supplied with the library and can be found at:
* "examples/AltSerialGraphicLCD/Example-06_Todo-List/[Example-06_Todo-List.ino](https://github.com/Spirik/GEM/blob/master/examples/AltSerialGraphicLCD/Example-06_Todo-List/Example-06_Todo-List.ino)" (AltSerialGraphicLCD version);
* "examples/U8g2/Example-06_Todo-List/[Example-06_Todo-List.ino](https://github.com/Spirik/GEM/blob/master/examples/U8g2/Example-06_Todo-List/Example-06_Todo-List.ino)" (U8g2 version);
* "examples/AdafruitGFX/Example-06_Todo-List/[Example-06_Todo-List.ino](https://github.com/Spirik/GEM/blob/master/examples/AdafruitGFX/Example-06_Todo-List/Example-06_Todo-List.ino)" (Adafruit GFX version).

## Simulator

Simulation of this example (using U8g2 version of GEM) is available on [Wokwi](https://wokwi.com/projects/385198727246499841). It is possible to interact with the simulation using mouse or keyboard with arrow keys (left and right recommended) and a spacebar (make sure to focus the encoder by clicking on it first).

## Run

After compiling and uploading sketch to Arduino, wait while display boots and menu is being initialized and drawn to the screen. Then start rotating knob of the encoder and pressing its button to navigate and interact with the menu.

Navigate through menu pages of the Todo List application. Press "Add+" button on "Todo" page to load "Add Item" submenu, where it is possible to edit "Title" variable to input title of a new Todo item. After entering title, "Add" button will appear, pressing of which will result in adding Todo item (with title entered entered earlier) to the list on "Todo" page. Todo item is presented as a `bool` variable, which can be set to `true` by pressing it. It is possible to add as many Todo items as free memory will allow.

At the top level, parent menu page "Main Menu" consists of links to three submenu pages: "List" (which leads to "Todo" page), "Manage" and "Settings".

On "Manage" page amount of free RAM is displayed (for supported boards) and two buttons are present. "Clear completed" button removes completed Todo items from the list. "Clear all" button removes all items regardles of their status.

On "Settings" page it is possible to select appearance of menu pointer ("Row" or "Dash") and change "Chars order" option, which will result in swapping of `GEM_KEY_DOWN` and `GEM_KEY_UP` actions when looping through characters in edit mode of `char[GEM_STR_LEN]` "Title" variable.

![](/Spirik/GEM/wiki/images/gem-wokwi-ex-06-todo-list-run.gif)