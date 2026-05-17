![](/Spirik/GEM/wiki/images/splash_GEM_hero_edited_1400.jpg)

For AltSerialGraphicLCD version of library there are two consequent splash screens drawn on the display during initialization. The first one is being SparkFun logo (by default) which is drawn during `glcd.reset()` command. It is controlled by AltSerialGraphicLCD library and can be turned off or changed through `GLCD` object methods.

The second one is GEM logo with library version number and is drawn during `menu.init()` command. It can be customized through `GEM` object methods.

U8g2 and Adafruit GFX versions show only the latter splash screen.

* [GLCD splash](#glcd-splash) (AltSerialGraphicLCD version only)
* [GEM splash](#gem-splash)
* [Custom splash](#custom-splash-altserialgraphiclcd-version) (AltSerialGraphicLCD version)
* [Custom splash](#custom-splash-u8g2-version) (U8g2 version)
* [Custom splash](#custom-splash-adafruit-gfx-version) (Adafruit GFX version)

## GLCD splash

Displaying of AltSerialGraphicLCD splash can be customized in the following ways. Note that this setting is preserved in internal memory of SparkFun Graphic LCD Serial Backpack even after power off, so there is no need to call it every time the sketch runs.

### Logo with information

This is default mode of AltSerialGraphicLCD splash. Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 1);
```

![](/Spirik/GEM/wiki/images/gem-splash-03-1400.jpg)

***

### Just logo

Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 2);
```

![](/Spirik/GEM/wiki/images/gem-splash-02-1400.jpg)

***

### Empty screen

Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 0);
```

![](/Spirik/GEM/wiki/images/gem-splash-01-1400.jpg)

***

### Custom sprite

It is possible to overwrite default SparkFun logo with custom 32 byte sprite. Refer to the AltSerialGraphicLCD [manual](http://www.jasspa.com/serialGLCD/AltSerialGraphicLCD_v1_38.pdf) by Jon Green.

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

### Set splash screen delay (or disable splash screen)

By default splash screen is displayed for 1000ms. You can change this by calling `menu.setSplashDelay()` method and supplying it with required delay in ms. Maximum supported value is 65535ms. Setting to 0 will disable splash screen. Should be called before `menu.init()`:

```cpp
menu.setSplashDelay(0);
```

![](/Spirik/GEM/wiki/images/gem-splash-01-1400.jpg)

## Custom splash (AltSerialGraphicLCD version)

It is possible to display custom sprite instead of GEM logo. Refer to [[GEMSprite|Custom-icons#gemsprite]] section of Custom icons page for detailed description of supported format.

Define custom `GEMSprite` object:

```cpp
#define logo_width  15
#define logo_height 15
static const uint8_t logo_bits [] PROGMEM = {
  logo_width, logo_height,
  0,0,0,128,192,96,48,24,140,196,228,252,252,248,0,0,
  0,31,57,56,60,62,59,59,51,55,39,63,31,0,0,0
};

const GEMSprite logo = {logo_width, logo_height, logo_bits};
```

Then run the following command before `menu.init()`:

```cpp
menu.setSplash(logo);
```

Alternatively, without using `GEMSprite`:

```cpp
menu.setSplash(logo_bits); // logo_bits in AltSerialGraphicLCD version already contains width and height of the sprite
```

This will result in custom sprite drawn in the center of the screen during initialization. Version number in the case of using custom sprite will be prepended with library name:

![](/Spirik/GEM/wiki/images/gem-splash-06-1400.jpg)

Version number can be hidden in this case as well:

```cpp
menu.hideVersion();
```

![](/Spirik/GEM/wiki/images/gem-splash-07-1400.jpg)

> _Related examples_: [[Example 06: Todo List|Example-06:-Todo-List]]

## Custom splash (U8g2 version)

It is possible to display custom sprite instead of GEM logo. Refer to [[GEMSprite|Custom-icons#gemsprite]] section of Custom icons page for detailed description of supported format.

Define custom `GEMSprite` object:

```cpp
#define logo_width  12
#define logo_height 12
static const unsigned char logo_bits [] U8X8_PROGMEM = {
  0xc0,0xf7,0x60,0xfe,0x30,0xfe,0x18,0xff,0x8c,0xff,0xc6,0xff,
  0xe3,0xff,0xf1,0xff,0x19,0xff,0x7f,0xfc,0xff,0xfd,0xfe,0xf7
};

const GEMSprite logo = {logo_width, logo_height, logo_bits};
```

Then run the following command before `menu.init()`:

```cpp
menu.setSplash(logo);
```

Alternatively, without using `GEMSprite`:

```cpp
menu.setSplash(logo_width, logo_height, logo_bits);
```

This will result in custom sprite drawn in the center of the screen during initialization. Version number in the case of using custom sprite will be prepended with library name:

![](/Spirik/GEM/wiki/images/gem-splash-06-1400.jpg)

Version number can be hidden in this case as well:

```cpp
menu.hideVersion();
```

![](/Spirik/GEM/wiki/images/gem-splash-07-1400.jpg)

> _Related examples_: [[Example 06: Todo List|Example-06:-Todo-List]], [test_98_gem-u8g2_sh1106_custom-sprites.ino](https://gist.github.com/Spirik/1bab5ef9eeb1ffad3e1594e44936464c) + [sprites-u8g2-custom.h](https://gist.github.com/Spirik/64b416ace162f81e2c399fcf780a8d95) ([Wokwi](https://wokwi.com/projects/464259857527523329))

## Custom splash (Adafruit GFX version)

For some controllers used with Adafruit GFX (for instance, not equipped with image buffer), it is possible to display custom image instead of GEM logo. Refer to [[GEMSprite|Custom-icons#gemsprite]] section of Custom icons page for detailed description of supported format.

Define custom `GEMSprite` object:

```cpp
#define logo_width  12
#define logo_height 12
static const uint8_t logo_bits [] PROGMEM = {
  0x03, 0xe0, 0x06, 0x70, 0x0c, 0x70, 0x18, 0xf0, 0x31, 0xf0, 0x63, 0xf0, 0xc7, 0xf0, 0x8f, 0xf0, 
	0x98, 0xf0, 0xfe, 0x30, 0xff, 0xb0, 0x7f, 0xe0
};

const GEMSprite logo = {logo_width, logo_height, logo_bits};
```

Then run the following command before `menu.init()`:

```cpp
menu.setSplash(logo);
```

Alternatively, without using `GEMSprite`:

```cpp
menu.setSplash(logo_width, logo_height, logo_bits);
```

This will result in custom sprite drawn in the center of the screen during initialization. Version number in the case of using custom sprite will be prepended with library name:

![](/Spirik/GEM/wiki/images/gem-agfx-splash-06-1400.jpg)

Version number can be hidden in this case as well:

```cpp
menu.hideVersion();
```

![](/Spirik/GEM/wiki/images/gem-agfx-splash-07-1400.jpg)

> _Related examples_: [[Example 06: Todo List|Example-06:-Todo-List]]