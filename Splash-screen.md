There are two consequent splash screens drawn on the display during initialization. The first one is being SparkFun logo (by default) which is drawn during `glcd.reset()` command. It is controlled by AltSerialGraphicLCD library and can be turned off or changed through `GLCD` object methods. The second one is GEM logo with library version number and is drawn during `menu.init()` command. It can be customized through `GEM` object methods.

## GLCD splash

Displaying of AltSerialGraphicLCD splash can be customized in the following ways. Note that this setting is preserved in internal memory of SparkFun Graphic LCD Serial Backpack even after power off, so there is no need to call it every time the sketch runs.

### Logo with information

This is default mode of AltSerialGraphicLCD splash. Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 1)
```

or

```cpp
glcd.toggleSplash(1)
```

### Just logo

Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 2)
```

or

```cpp
glcd.toggleSplash(2)
```

### Empty screen

Run the following command with your `glcd` object before calling `glcd.reset()` prior initialization of the menu:

```cpp
glcd.set(GLCD_ID_SPLASH, 0)
```

or

```cpp
glcd.toggleSplash(0)
```

### Custom logo

It is possible to overwrite default SparkFun logo with custom 32 byte sprite. Refer to the AltSerialGraphicLCD [manual](http://www.jasspa.com/serialGLCD/AltSerialGraphicLCD_v1_38.pdf) by Jon Green.