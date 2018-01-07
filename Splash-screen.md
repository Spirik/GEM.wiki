![](/Spirik/GEM/wiki/images/splash_GEM_hero_edited_1400.jpg)

There are two consequent splash screens drawn on the display during initialization. The first one is being SparkFun logo (by default) which is drawn during `glcd.reset()` command. It is controlled by AltSerialGraphicLCD library and can be turned off or changed through `GLCD` object methods. The second one is GEM logo with library version number and is drawn during `menu.init()` command. It can be customized through `GEM` object methods.

* [GLCD splash](#glcd-splash)
* [GEM splash](#gem-splash)

## GLCD splash

Displaying of AltSerialGraphicLCD splash can be customized in the following ways. Note that this setting is preserved in internal memory of SparkFun Graphic LCD Serial Backpack even after power off, so there is no need to call it every time the sketch runs.

### Logo with information

This is default mode of AltSerialGraphicLCD splash. Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 1);
```

or

```cpp
glcd.toggleSplash(1);
```

![](/Spirik/GEM/wiki/images/gem-splash-03-1400.jpg)

***

### Just logo

Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 2);
```

or

```cpp
glcd.toggleSplash(2);
```

![](/Spirik/GEM/wiki/images/gem-splash-02-1400.jpg)

***

### Empty screen

Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 0);
```

or

```cpp
glcd.toggleSplash(0);
```

![](/Spirik/GEM/wiki/images/gem-splash-01-1400.jpg)

***

### Custom sprite

It is possible to overwrite default SparkFun logo with custom 32 byte sprite. Refer to the AltSerialGraphicLCD [manual](http://www.jasspa.com/serialGLCD/AltSerialGraphicLCD_v1_38.pdf) by Jon Green.

***

## GEM splash

Displaying of GEM splash can be customized in the following ways.

### Default splash

By default GEM splash features logo and library version number:

![](/Spirik/GEM/wiki/images/gem-splash-04-1400.jpg)

***

### Hide version number

Version number can be turned off by calling the following command before `menu.init()`:

```cpp
menu.hideVersion();
```

![](/Spirik/GEM/wiki/images/gem-splash-05-1400.jpg)

***

### Custom sprite

It is possible to display custom sprite instead of GEM logo. The following is the format of the sprite as described in AltSerialGraphicLCD library documentation:

> The sprite commences with two bytes which are the width and height of the image in pixels. The pixel data is organised as rows of 8 vertical pixels per byte where the least significant bit (LSB) is the top-left pixel and the most significant bit (MSB) tends towards the bottom-left pixel. A complete row of 8 vertical pixels across the image width comprises the first row, this is then followed by the next row of 8 vertical pixels and so on. Where the image height is not an exact multiple of 8 bits then any unused bits are typically set to zero (although this does not matter).

![](/Spirik/GEM/wiki/images/sprite-structure.png)

To define a custom sprite, create an array of bytes stored in [flash (program) memory](https://www.arduino.cc/reference/en/language/variables/utilities/progmem/):

```cpp
static const uint8_t customSprite [] PROGMEM = {
  15, 15,
  0,0,0,128,192,96,48,24,140,196,228,252,252,248,0,0,
  0,31,57,56,60,62,59,59,51,55,39,63,31,0,0,0
};
```

Then run the following command before `menu.init()`:

```cpp
menu.setSplash(customSprite);
```

This will result in custom sprite drawn in the center of the screen during initialization. Version number in the case of using custom sprite will be prepended with library name:

![](/Spirik/GEM/wiki/images/gem-splash-06-1400.jpg)

Version number can be hidden in this case as well:

```cpp
menu.hideVersion();
```

![](/Spirik/GEM/wiki/images/gem-splash-07-1400.jpg)