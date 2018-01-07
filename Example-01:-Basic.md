Additional documentation for an [example](https://github.com/Spirik/GEM/blob/master/examples/Example-01_Basic/Example-01_Basic.ino) supplied with the GEM library that demonstrates basic usage of a library.

* [About](#about)
* [Highlights](#highlights)
* [Schematic and Breadboard](#schematic-and-breadboard)
* [Sketch](#sketch)
* [Run](#run)

## About

This example demonstrates creation of simple one page menu with one editable menu item associated with `int` variable, one with `boolean` variable, and a button, pressing of which will result in `int` variable value printed to Serial monitor if `boolean` variable is set to `true`.

More detailed walkthrough of this example can be found in library [Readme](https://github.com/Spirik/GEM/tree/readme-video#how-to-use).

## Highlights

In this example it will be shown how to:

* create editable menu item associated with [`int` variable](https://github.com/Spirik/GEM/wiki/How-to#create-int-menu-item);
* create editable menu item associated with [`boolean` variable](https://github.com/Spirik/GEM/wiki/How-to#create-boolean-menu-item);
* add menu item [callback](https://github.com/Spirik/GEM/wiki/How-to#add-menu-item-callback);
* create button with [basic action](https://github.com/Spirik/GEM/wiki/How-to#create-button-basic).

## Schematic and Breadboard

This example relies on the Test bench configuration described [[here|Test-bench]].

## Sketch

Annotated sketch is supplied with the library and can be found at "examples/Example-01_Basic/[Example-01_Basic.ino](https://github.com/Spirik/GEM/blob/master/examples/Example-01_Basic/Example-01_Basic.ino)".

## Run

After compiling and uploading sketch to Arduino, wait while LCD screen boots and menu is being initialized and drawn to the screen. Then start pressing the push-buttons and navigate through the menu. Pressing "Ok" button (attached to pin 7) will trigger edit mode of the "Number" variable, or change state of "Enable print" option, or invoke action associated with "Print" menu button (depending on which menu item is currently selected). If "Enable print" option is checked, then pressing "Print" button will result in `number` variable printed to the Serial Monitor.

![](/Spirik/GEM/wiki/images/gem-ex-01-basic-run-1400.gif)