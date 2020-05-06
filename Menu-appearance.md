Appearance of the menu can be customized by adjusting options passed to `GEM` constructor.

AltSerialGraphicLCD version:

```cpp
GEM menu(glcd[, menuPointerType[, menuItemsPerScreen[, menuItemHeight[, menuPageScreenTopOffset[, menuValuesLeftOffset]]]]]);
```

U8g2 version:

```cpp
GEM_u8g2 menu(u8g2[, menuPointerType[, menuItemsPerScreen[, menuItemHeight[, menuPageScreenTopOffset[, menuValuesLeftOffset]]]]]);
```

## Options

![](/Spirik/GEM/wiki/images/customization-legend.png)

* **menuPointerType**  [*optional*]  
  *Type*: `byte`  
  *Values*: `GEM_POINTER_ROW`, `GEM_POINTER_DASH`  
  *Default*: `GEM_POINTER_ROW`  
  Type of menu pointer visual appearance: either highlighted row or pointer to the left of the row.

* **menuItemsPerScreen** [*optional*]  
  *Type*: `byte`   
  *Default*: `5`  
  Count of the menu items per screen. Suitable for 128x64 screen with other variables at their default values.

* **menuItemHeight** [*optional*]  
  *Type*: `byte`  
  *Units*: dots  
  *Default*: `10`  
  Height of the menu item. Suitable for 128x64 screen with other variables at their default values.

* **menuPageScreenTopOffset** [*optional*]  
  *Type*: `byte`  
  *Units*: dots  
  *Default*: `10`  
  Offset from the top of the screen to accommodate title of the menu page. Suitable for 128x64 screen with other variables at their default values.

* **menuValuesLeftOffset** [*optional*]  
  *Type*: `byte`  
  *Units*: dots  
  *Default*: `86`  
  Offset from the left of the screen to the value of the associated with menu item variable (effectively the space left for the title of the menu item to be printed on screen). Suitable for 128x64 screen with other variables at their default values; 86 - recommended value for 128x64 screen.

> **Note:** carefully choose values of `menuItemsPerScreen`, `menuItemHeight`, `menuPageScreenTopOffset`, `menuValuesLeftOffset` in accordance to the actual size of your LCD screen. Default values of these options are suitable for 128x64 screens. But that is not the only possible option: the other combination of values you set may also be suitable - just calculate them correctly and see what works best for you.

> **Note:** long title of the menu page `GEMPage` won't overflow to the new line in U8g2 version and will be truncated at the edge of the screen.

## Examples

![](/Spirik/GEM/wiki/images/gem-customization-canvas-01-1400.jpg)

```cpp
GEM menu(glcd);
```

***

![](/Spirik/GEM/wiki/images/gem-customization-canvas-02-1400.jpg)

```cpp
GEM menu(glcd, GEM_POINTER_ROW, 5, 10, 10, 80);
```

***

![](/Spirik/GEM/wiki/images/gem-customization-canvas-03-1400.jpg)

```cpp
GEM menu(glcd, GEM_POINTER_DASH, 5, 10, 10, 80);
```

***

![](/Spirik/GEM/wiki/images/gem-customization-canvas-04-1400.jpg)

```cpp
GEM menu(glcd, GEM_POINTER_ROW, 4, 10, 16, 80);
```

> **Note:** screenshot of the AltSerialGraphicLCD version is shown, long title of the menu page won't overflow to the new line in U8g2 version and will be truncated at the edge of the screen.

***

![](/Spirik/GEM/wiki/images/gem-customization-canvas-05-1400.jpg)

```cpp
GEM menu(glcd, GEM_POINTER_ROW, 4, 14, 8, 80);
```

***

![](/Spirik/GEM/wiki/images/gem-customization-canvas-06-1400.jpg)

```cpp
GEM menu(glcd, GEM_POINTER_ROW, 7, 8, 8, 80);
```

***

![](/Spirik/GEM/wiki/images/gem-customization-canvas-07-1400.jpg)

```cpp
GEM menu(glcd, GEM_POINTER_ROW, 9, 6, 10, 80);
```

***

![](/Spirik/GEM/wiki/images/gem-customization-canvas-08-1400.jpg)

```cpp
GEM menu(glcd, GEM_POINTER_DASH, 9, 6, 10, 80);
```