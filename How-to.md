![](/Spirik/GEM/wiki/images/how-to_GEM_hero_edited_1400.jpg)

The following is a small reference on how to do common tasks when creating a menu:

* Create menu object
  * [AltSerialGraphicLCD version](#create-menu-object-altserialgraphiclcd-version)
  * [U8g2 version](#create-menu-object-u8g2-version)
  * [Adafruit GFX version](#create-menu-object-adafruit-gfx-version)
* Init and draw menu to the screen
  * [AltSerialGraphicLCD version](#init-and-draw-menu-to-the-screen-altserialgraphiclcd-version)
  * [U8g2 version](#init-and-draw-menu-to-the-screen-u8g2-version)
  * [Adafruit GFX version](#init-and-draw-menu-to-the-screen-adafruit-gfx-version)
* [Enable Cyrillic](#enable-cyrillic)
* [Create menu page](#create-menu-page)
* [Create label menu item](#create-label-menu-item)
* [Create `byte` menu item](#create-byte-menu-item)
* [Create `int` menu item](#create-int-menu-item)
* [Create `float` menu item](#create-float-menu-item)
* [Create `double` menu item](#create-double-menu-item)
* [Create `bool` menu item](#create-bool-menu-item)
* [Create `char[17]` (a.k.a. `char[GEM_STR_LEN]`) menu item](#create-char17-aka-chargem_str_len-menu-item)
* [Create `byte` option select](#create-byte-option-select)
* [Create `int` option select](#create-int-option-select)
* [Create `float` option select](#create-float-option-select)
* [Create `double` option select](#create-double-option-select)
* [Create `char[n]` option select](#create-charn-option-select)
* [Change options list of a select](#change-options-list-of-a-select)
* [Create `byte` value spinner](#create-byte-value-spinner)
* [Create `int` value spinner](#create-int-value-spinner)
* [Create `float` value spinner](#create-float-value-spinner)
* [Create `double` value spinner](#create-double-value-spinner)
* [Add `produceOptionNameByIndexCallback()` callback](#add-produceoptionnamebyindexcallback-callback)
* [Add menu item callback (basic)](#add-menu-item-callback-basic)
* [Add menu item callback (with callback arguments)](#add-menu-item-callback-with-callback-arguments)
* [Add menu item preview callback](#add-menu-item-preview-callback)
* [Make menu item readonly](#make-menu-item-readonly)
* [Hide or show menu item](#hide-or-show-menu-item)
* [Remove menu item](#remove-menu-item)
* [Add menu item at a specified position](#add-menu-item-at-a-specified-position)
* [Traverse menu items](#traverse-menu-items)
* [Create button (basic)](#create-button-basic)
* [Create button (with callback arguments)](#create-button-with-callback-arguments)
* [Create button (advanced, with custom context)](#create-button-advanced-with-custom-context)
* [Create submenu](#create-submenu)
* [Chain operations](#chain-operations)
* [Add `drawMenu()` callback](#add-drawmenu-callback)
* [Add `drawSprite()` callback](#add-drawsprite-callback)
* [Detect key presses with `KeyDetector`](#detect-key-presses-with-keydetector)
* [Detect key presses with `U8g2`](#detect-key-presses-with-u8g2)
* [Control menu from your sketch](#control-menu-from-your-sketch)
* [Control menu with rotary encoder](#control-menu-with-rotary-encoder)
* [Disable floating-point support](#disable-floating-point-support)
* [Disable spinner support](#disable-spinner-support)
* [Inherit classes](#inherit-classes)
* [Override methods in Advanced Mode](#override-methods-in-advanced-mode)
* [Use with STM32 environment](#use-with-stm32-environment)
* [Additional examples](#additional-examples)

## Create menu object (AltSerialGraphicLCD version)

Support for AltSerialGraphicLCD library should be enabled first, see [Configuration](https://github.com/Spirik/GEM#configuration) section of Readme for details.

With default settings, where `glcd` is an object of class `GLCD` that uses SoftwareSerial to communicate with LCD equipped with SparkFun Graphic LCD Serial Backpack:

```cpp
// Constants for the pins SparkFun Graphic LCD Serial Backpack is connected to and SoftwareSerial object
const byte rxPin = 8;
const byte txPin = 9;
SoftwareSerial serialLCD(rxPin, txPin);

// Instance of GLCD class
GLCD glcd(serialLCD);

// Menu object 
GEM menu(glcd);
// Which is equivalent to the following call (you can adjust parameters to better fit your screen if necessary):
// GEM menu(glcd, /* menuPointerType= */ GEM_POINTER_ROW, /* menuItemsPerScreen= */ 5, /* menuItemHeight= */ 10, /* menuPageScreenTopOffset= */ 10, /* menuValuesLeftOffset= */ 86);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Create menu object (U8g2 version)

First, choose proper [constructor](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp) of U8g2 library, based on LCD controller being used and desired configuration (`U8G2_KS0108_128X64_1` in the example). Then proceed as follows:

```cpp
// Create an instance of the U8g2 library.
// Use constructor that matches your setup (see https://github.com/olikraus/u8g2/wiki/u8g2setupcpp for details).
// This instance is used to call all the subsequent U8g2 functions (internally from GEM library,
// or manually in your sketch if it is required).
// Please update the pin numbers according to your setup. Use U8X8_PIN_NONE if the reset pin is not connected
U8G2_KS0108_128X64_1 u8g2(U8G2_R0, 8, 9, 10, 11, 12, 13, 18, 19, /*enable=*/ A0, /*dc=*/ A1, /*cs0=*/ A3, /*cs1=*/ A2, /*cs2=*/ U8X8_PIN_NONE, /* reset=*/ U8X8_PIN_NONE);   // Set R/W to low!

// Menu object
GEM_u8g2 menu(u8g2);
// Which is equivalent to the following call (you can adjust parameters to better fit your screen if necessary):
// GEM_u8g2 menu(u8g2, /* menuPointerType= */ GEM_POINTER_ROW, /* menuItemsPerScreen= */ GEM_ITEMS_COUNT_AUTO, /* menuItemHeight= */ 10, /* menuPageScreenTopOffset= */ 10, /* menuValuesLeftOffset= */ 86);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Create menu object (Adafruit GFX version)

Adafruit GFX library supports several different display controllers (through separately installed and included libraries). Choose a matching library for the correct initialization of the display. See available libraries and supported controllers in the [documentation](https://learn.adafruit.com/adafruit-gfx-graphics-library) for Adafruit GFX library.

In case of ST7735-based display, we need to create an instance of the `Adafruit_ST7735` class named `tft`:

```cpp
// Hardware-specific library for ST7735.
// Include library that matches your setup (see https://learn.adafruit.com/adafruit-gfx-graphics-library for details)
#include <Adafruit_ST7735.h>

// Macro constants (aliases) for the pins TFT display is connected to. Please update the pin numbers according to your setup
#define TFT_CS    A2
#define TFT_RST   -1 // Set to -1 and connect to Arduino RESET pin
#define TFT_DC    A3

// Create an instance of the Adafruit GFX library.
// Use constructor that matches your setup (see https://learn.adafruit.com/adafruit-gfx-graphics-library for details).
// This instance is used to call all the subsequent Adafruit GFX functions (internally from GEM library,
// or manually in your sketch if it is required)
Adafruit_ST7735 tft = Adafruit_ST7735(TFT_CS, TFT_DC, TFT_RST);

// Menu object
GEM_adafruit_gfx menu(tft, GEM_POINTER_ROW, GEM_ITEMS_COUNT_AUTO);
// Which is equivalent to the following call (you can adjust parameters to better fit your screen if necessary):
// GEM_adafruit_gfx menu(tft, /* menuPointerType= */ GEM_POINTER_ROW, /* menuItemsPerScreen= */ GEM_ITEMS_COUNT_AUTO, /* menuItemHeight= */ 10, /* menuPageScreenTopOffset= */ 10, /* menuValuesLeftOffset= */ 86);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Init and draw menu to the screen (AltSerialGraphicLCD version)

Generally in `setup()` function of the sketch:

```cpp
// Serial communications setup
serialLCD.begin(115200);

// LCD reset
delay(500);
glcd.reset();
delay(1000);
// Uncomment the following lines in dire situations
// (e.g. when screen becomes unresponsive after shutdown)
glcd.reset();
delay(1000);

// Menu init
menu.init();

// Menu setup: add menu items to menu pages to menu here (see below for examples)
menuPageMain.addMenuItem(menuItemByte);
menu.setMenuPageCurrent(menuPageMain);

// Menu draw
menu.drawMenu();
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Init and draw menu to the screen (U8g2 version)

Generally in `setup()` function of the sketch:

```cpp
// U8g2 library init.
u8g2.begin();

// Menu init
menu.init();

// Menu setup: add menu items to menu pages to menu here (see below for examples)
menuPageMain.addMenuItem(menuItemByte);
menu.setMenuPageCurrent(menuPageMain);

// Menu draw
menu.drawMenu();
```

Optionally, to utilize built-in key press event detection features of U8g2 library, supply `u8g2.begin()` method with pin numbers the push-buttons are attached to ([read more](#detect-key-presses-with-u8g2) for details):

```cpp
// U8g2 library init. Pass pin numbers the buttons are connected to.
// The push-buttons should be wired with pullup resistors (so the LOW means that the button is pressed)
u8g2.begin(/*Select/OK=*/ 7, /*Right/Next=*/ 4, /*Left/Prev=*/ 3, /*Up=*/ 5, /*Down=*/ 2, /*Home/Cancel=*/ 6);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Init and draw menu to the screen (Adafruit GFX version)

Generally in `setup()` function of the sketch:

```cpp
// Use this initializer if using a 1.8" TFT screen:
tft.initR(INITR_BLACKTAB);      // Init ST7735S chip, black tab
// OR use this initializer if using a 1.8" TFT screen with offset such as WaveShare:
// tft.initR(INITR_GREENTAB);   // Init ST7735S chip, green tab
// See more options in Adafruit GFX library documentation

// Optionally, rotate display
// tft.setRotation(3); // See Adafruit GFX library documentation for details

// Menu init
menu.init();

// Menu setup: add menu items to menu pages to menu here (see below for examples)
menuPageMain.addMenuItem(menuItemByte);
menu.setMenuPageCurrent(menuPageMain);

// Menu draw
menu.drawMenu();
```

Note that some displays used in combination with Adafruit GFX (`Adafruit_SSD1306`, `Adafruit_SH110X`, etc.) will require to explicitly call `display()` method of Adafruit GFX library at the end of the `loop()` (and after each explicit call to `menu.drawMenu()`) to draw image buffer on screen:

```cpp
// Menu draw
menu.drawMenu();
tft.display();
```

Alternatively it is possible to specify [callback](#add-drawmenu-callback) that will be called at the end of each `drawMenu()` method (since GEM ver. 1.5.2):

```cpp
void drawMenuCallback() {
  display.display();
}
...
menu.setDrawMenuCallback(drawMenuCallback);
```

Important to note, when using Adafruit GFX version of GEM with an OLED display it may be required to set foreground and background colors explicitly (even for monochrome displays) to the values suitable for your display, before calling `menu.init()`.

```cpp
// Explicitly set correct colors for monochrome OLED screen
menu.setForegroundColor(SH110X_WHITE);
menu.setBackgroundColor(SH110X_BLACK);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Enable Cyrillic

For U8g2 version of GEM only. You may use Cyrillic in menu title, menu item labels (including buttons and menu page links), and select options. Editable strings with Cyrillic characters are **not supported** (edit mode of such strings may lead to unpredictable results due to incompatibility with 2-byte characters). Increases required program storage space, use cautiously. By default Cyrillic typeset is off. To enable Cyrillic support, call `enableCyrillic()` method before `init()`:

```cpp
menu.enableCyrillic();
```
> _Related examples_: [[Example 01: Basic|Example-01:-Basic]]

## Create menu page

Create menu page labeled "Main Menu":

```cpp
GEMPage menuPageMain("Main Menu");
```

Add menu page to menu and set it as current (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menu.setMenuPageCurrent(menuPageMain);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Create label menu item

Create non-interactive menu item that displays basic text information:

```cpp
GEMItem menuItemLabel("Follow white rabbit");
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemLabel);
```

## Create `byte` menu item

Define `byte` variable:

```cpp
byte byteNumber = 42;
```

Create menu item linked to `byteNumber` variable and labeled "Byte":

```cpp
GEMItem menuItemByteNumber("Byte:", byteNumber);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemByteNumber);
```

## Create `int` menu item

Define `int` variable:

```cpp
int intNumber = -512;
```

Create menu item linked to `intNumber` variable and labeled "Int":

```cpp
GEMItem menuItemIntNumber("Int:", intNumber);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemIntNumber);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Create `float` menu item

Define `float` variable:

```cpp
float floatNumber = 3.1416;
```

Create menu item linked to `floatNumber` variable and labeled "Float":

```cpp
GEMItem menuItemFloatNumber("Float:", floatNumber);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemFloatNumber);
```

By default, `float` variable is displayed with 6 digits after decimal point (and rounded accordingly if necessary), i.e. `3.141600`. To change that, call `GEMItem::setPrecision()` method:

```cpp
menuItemFloatNumber.setPrecision(3);
```

That will result in `3.142` being displayed as a value of the menu item (and that will overwrite original value of `3.1416` upon saving).

> See [Floating-point variables](https://github.com/Spirik/GEM#floating-point-variables) section of Readme for more details on `float` and `double` variables support.

## Create `double` menu item

Define `double` variable:

```cpp
double doubleNumber = -2.7183;
```

Create menu item linked to `doubleNumber` variable and labeled "Double":

```cpp
GEMItem menuItemDoubleNumber("Double:", doubleNumber);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemDoubleNumber);
```

By default, `double` variable is displayed with 6 digits after decimal point (and rounded accordingly if necessary), i.e. `-2.718300`. To change that, call `GEMItem::setPrecision()` method:

```cpp
menuItemDoubleNumber.setPrecision(3);
```

That will result in `-2.718` being displayed as a value of the menu item (and that will overwrite original value of `-2.718` upon saving).

> See [Floating-point variables](https://github.com/Spirik/GEM#floating-point-variables) section of Readme for more details on `float` and `double` variables support.

## Create `bool` menu item

Define `bool` variable:

```cpp
bool flag = false;
```

Create menu item linked to `flag` variable and labeled "Bored?":

```cpp
GEMItem menuItemFlag("Bored?", flag);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemFlag);
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]], [[Example 06: Todo List|Example-06:-Todo-List]]

## Create `char[17]` (a.k.a. `char[GEM_STR_LEN]`) menu item

`GEM_STR_LEN` (equals 17) is the only length of the editable `char` array currently supported by GEM (keep in mind that the last element is reserved for terminating character, so the actual length available for user data is `GEM_STR_LEN - 1` or 16). Using length different from `GEM_STR_LEN` may cause overflows and unpredicted behaviour. Define `char[17]` or `char[GEM_STR_LEN]` variable:

```cpp
char name[GEM_STR_LEN] = "Jack Daniels";
```

Create menu item linked to `name` variable and labeled "Name":

```cpp
GEMItem menuItemName("Name", name);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemName);
```

> _Related examples_: [[Example 02: Blink|Example-02:-Blink]], [[Example 06: Todo List|Example-06:-Todo-List]]

## Create `byte` option select

Define `byte` variable:

```cpp
byte byteNumber = 42;
```

Create array of options:

```cpp
SelectOptionByte optionsArray[] = {{"Opt 1", 10}, {"Opt 2", 42}, {"Opt 3", 115}};
```

Supply array of options to `GEMSelect` constructor (note that length of the array should be explicitly supplied/calculated because array is passed by reference):

```cpp
GEMSelect myByteSelect(3, optionsArray);
// or
GEMSelect myByteSelect(sizeof(optionsArray)/sizeof(SelectOptionByte), optionsArray);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myByteSelect(3, (SelectOptionByte[]){{"Opt 1", 10}, {"Opt 2", 42}, {"Opt 3", 115}});
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSelect myByteSelect(3, optionsArray, GEM_LOOP);
// or
GEMSelect myByteSelect(sizeof(optionsArray)/sizeof(SelectOptionByte), optionsArray, GEM_LOOP);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myByteSelect(3, (SelectOptionByte[]){{"Opt 1", 10}, {"Opt 2", 42}, {"Opt 3", 115}}, GEM_LOOP);
```

Create menu item linked to `byteNumber` variable and to `myByteSelect`, and labeled "Number":

```cpp
GEMItem menuItemByteNumber("Number:", byteNumber, myByteSelect);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemByteNumber);
```

> _Related examples_: [[Example 03: Party Hard!|Example-03:-Party-Hard!]], [[Example 05: Encoder|Example-05:-Encoder]], [[Example 06: Todo List|Example-06:-Todo-List]]

## Create `int` option select

Define `int` variable:

```cpp
int intNumber = -512;
```

Create array of options:

```cpp
SelectOptionInt optionsArray[] = {{"Opt 1", -512}, {"Opt 2", 0}, {"Opt 3", 512}};
```

Supply array of options to `GEMSelect` constructor (note that length of the array should be explicitly supplied/calculated because array is passed by reference):

```cpp
GEMSelect myIntSelect(3, optionsArray);
// or
GEMSelect myIntSelect(sizeof(optionsArray)/sizeof(SelectOptionInt), optionsArray);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myIntSelect(3, (SelectOptionInt[]){{"Opt 1", -512}, {"Opt 2", 0}, {"Opt 3", 512}});
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSelect myIntSelect(3, optionsArray, GEM_LOOP);
// or
GEMSelect myIntSelect(sizeof(optionsArray)/sizeof(SelectOptionInt), optionsArray, GEM_LOOP);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myIntSelect(3, (SelectOptionInt[]){{"Opt 1", -512}, {"Opt 2", 0}, {"Opt 3", 512}}, GEM_LOOP);
```

Create menu item linked to `intNumber` variable and to `myIntSelect`, and labeled "Number":

```cpp
GEMItem menuItemIntNumber("Number:", intNumber, myIntSelect);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemIntNumber);
```

## Create `float` option select

Define `float` variable:

```cpp
float floatNumber = -3.14;
```

Create array of options:

```cpp
SelectOptionFloat optionsArray[] = {{"Opt 1", -3.14}, {"Opt 2", 0}, {"Opt 3", 3.14}};
```

Supply array of options to `GEMSelect` constructor (note that length of the array should be explicitly supplied/calculated because array is passed by reference):

```cpp
GEMSelect myFloatSelect(3, optionsArray);
// or
GEMSelect myFloatSelect(sizeof(optionsArray)/sizeof(SelectOptionFloat), optionsArray);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myFloatSelect(3, (SelectOptionFloat[]){{"Opt 1", -3.14}, {"Opt 2", 0}, {"Opt 3", 3.14}});
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSelect myFloatSelect(3, optionsArray, GEM_LOOP);
// or
GEMSelect myFloatSelect(sizeof(optionsArray)/sizeof(SelectOptionFloat), optionsArray, GEM_LOOP);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myFloatSelect(3, (SelectOptionFloat[]){{"Opt 1", -3.14}, {"Opt 2", 0}, {"Opt 3", 3.14}}, GEM_LOOP);
```

Create menu item linked to `floatNumber` variable and to `myFloatSelect`, and labeled "Number":

```cpp
GEMItem menuItemFloatNumber("Number:", floatNumber, myFloatSelect);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemFloatNumber);
```

## Create `double` option select

Define `double` variable:

```cpp
double doubleNumber = -2.7183;
```

Create array of options:

```cpp
SelectOptionDouble optionsArray[] = {{"Opt 1", -2.7183}, {"Opt 2", 0}, {"Opt 3", 2.7183}};
```

Supply array of options to `GEMSelect` constructor (note that length of the array should be explicitly supplied/calculated because array is passed by reference):

```cpp
GEMSelect myDoubleSelect(3, optionsArray);
// or
GEMSelect myDoubleSelect(sizeof(optionsArray)/sizeof(SelectOptionDouble), optionsArray);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myDoubleSelect(3, (SelectOptionDouble[]){{"Opt 1", -2.7183}, {"Opt 2", 0}, {"Opt 3", 2.7183}});
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSelect myDoubleSelect(3, optionsArray, GEM_LOOP);
// or
GEMSelect myDoubleSelect(sizeof(optionsArray)/sizeof(SelectOptionDouble), optionsArray, GEM_LOOP);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myDoubleSelect(3, (SelectOptionDouble[]){{"Opt 1", -2.7183}, {"Opt 2", 0}, {"Opt 3", 2.7183}}, GEM_LOOP);
```

Create menu item linked to `doubleNumber` variable and to `myDoubleSelect`, and labeled "Number":

```cpp
GEMItem menuItemDoubleNumber("Number:", doubleNumber, myDoubleSelect);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemDoubleNumber);
```

## Create `char[n]` option select

There is no restriction on the length of character array that can be used with option select. However, make sure that character array of associated with menu item variable (of type `char[n]`) is big enough to hold select option with the longest value to avoid overflows. Define `char[n]` variable:

```cpp
char name[5] = "Alex";
```

Create array of options:

```cpp
SelectOptionChar optionsArray[] = {{"Alexander", "Alex"}, {"Michael", "Mike"}, {"Peter", "Pete"}};
```

Supply array of options to `GEMSelect` constructor (note that length of the array should be explicitly supplied/calculated because array is passed by reference):

```cpp
GEMSelect myNameSelect(3, optionsArray);
// or
GEMSelect myNameSelect(sizeof(optionsArray)/sizeof(SelectOptionChar), optionsArray);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myNameSelect(3, (SelectOptionChar[]){{"Alexander", "Alex"}, {"Michael", "Mike"}, {"Peter", "Pete"}});
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSelect myNameSelect(3, optionsArray, GEM_LOOP);
// or
GEMSelect myNameSelect(sizeof(optionsArray)/sizeof(SelectOptionChar), optionsArray, GEM_LOOP);
// or (no need to explicitly define optionsArray[] in this case)
GEMSelect myNameSelect(3, (SelectOptionChar[]){{"Alexander", "Alex"}, {"Michael", "Mike"}, {"Peter", "Pete"}}, GEM_LOOP);
```

Create menu item linked to `name` variable and to `myNameSelect`, and labeled "Name":

```cpp
GEMItem menuItemName("Name:", name, myNameSelect);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemName);
```

## Change options list of a select

It is possible to change option list of a select after it was created using `GEMSelect::setOptions()` method. It can be useful when creating different sets of options for different languages, e.g.:

```cpp
// Variable that stores index of a selected language
byte lang = 0;

// Create variable that will be editable through option select and create associated option select
byte thing = 0;
SelectOptionByte selectThingOptions[][3] = {
  {{"Apple", 0}, {"Bear", 1}, {"Cat", 2}},      // English
  {{"Pomme", 0}, {"Ourse", 1}, {"Chatte", 2}},  // French
  {{"Яблоко", 0}, {"Медведь", 1}, {"Кот", 2}}   // Russian
};
GEMSelect selectThing(sizeof(selectThingOptions[lang])/sizeof(SelectOptionByte), selectThingOptions[lang]);

...

// Change language to French and update options list accordingly
lang = 1;
selectThing.setOptions(selectThingOptions[lang]);

```

Make sure that size and type of substitution options array is compatible with initial one.

> _Related examples_: [test_105_gem-u8g2_sh1106_language.ino](https://gist.github.com/Spirik/5dc51d179a0eb98cb53db19fbc0e3e10) (GEM - Localization on [Wokwi](https://wokwi.com/projects/474307667307242497))

## Create `byte` value spinner

Define `byte` variable:

```cpp
byte byteNumber = 50;
```

Define settings (boundaries) of the spinner:

```cpp
GEMSpinnerBoundariesByte mySpinnerBoundaries = { .step = 10, .min = 0, .max = 150 };
// or
GEMSpinnerBoundariesByte mySpinnerBoundaries = { 10, 0, 150 };
```

Supply settings to `GEMSpinner` constructor:

```cpp
GEMSpinner myByteSpinner(mySpinnerBoundaries);
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSpinner myByteSpinner(mySpinnerBoundaries, GEM_LOOP);
```

Create menu item linked to `byteNumber` variable and to `myByteSpinner`, and labeled "Number":

```cpp
GEMItem menuItemByteNumber("Number:", byteNumber, myByteSpinner);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemByteNumber);
```

> _Related examples_: [test_73_gem-u8g2_sh1106_encoder_spinner-example.ino](https://gist.github.com/Spirik/7d028fe10894da584262cb91729f7072) (GEM - Spinners! on [Wokwi](https://wokwi.com/projects/410889496248755201))

## Create `int` value spinner

Define `int` variable:

```cpp
int intNumber = 0;
```

Define settings (boundaries) of the spinner:

```cpp
GEMSpinnerBoundariesInt mySpinnerBoundaries = { .step = 10, .min = -150, .max = 150 };
// or
GEMSpinnerBoundariesInt mySpinnerBoundaries = { 10, -150, 150 };
```

Supply settings to `GEMSpinner` constructor:

```cpp
GEMSpinner myIntSpinner(mySpinnerBoundaries);
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSpinner myIntSpinner(mySpinnerBoundaries, GEM_LOOP);
```

Create menu item linked to `intNumber` variable and to `myIntSpinner`, and labeled "Number":

```cpp
GEMItem menuItemIntNumber("Number:", intNumber, myIntSpinner);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemIntNumber);
```

> _Related examples_: [test_73_gem-u8g2_sh1106_encoder_spinner-example.ino](https://gist.github.com/Spirik/7d028fe10894da584262cb91729f7072) (GEM - Spinners! on [Wokwi](https://wokwi.com/projects/410889496248755201))

## Create `float` value spinner

Define `float` variable:

```cpp
float floatNumber = 0;
```

Define settings (boundaries) of the spinner:

```cpp
GEMSpinnerBoundariesFloat mySpinnerBoundaries = { .step = 0.5, .min = -10, .max = 10 };
// or
GEMSpinnerBoundariesFloat mySpinnerBoundaries = { 0.5, -10, 10 };
```

Supply settings to `GEMSpinner` constructor:

```cpp
GEMSpinner myFloatSpinner(mySpinnerBoundaries);
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSpinner myFloatSpinner(mySpinnerBoundaries, GEM_LOOP);
```

Create menu item linked to `floatNumber` variable and to `myFloatSpinner`, and labeled "Number":

```cpp
GEMItem menuItemFloatNumber("Number:", floatNumber, myFloatSpinner);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemFloatNumber);
```

By default, `float` variable is displayed with 6 digits after decimal point (and rounded accordingly if necessary), i.e. `1.500000`. To change that, call `GEMItem::setPrecision()` method:

```cpp
menuItemFloatNumber.setPrecision(1);
```

That will result in `1.5` being displayed as a value of the menu item (and that value will be saved to a linked variable).

> See [Floating-point variables](https://github.com/Spirik/GEM#floating-point-variables) section of Readme for more details on `float` and `double` variables support.

> _Related examples_: [test_73_gem-u8g2_sh1106_encoder_spinner-example.ino](https://gist.github.com/Spirik/7d028fe10894da584262cb91729f7072) (GEM - Spinners! on [Wokwi](https://wokwi.com/projects/410889496248755201))

## Create `double` value spinner

Define `double` variable:

```cpp
double doubleNumber = 0;
```

Define settings (boundaries) of the spinner:

```cpp
GEMSpinnerBoundariesDouble mySpinnerBoundaries = { .step = 0.05, .min = -2, .max = 2 };
// or
GEMSpinnerBoundariesDouble mySpinnerBoundaries = { 0.05, -2, 2 };
```

Supply settings to `GEMSpinner` constructor:

```cpp
GEMSpinner myDoubleSpinner(mySpinnerBoundaries);
```

It is possible to make options loop. Supply `GEM_LOOP` (or `true`) as the last argument to constructor:

```cpp
GEMSpinner myDoubleSpinner(mySpinnerBoundaries, GEM_LOOP);
```

Create menu item linked to `doubleNumber` variable and to `myDoubleSpinner`, and labeled "Number":

```cpp
GEMItem menuItemDoubleNumber("Number:", doubleNumber, myDoubleSpinner);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemDoubleNumber);
```

By default, `double` variable is displayed with 6 digits after decimal point (and rounded accordingly if necessary), i.e. `-1.050000`. To change that, call `GEMItem::setPrecision()` method:

```cpp
menuItemDoubleNumber.setPrecision(2);
```

That will result in `-1.05` being displayed as a value of the menu item (and that value will be saved to a linked variable).

> See [Floating-point variables](https://github.com/Spirik/GEM#floating-point-variables) section of Readme for more details on `float` and `double` variables support.

> _Related examples_: [test_73_gem-u8g2_sh1106_encoder_spinner-example.ino](https://gist.github.com/Spirik/7d028fe10894da584262cb91729f7072) (GEM - Spinners! on [Wokwi](https://wokwi.com/projects/410889496248755201))

## Add `produceOptionNameByIndexCallback()` callback

It is possible to define a callback function that will be called before option name of a select (or option value of a spinner) is printed on the screen. Potentially can be used to override option name being printed (by returning new option name as `char*` string from a callback), e.g. to form it dynamically based on index of an option. If `void` is returned from the callback function, default option name is printed.  Callback function should expect the following arguments to be passed to it when it is executed:  
    * `pSelect` - pointer to `GEMselect` object this callback is attached to;  
    * `index` - index of an option that is about to be printed on screen;  
    * `menuItem` - pointer to corresponding `GEMItem` object.

### GEMSelect

Create your select as usual:

```cpp
byte toggleFlag = 0;
SelectOptionByte mySelectOptions[] = {{"On", 1}, {"Off", 0}};
GEMSelect mySelect(sizeof(mySelectOptions)/sizeof(SelectOptionByte), mySelectOptions);
```

Later in the sketch (e.g. during menu setup) set callback by calling `setProduceOptionNameByIndexCallback()` method of your select object:

```cpp
mySelect.setProduceOptionNameByIndexCallback(produceMySelectOptionNameByIndex);
```

Or attach callback directly in a constructor when creating select:

```cpp
const char* produceMySelectOptionNameByIndex(GEMSelect*, int, GEMItem*);  // Forward declaration
GEMSelect mySelect(sizeof(mySelectOptions)/sizeof(SelectOptionByte), mySelectOptions, false, produceMySelectOptionNameByIndex);
```

And define its function:

```cpp
const char* produceMySelectOptionNameByIndex(GEMSelect* pSelect, int index, GEMItem* menuItem) {
  const GEMItem* currentMenuItem = menu.getCurrentMenuPage()->getCurrentMenuItem();
  if (menuItem == currentMenuItem && menu.isEditMode()) {
    Serial.print(F("Index: "));
    Serial.print(index);
    Serial.print(F(" | Default value: "));
    Serial.print(pSelect->getOptionNameByIndex(index));
    Serial.print(F(" | Options type: "));
    Serial.print(pSelect->getType());
    Serial.print(F(" | Options count: "));
    Serial.print(pSelect->getLength());
    Serial.print(F(" | Avail. value length: "));
    Serial.println(menu.getMenuItemValueLength());
  }
  // Return new (overriden) value...
  const char* alternativeOptions[] = {"Foo", "Bar"};
  return alternativeOptions[index];
  // ...or return nullptr to print default value
  // return nullptr;
}
```

### GEMSpinner

Create your spinner as usual:

```cpp
int interval = 100;
GEMSpinnerBoundariesInt spinnerIntervalBoundaries = { .step = 50, .min = 50, .max = 150 };
GEMSpinner spinnerInterval(spinnerIntervalBoundaries, GEM_LOOP);
```

Later in the sketch (e.g. during menu setup) set callback by calling `setProduceOptionNameByIndexCallback()` method of your spinner object:

```cpp
spinnerInterval.setProduceOptionNameByIndexCallback(produceSpinnerIntervalOptionNameByIndex);
```

Or attach callback directly in a constructor when creating spinner:

```cpp
const char* produceSpinnerIntervalOptionNameByIndex(GEMSelect*, int, GEMItem*);
GEMSpinner spinnerInterval(spinnerIntervalBoundaries, GEM_LOOP, produceSpinnerIntervalOptionNameByIndex);
```

And define its function:

```cpp
const char* produceSpinnerIntervalOptionNameByIndex(GEMSpinner* pSpinner, int index, GEMItem* menuItem) {
  const GEMItem* currentMenuItem = menu.getCurrentMenuPage()->getCurrentMenuItem();
  if (menuItem == currentMenuItem && menu.isEditMode()) {
    Serial.print(F("Index: "));
    Serial.print(index);
    
    Serial.print(F(" | Default value: "));
    
    // void* pLinkedVariable = currentMenuItem->getLinkedVariablePointer();
    // GEMSpinnerValue valueTmp = pSpinner->getOptionNameByIndex(pLinkedVariable, index);
    // - or -
    GEMSpinnerValue valueTmp = pSpinner->getOptionNameByIndex(&interval, index);
    
    Serial.print(valueTmp.valInt);
    
    Serial.print(F(" | Options type: "));
    Serial.print(pSpinner->getType());
    Serial.print(F(" | Options count: "));
    Serial.print(pSpinner->getLength());
    Serial.print(F(" | Avail. value length: "));
    Serial.println(menu.getMenuItemValueLength());
  }
  // Return new (overriden) value...
  const char* alternativeOptions[] = {"Foo", "Bar", "Tar"};
  return alternativeOptions[index];
  // ...or return nullptr to print default value
  // return nullptr;
}
```

## Add menu item callback (basic)

You can define function that will be called when associated with menu item variable is successfully saved. You should forward-declare it before supplying it to menu item `GEMItem` constructor:

```cpp
void validateInterval();
GEMItem menuItemInterval("Interval:", interval, validateInterval);

void loadPreset();
GEMItem menuItemName("Mode:", mode, myModeSelect, loadPreset);
```

Later in the sketch define this function:

```cpp
void validateInterval() {
  // Do something, e.g. validate value of the variable and change it accordingly:
  if (interval < 0) {
    interval = 0;
  }
}

void loadPreset() {
  // Do something, e.g. print selected value to Serial Monitor:
  Serial.print("Mode option set: ");
  Serial.println(mode);
  // ...or apply predefined values to other variables
  // based on the selected option, thus creating sort of preset selector
  switch (mode) {
    case 0:
      interval = 120;
      break;
    case 1:
      interval = 500;
      break;
    case 2:
      interval = 1000;
      break;
  }
}
```

It is possible to programmatically navigate through menu items in callback function by calling traversing methods such as `GEMPage::setCurrentMenuItemIndex()` and simulating key presses with `menu.registerKeyPress()` (e.g. to automatically move cursor to the next menu item after editing the current one). However, keep in mind that it can be tricky in some cases (especially in terms of correctly redrawing menu with `menu.drawMenu()`) due to inner workings of GEM and differences between graphics libraries and even different displays (e.g. equipped with buffer or not). For instance, it may be necessary to explicitly call `menu.drawMenu()` after changing current menu item index with `GEMPage::setCurrentMenuItemIndex()` for Adafruit GFX version but before calling `menu.registerKeyPress(GEM_KEY_OK)`.

> _Related examples_: [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]], [[Example 05: Encoder|Example-05:-Encoder]], [[Example 06: Todo List|Example-06:-Todo-List]], [test_79_gem-u8g2_sh1106_callback-wizard.ino](https://gist.github.com/Spirik/aa840bf011852db25266c5519e694687) (GEM - Callback Wizard on [Wokwi](https://wokwi.com/projects/419142050690399233)), [test_80_gem-agfx_sh1106_callback-wizard.ino](https://gist.github.com/Spirik/05081aa4de7f0a47c9f511f13c50829c)

## Add menu item callback (with callback arguments)

Callback function (that will be called when associated with menu item variable is successfully saved) optionally can expect argument of type [`GEMCallbackData`](https://github.com/Spirik/GEM#gemcallbackdata) to be passed to it when it is executed. In this case optional user-defined value of an argument can be specified. You should forward-declare callback function before supplying it to menu item `GEMItem` constructor:

```cpp
const int defaultInterval = 100;
void validateInterval(GEMCallbackData callbackData);
GEMItem menuItemInterval("Interval:", interval, validateInterval, defaultInterval);  // defaultInterval is user-defined callback value

void loadPreset(GEMCallbackData callbackData);
GEMItem menuItemName("Mode:", mode, myModeSelect, loadPreset, "Mode option set: "); // String "Mode option set: " is user-defined callback value
```

Later in the sketch define this function:

```cpp
void validateInterval(GEMCallbackData callbackData) {
  // Do something, e.g. validate value of the variable and change it accordingly
  // based on user-defined callback argument:
  if (interval < callbackData.valInt) {
    interval = callbackData.valInt;
  }
}

void loadPreset(GEMCallbackData callbackData) {
  // Do something, e.g. print selected value to Serial Monitor
  // after printing user-defined callback argument:
  Serial.print(callbackData.valChar);
  Serial.println(mode);
  // ...or apply predefined values to other variables
  // based on the selected option, thus creating sort of preset selector
  switch (mode) {
    case 0:
      interval = 120;
      break;
    case 1:
      interval = 500;
      break;
    case 2:
      interval = 1000;
      break;
  }
}
```

> _Related examples_: [test_73_gem-u8g2_sh1106_encoder_spinner-example.ino](https://gist.github.com/Spirik/7d028fe10894da584262cb91729f7072) (GEM - Spinners! on [Wokwi](https://wokwi.com/projects/410889496248755201))

## Add menu item preview callback

You can define function that will be called in edit mode when intermediate values of associated variable is changed. It can be used to preview effects of updating the variable before saving it. Though it is not recommended to dinamycally update structure or appearance of the menu in that way, this can be useful for sending updates to externally connected devices in order to preview changing color of LEDs, brightness of the display, volume, etc.

Detailed description of data structure `GEMPreviewCallbackData` that is passed to preview callback as an argument can be found in corresponding [section](https://github.com/Spirik/GEM#gempreviewcallbackdata) of Readme.

If edition of variable is cancelled (i.e. user exits edit mode without saving), then preview callback will be called once again with `previewString` property set to `nullptr` and `previewSelectNum` set to `-1` (actual preview value is undefined in that case).

As an example, let's create range spinner with both preview and save callbacks.

First, create `byte` variable and range spinner object and menu item. We also declare _save callback_ (function that will be called when variable is saved as opposed to _preview callback_ which is called during edit and cancellation of edit).

```cpp
// byte spinner
byte byteNumber = 50;
GEMSpinnerBoundariesByte spinnerByteBoundaries = { .step = 10, .min = 0, .max = 150 };
GEMSpinner spinnerByte(spinnerByteBoundaries, GEM_LOOP);

// Spinner menu item
void saveCallback(GEMCallbackData callbackData); // Forward declaration of optional save callback
const char* varId = "my_byte_var"; // User-defined string that will be passed as a part of callback argument
GEMItem menuItemByteNumber("Byte:", byteNumber, spinnerByte, saveCallback, varId);
```

Then attach preview callback to menu item (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called). Callback itself can be defined later in the sketch.

```cpp
menuItemByteNumber.setPreviewCallback(previewSpinner);
```

Later in the sketch define callbacks:

```cpp
// Save callback
void saveCallback(GEMCallbackData callbackData) {
  Serial.print("Selected value: ");
  Serial.print(byteNumber);
  Serial.print(" | User-defined callback data: "); // Get user-defined variable as a part of previewData.callbackData property
  Serial.println(callbackData.valChar);
}

// Preview callback
void previewSpinner(GEMPreviewCallbackData previewData) {
  const int selectedIndex = previewData.previewSelectNum;
  if (selectedIndex != -1) {
    Serial.print(selectedIndex);
    Serial.print(" | ");
    Serial.print(previewData.previewValByte);
    Serial.print(" | Type: ");
    Serial.print(previewData.type);
    Serial.print(" | User-defined callback data: ");
    Serial.println(previewData.callbackData.valChar); // Get user-defined variable as a part of previewData.callbackData property
  } else {
    Serial.print("Cancel. Original value remains: ");
    Serial.println(byteNumber);
  }
}
```

In a similar way preview callback can be specified for selects and editable variables (except for boolean variables).

> _Related examples_: [test_91_gem-u8g2_sh1106_previewCallback_leds.ino](https://gist.github.com/Spirik/f1475d1a86c4bd6ba6a495c4fcacd8bc) (GEM - Preview Callbacks with LEDs! on [Wokwi](https://wokwi.com/projects/446631371931402241))

## Make menu item readonly

Readonly menu items are marked with symbol `^` and won't allow user to interact with the associated variable (as well as activate readonly menu links or buttons). Of course, it still can be changed programmatically.

You can mark menu item as readonly during its creation, e.g.:

```cpp
GEMItem menuItemByteNumber("Byte:", byteNumber, GEM_READONLY);
GEMItem menuItemName("Name:", name, myNameSelect, GEM_READONLY);
GEMItem menuItemButton("Print", printData, GEM_READONLY);
GEMItem menuItemSettings("Settings", menuPageSettings, GEM_READONLY);
```

Note that you cannot specify both readonly mode and callback (see above) in the same constructor. However, you can set readonly mode for menu item with (or without) callback explicitly later using `GEMItem::setReadonly()` method:

```cpp
menuItemByteNumber.setReadonly(); // Enable readonly mode
menuItemIntNumber.setReadonly(true); // Enable readonly mode
menuItemName.setReadonly(false); // Disable readonly mode
```

To get current state of the menu item use `GEMItem::getReadonly()` method:

```cpp
bool isReadonly = menuItemByteNumber.getReadonly();
```

You can use it to toggle readonly mode of the menu item by supplying its negated output directly to `GEMItem::setReadonly()` method:

```cpp
menuItemByteNumber.setReadonly(!menuItemByteNumber.getReadonly());
```

> _Related examples_: [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Hide or show menu item

Hidden menu items won't be printed to the screen the next time menu is drawn (and user won't be able to activate them via graphical interface of the menu). To hide or show menu item use the following methods:

```cpp
menuItemByteNumber.hide(); // Hide
menuItemIntButton.hide(true); // Hide
menuItemPrintButton.hide(false); // Show
menuItemName.show(); // Show
```

To get current state of the menu item use `GEMItem::getHidden()` method:

```cpp
bool isHidden = menuItemByteNumber.getHidden();
```

You can use it to toggle menu item visibility by supplying its negated output directly to `GEMItem::hide()` method:

```cpp
menuItemByteNumber.hide(!menuItemByteNumber.getHidden());
```

> _Related examples_: [[Example 06: Todo List|Example-06:-Todo-List]]

## Remove menu item

It is possible to remove menu item from menu page completely. Unlike `GEMItem::hide()`, this will unlink menu item from menu page, so it can be added to another (or the same) menu page later.

```cpp
menuItemByteNumber.remove();
```

> _Related examples_: [[Example 06: Todo List|Example-06:-Todo-List]]

## Add menu item at a specified position

By default menu item is added at the end of the list of menu items of the page (including hidden ones). It is possible to add menu item at a specified position (zero-based number from 0 to 255), which is passed a second argument to `GEMPage::addMenuItem()` method. The following will add menu item as a third menu item (out of total number of menu items of the menu page including hidden ones) of the Settings menu page:

```cpp
menuPageSettings.addMenuItem(menuItemByteNumber, 2);
```

If it is required to consider only visible menu items (out of all), it is possible to pass flag `GEM_ITEMS_VISIBLE` (equals to `false`) as a third argument:

```cpp
menuPageSettings.addMenuItem(menuItemByteNumber, 2, GEM_ITEMS_VISIBLE);
// or
menuPageSettings.addMenuItem(menuItemByteNumber, 2, false);
```

If position is set to 0 and menu page has parent menu page, menu item will be added at position 1 instead (i.e. as a second menu item, after built-in Back button).

> _Related examples_: [[Example 06: Todo List|Example-06:-Todo-List]]

## Traverse menu items

If it is required, it is possible to iterate through the list of menu items on the menu page using `GEMPage::getMenuItem()` (to get menu item at a specified position on the menu page) and `GEMItem::getMenuItemNext()` (to get pointer to the following menu item) methods.

```cpp
GEMItem* menuItemTmp = menuPageList.getMenuItem(1); // Get second menu item in a menu page to start traversing (counting hidden ones)
// GEMItem* menuItemTmp = menuPageList.getMenuItem(1, GEM_ITEMS_VISIBLE); // Get second menu item in a menu page to start traversing (counting only visible ones)

// Iterate until end of menu items list is reached
while (menuItemTmp != nullptr) {
  menuItemTmp = menuItemTmp->getMenuItemNext(); // Get pointer to next menu item, including hidden ones
  // menuItemTmp = menuItemTmp->getMenuItemNext(GEM_ITEMS_VISIBLE); // Get pointer to next menu item, including only visible ones
  // Do something, e.g. check menu item title...
  const char* title = menuItemTmp->getTitle();
  // ...or callback data, associated with menu item
  GEMCallbackData callbackData = menuItemTmp->getCallbackData();
}
```

Methods such as `GEMPage::getCurrentMenuItemIndex()` and `GEMPage::setCurrentMenuItemIndex()` allow to get index of currently selected menu item on a menu page and to move focus to the desired menu item accordingly. It is possible to perform traversing operations in a user-defined callbacks (e.g. upon saving variable or clicking a button). It may be required to call `menu.drawMenu()` to see changes on the screen in some cases.

```cpp
void selectNextMenuItem(bool pressOK = false) {
  // Get current menu item index
  GEMPage* currentMenuPage = menu.getCurrentMenuPage();
  byte menuItemIndex = currentMenuPage->getCurrentMenuItemIndex();
  // Set pointer to the next menu item
  currentMenuPage->setCurrentMenuItemIndex(menuItemIndex + 1);
  // menu.drawMenu(); // Uncomment for Adafruit GFX version for correct redraw (no display.display() call needed here even for buffer-equipped displays)
  if (pressOK) {
    // Simulate GEM_KEY_OK press on the next menu item
    menu.registerKeyPress(GEM_KEY_OK);
  }
}
```

See section [Add menu item callback (basic)](#add-menu-item-callback-basic) for additional information.

> _Related examples_: [[Example 06: Todo List|Example-06:-Todo-List]], [test_79_gem-u8g2_sh1106_callback-wizard.ino](https://gist.github.com/Spirik/aa840bf011852db25266c5519e694687) (GEM - Callback Wizard on [Wokwi](https://wokwi.com/projects/419142050690399233)), [test_80_gem-agfx_sh1106_callback-wizard.ino](https://gist.github.com/Spirik/05081aa4de7f0a47c9f511f13c50829c)

## Create button (basic)

To create menu button that will call certain user-defined function, you should first forward-declare this function before supplying it to menu item `GEMItem` constructor:

```cpp
void printData();
GEMItem menuItemPrintButton("Print", printData);
```

Later in the sketch define this function:

```cpp
void printData() {
  Serial.print("Number is: ");
  Serial.println(number);
}
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 06: Todo List|Example-06:-Todo-List]]

## Create button (with callback arguments)

Callback function (that will be called when button is pressed) optionally can expect argument of type [`GEMCallbackData`](https://github.com/Spirik/GEM#gemcallbackdata) to be passed to it when it is executed. In this case optional user-defined value of an argument can be specified. You should forward-declare callback function before supplying it to menu item `GEMItem` constructor:

```cpp
void pressButton(GEMCallbackData callbackData);
GEMItem menuItemButton("Light Switch", pressButton, "light_switch_1"); // String "light_switch_1" is user-defined callback value
```

Later in the sketch define this function:

```cpp
void pressButton(GEMCallbackData callbackData) {
  Serial.print("Button ID: ");
  Serial.print(callbackData.valChar); // Accessing user-defined callback argument
  Serial.print(" | Button title: ");
  Serial.println(callbackData.pMenuItem->getTitle()); // Accessing menu item title
}
```

## Create button (advanced, with custom context)

To create menu button that will create new [context](https://github.com/Spirik/GEM#gemcontext) (which can have its own enter (setup) and exit callbacks as well as loop function), you should first forward-declare initial function before supplying it to menu item `GEMItem` constructor:

```cpp
void buttonAction();
GEMItem menuItemButton("Blink!", buttonAction);
```

Later in the sketch define this function:

```cpp
void buttonAction() {
  // Declaration of context functions
  menu.context.loop = buttonContextLoop;
  menu.context.enter = buttonContextEnter; // Optional
  menu.context.exit = buttonContextExit; // Optional
  // Call of context functions
  menu.context.enter();
  //menu.context.allowExit = false; // Set to false if required to manually exit
                                    // the context loop from within the loop itself
                                    // (default is true)
}
```

Then define all context-related functions (optional enter and exit callbacks, and loop function):

```cpp
void buttonContextEnter() {
  // Running some user-defined routines that usually belongs to setup()
  // Clear LCD screen
  glcd.clearScreen();
  // Initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

void buttonContextLoop() {
  // Do something in the loop() function you would normally do in the sketch,
  // e.g. blink built in LED
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
}

void buttonContextExit() {
  // Set GEM specific settings to their values
  menu.reInit();
  // Draw menu back to screen
  menu.drawMenu();
  // Clear context (assigns `nullptr` values to function pointers
  // of the `context` property of the `GEM` object
  // and resets `allowExit` flag to its default state)
  menu.clearContext();
}
```

To exit currently running context and return to menu, press button associated with `GEM_KEY_CANCEL` key (only if `context.allowExit` flag is set to its default value of `true`, otherwise you should handle exit from the loop manually and call `context.exit()` explicitly) - `context.exit()` callback will be called.

> _Related examples_: [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Create submenu

Create additional menu page and menu item linked to this page:

```cpp
GEMPage menuPageSettings("Settings");
GEMItem menuItemMainSettings("Settings", menuPageSettings);
```

Add menu item to existing menu page, where you'd like the link to the submenu to appear, and specify parent menu page, so that menu would know what page to return to when exiting submenu (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemMainSettings);
menuPageSettings.setParentMenuPage(menuPageMain);
```

Alternatively it is possible to specify parent menu page during submenu object creation (since GEM ver. 1.4.6):

```cpp
GEMPage menuPageSettings("Settings", menuPageMain);
```

If `GEMPage::setParentMenuPage()` is called additional time, previously added parent menu page will be overridden with the newly passed one.

> _Related examples_: [[Example 02: Blink|Example-02:-Blink]], [[Example 05: Encoder|Example-05:-Encoder]], [[Example 06: Todo List|Example-06:-Todo-List]]

## Chain operations

It is possible to chain calls to some of the common methods of `GEM`, `GEM_u8g2`, `GEM_adafruit_gfx`, `GEMPage`, `GEMItem` objects (since GEM ver. 1.4.6):

```cpp
menuPageSettings
  .addMenuItem(menuItemInterval)
  .addMenuItem(menuItemLabel)
  .setParentMenuPage(menuPageMain);

menu
  .reInit()
  .drawMenu()
  .clearContext();
```

## Add `drawMenu()` callback

It is possible to specify function that will be called at the end of each `drawMenu()` call of `GEM`, `GEM_u8g2` or `GEM_adafruit_gfx` (including explicit calls in your sketch and implicit calls in GEM source code). This callback can be used to draw something on top of the menu, for example battery status icon in title row of the menu page (or any other graphics or text for that matter).

First, define sprites that you would like to draw. Use draw routines and sprite format of your selected graphics library (AltSerialGraphicLCD, U8g2 or Adafruit GFX). U8g2 used in the example below.

```cpp
// Battery icons (in XBM format for U8g2)
#define batteryWidth  10
#define batteryHeight 6
static const unsigned char battery0Bits [] U8X8_PROGMEM = {
  0xFF, 0x01, 0x01, 0x01, 0x01, 0x03, 0x01, 0x03, 0x01, 0x01, 0xFF, 0x01
};
static const unsigned char battery1Bits [] U8X8_PROGMEM = {
  0xFF, 0x01, 0x01, 0x01, 0x05, 0x03, 0x05, 0x03, 0x01, 0x01, 0xFF, 0x01
};
static const unsigned char battery2Bits [] U8X8_PROGMEM = {
  0xFF, 0x01, 0x01, 0x01, 0x15, 0x03, 0x15, 0x03, 0x01, 0x01, 0xFF, 0x01
};
static const unsigned char battery3Bits [] U8X8_PROGMEM = {
  0xFF, 0x01, 0x01, 0x01, 0x55, 0x03, 0x55, 0x03, 0x01, 0x01, 0xFF, 0x01
};

// Array of battery icons
const unsigned char* batteryIcon[4] = {
	battery0Bits,
	battery1Bits,
	battery2Bits,
	battery3Bits
};

// Currently displayed icon (should be determined dynamically based on real battery status)
byte batteryLevel = 3;
```

Later in the sketch during menu setup set callback by calling `setDrawMenuCallback()` method of your menu object:

```cpp
menu.setDrawMenuCallback(drawStatus);
```

And define its function:

```cpp
void drawStatus() {
  // Draw battery icon in top right corner of the screen
  u8g2.drawXBMP((u8g2.getDisplayWidth() - batteryWidth) - 1, 0, batteryWidth, batteryHeight, batteryIcon[batteryLevel]);
}
```

This example can be enhanced by calling `drawStatus()` not only as a callback of `drawMenu()` method, but also by timer (so that battery icon updated more frequently) if necessary.

Note that for different versions of GEM this callback may be called different number of times: e.g. U8g2 version of GEM calls `drawMenu()` method more often than other versions do, especially when buffer modes `_1` or `_2` of U8g2 is enabled. Additionaly, Adafruit GFX and AltSerialGraphicLCD versions of GEM make use of partial updates of the screen, hence call to `drawMenu()` is less common. Keep that in mind when specifying callback function, and consider using U8g2 version of GEM with full buffer `_F` mode.

> _Related examples_: [test_62_gem-drawMenuCallback_u8g2_sh1106_encoder.ino](https://gist.github.com/Spirik/4e5c51dad9c801b2b5cc7682cb154f60) ([Wokwi](https://wokwi.com/projects/388726827759695873))

## Add `drawSprite()` callback

It is possible to specify function that will be called at the _start_ of `drawSprite()` call of `GEM`, `GEM_u8g2` or `GEM_adafruit_gfx`. Potentially can be used to skip drawing of a certain icon (if `false` is returned from the callback function) and/or draw a custom icon for a specific menu item in place of a default one (however note, that size and offsets reserved on the screen for the icon will remain the same as for original icon).

Callback function should expect the following arguments to be passed to it when it is executed:  
* `x`, `y` - coordinates the sprite is expected to be drawn at;  
* `spritedId` - alias of the icon being drawn (refer to [[Custom icons|Custom-icons]] page of wiki for the list of available aliases);  
* Fourth argument can be the following depending on graphics library being used:
  * `mode` - **AltSerialGraphicLCD version**: drawing mode passed internally to the AltSerialGraphicLCD `drawSprite()` method: when set to `GLCD_MODE_NORMAL` the sprite is drawn on the screenn as-is, when set to `GLCD_MODE_REVERSE` the sprite is inverted first;  
  * `color` - **Adafruit GFX version**: color of the sprite being drawn (refer to Adafruit documentation for detailed description of a format);  
  * omitted - **U8g2 version** (the `menuItem` argument follows instead);
* `menuItem` - pointer to `GEMItem` object for which sprite is being drawn.

To customize icon of a specific menu item, first define sprites that you would like to draw. Use draw routines and sprite format of your selected graphics library (AltSerialGraphicLCD, U8g2 or Adafruit GFX). U8g2 used in the example below.

```cpp
#define arrowBtn_play_width 6
#define arrowBtn_play_height 8
static const unsigned char arrowBtn_play_bits [] U8X8_PROGMEM = {
  0x00, 0x00, 0x02, 0x06, 0x0E, 0x06, 0x02, 0x00
};

GEMSprite arrowBtn_play = {arrowBtn_play_width, arrowBtn_play_height, arrowBtn_play_bits};

#define arrowBtn_pause_width 6
#define arrowBtn_pause_height 8
static const unsigned char arrowBtn_pause_bits [] U8X8_PROGMEM = {
  0x00, 0x00, 0x1B, 0x1B, 0x1B, 0x1B, 0x1B, 0x00
};

GEMSprite arrowBtn_pause = {arrowBtn_pause_width, arrowBtn_pause_height, arrowBtn_pause_bits};
```

We will swap default button icon with these sprites (based on some additional conditional flag). We can identify button we want to customize by getting its title value with `getTitle()` method. Or alternatively it is possible to specify a unique ID for that button and populate `GEMCallbackData` with it.

```cpp
// Custom flag that determines which icon to draw
bool isPlaying = false;

// Define a custom ID that will help to identify specific button
// (normally it would be an int or a byte but we are using string here for demonstration purposes)
#define PLAY_BUTTON_ID "play_button"

...

// Create menu button that will trigger togglePlay() function.
// We should forward-declare it in order to pass to GEMItem constructor
void togglePlay(); // Forward declaration
// Set a custom ID associated with a button to help to identify it later in callbacks
GEMItem menuItemButton("Play", togglePlay, PLAY_BUTTON_ID);
```

Later in the sketch during menu setup set callback by calling `setDrawSpriteCallback()` method of your menu object:

```cpp
menu.setDrawSpriteCallback(drawCustomIcon);
```

And define its function:

```cpp
bool drawCustomIcon(u8g2_uint_t x, u8g2_uint_t y, byte spriteId, GEMItem* menuItem) {
  // Validity check: we only want to override an icon of a specific button...
  if (spriteId == GEM_ICON_ARROW_BTN && menuItem != nullptr) {
    const char* buttonId = menuItem->getCallbackData().valChar;
    // ...and that button has a an ID attached to it as a part of GEMCallbackData object
    if (buttonId == PLAY_BUTTON_ID) {
      // Draw different versions of icon based on isPlaying flag
      if (isPlaying) {
        u8g2.drawXBMP(x-1, y, arrowBtn_pause.width, arrowBtn_pause.height, arrowBtn_pause.image);
      } else {
        u8g2.drawXBMP(x-1, y, arrowBtn_play.width, arrowBtn_play.height, arrowBtn_play.image);
      }
      // Return false to skip drawing default icon
      return false;
    }
  }
  // Return true to draw default icon
  return true;
}
```

Note that for different versions of GEM this callback may be called different number of times: e.g. U8g2 version of GEM calls `drawSprite()` method more often than other versions do, especially when buffer modes `_1` or `_2` of U8g2 is enabled. Keep that in mind when specifying callback function, and consider using U8g2 version of GEM with full buffer `_F` mode.

> _Related examples_: [test_98_gem-u8g2_sh1106_custom-sprites.ino](https://gist.github.com/Spirik/1bab5ef9eeb1ffad3e1594e44936464c) + [sprites-u8g2-custom.h](https://gist.github.com/Spirik/64b416ace162f81e2c399fcf780a8d95) ([Wokwi](https://wokwi.com/projects/464259857527523329))

## Detect key presses with `KeyDetector`

[KeyDetector](https://github.com/Spirik/KeyDetector) library provides an easy way to detect single digital push-button presses (wired with pulldown resistor, so the HIGH means that the button is pressed). To make use of it, first install and include it into your sketch:

```cpp
#include <KeyDetector.h>
```

Then define pins you want to detect signal on:

```cpp
const byte downPin = 2;
const byte leftPin = 3;
const byte rightPin = 4;
const byte upPin = 5;
const byte cancelPin = 6;
const byte okPin = 7;
```

Create array of `Key` objects that will link GEM key identifiers with corresponding pin:

```cpp
Key keys[] = {{GEM_KEY_UP, upPin}, {GEM_KEY_RIGHT, rightPin}, {GEM_KEY_DOWN, downPin}, {GEM_KEY_LEFT, leftPin}, {GEM_KEY_CANCEL, cancelPin}, {GEM_KEY_OK, okPin}};
```

Create `KeyDetector` object:

```cpp
KeyDetector myKeyDetector(keys, sizeof(keys)/sizeof(Key));
```

To account for switch bounce effect of the buttons (if occur) you may want to specify `debounceDelay` (in ms) as the third argument to `KeyDetector` constructor:

```cpp
KeyDetector myKeyDetector(keys, sizeof(keys)/sizeof(Key), 10);
```

Specify push-buttons pin modes in `setup()` routine:

```cpp
pinMode(downPin, INPUT);
pinMode(leftPin, INPUT);
pinMode(rightPin, INPUT);
pinMode(upPin, INPUT);
pinMode(cancelPin, INPUT);
pinMode(okPin, INPUT);
```

Modify the `loop()` function to include key detection routines as follows:

```cpp
void loop() {
  // If menu is ready to accept button press...
  if (menu.readyForKey()) {
    // ...detect key press using KeyDetector library
    myKeyDetector.detect();
    // Pass pressed button to menu
    // (pressed button ID is stored in trigger property of KeyDetector object)
    menu.registerKeyPress(myKeyDetector.trigger);
  }
}
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Detect key presses with `U8g2`

If you are using U8g2 version of GEM, you can utilize [U8g2](https://github.com/olikraus/U8g2_Arduino) library built-in key press event detection (although it is still possible to use other key detection methods as well). To use it, first supply [`u8g2.begin()`](https://github.com/olikraus/u8g2/wiki/u8g2reference#begin) method with pin numbers the push-buttons (wired with pullup resistor, so the LOW means that the button is pressed) are attached to:

```cpp
u8g2.begin(/*Select/OK=*/ 7, /*Right/Next=*/ 4, /*Left/Prev=*/ 3, /*Up=*/ 5, /*Down=*/ 2, /*Home/Cancel=*/ 6);
```

Modify the `loop()` function to include press event detection through [`u8g2.getMenuEvent()`](https://github.com/olikraus/u8g2/wiki/u8g2reference#getmenuevent) method as follows:

```cpp
void loop() {
  // If menu is ready to accept button press...
  if (menu.readyForKey()) {
    // ...detect key press using U8g2 library
    // and pass pressed button to menu
    menu.registerKeyPress(u8g2.getMenuEvent());
  }
}
```

> _Related examples_: [[Example 01: Basic|Example-01:-Basic]], [[Example 02: Blink|Example-02:-Blink]], [[Example 03: Party Hard!|Example-03:-Party-Hard!]]

## Control menu from your sketch

To make menu perform requested operation (navigate, enter or exit edit mode, save variable, etc.) call `menu.registerKeyPress()` method with one of the GEM key identifiers as an argument:

```cpp
menu.registerKeyPress(GEM_KEY_NONE); // Do nothing

menu.registerKeyPress(GEM_KEY_UP); // Navigate up through the menu items list,
                                   // select next value of the digit/char
                                   // of editable variable, or previous option in select

menu.registerKeyPress(GEM_KEY_RIGHT); // Navigate through the link to another (child) menu page,
                                      // select next digit/char of editable variable,
                                      // execute code associated with button

menu.registerKeyPress(GEM_KEY_DOWN); // Navigate down through the menu items list,
                                     // select previous value of the digit/char
                                     // of editable variable, or next option in select

menu.registerKeyPress(GEM_KEY_LEFT); // Navigate through the Back button to the previous menu page,
                                     // select previous digit/char of editable variable

menu.registerKeyPress(GEM_KEY_CANCEL); // Navigate to the previous (parent) menu page,
                                       // exit edit mode without saving the variable,
                                       // exit context loop if allowed within context's settings

menu.registerKeyPress(GEM_KEY_OK); // Toggle bool menu item, enter edit mode
                                   // of the associated non-bool variable,
                                   // exit edit mode with saving the variable,
                                   // execute code associated with button
```

Check out an [example](https://github.com/Spirik/GEM/issues/57) of controlling menu with keyboard via Serial (e.g. Arduino Serial Monitor).

## Control menu with rotary encoder

Refer to Example 05: Encoder for possible implementation. Using `menu.invertKeysDuringEdit()` method to invert order in which characters loop when editing `char[17]` or number variables (or incremental spinners) may be beneficial to user experience, e.g. rotating knob clock-wise is generally associated with `GEM_KEY_DOWN` action during navigation through menu items, but in edit mode it seems more natural to increment a digit rather than to decrement it when performing the same clock-wise rotation.

> _Related examples_: [[Example 05: Encoder|Example-05:-Encoder]], [[Example 06: Todo List|Example-06:-Todo-List]]

## Disable floating-point support

It is possible to exclude support for editable `float` and `double` variables to save some space on your chip (up to 10% of program storage space on Arduino UNO R3). For that, locate file [config.h](https://github.com/Spirik/GEM/blob/master/src/config.h) that comes with the library, open it and comment out corresponding inclusion, i.e. change this line:

```cpp
#include "config/support-float-edit.h"
```

to

```cpp
// #include "config/support-float-edit.h"
```

Alternatively it is possible to disable floating-point support by defining `GEM_DISABLE_FLOAT_EDIT` flag. See [Floating-point variables](https://github.com/Spirik/GEM#floating-point-variables) section of Readme for more details.

Note that [option selects](#create-float-option-select) support `float` and `double` variables regardless of this setting.

## Disable spinner support

It is possible to exclude support for spinner menu items to save some space on your chip. For that, locate file [config.h](https://github.com/Spirik/GEM/blob/master/src/config.h) that comes with the library, open it and comment out corresponding inclusion, i.e. change this line:

```cpp
#include "config/support-spinner.h"
```

to

```cpp
// #include "config/support-spinner.h"
```

Alternatively it is possible to disable spinner support by defining `GEM_DISABLE_SPINNER` flag. See [GEMSpinner](https://github.com/Spirik/GEM#gemspinner) section of Readme for more details.

## Inherit classes

It is possible to make derived classes by inheriting classes supplied with GEM. That way it is possible to extend functionality of GEM by adding your own custom methods for accessing (getting and setting) otherwise protected fields without the need to modify source code.

```cpp
class GEMPageProxy : public GEMPage {
  public:
    using GEMPage::GEMPage;

    // Set currently selected (focused) menu item of the page by index (zero-based)
    void setCurrentItemNum(byte index) {
      currentItemNum = index;
    }
    
    // Get items count excluding hidden ones
    byte getItemsCount() {
      return itemsCount;
    }
    
    // Get items count incuding hidden ones
    byte getItemsCountTotal() {
      return itemsCountTotal;
    }
};

GEMPageProxy menuPageMain("Main Menu");

...

void foo() {
  // Get count of menu items on current page
  byte count = ((GEMPageProxy*)menu.getCurrentMenuPage())->getItemsCount();
  Serial.print("Items on current page: ");
  Serial.println(count);
  
  // Navigate to menu item with index 1
  ((GEMPageProxy*)menu.getCurrentMenuPage())->setCurrentItemNum(1);
}

```

Note that Advanced Mode is not required for simple inheritance described above.

(Since GEM ver. 1.6.1 method `GEMPage::setCurrentMenuItemIndex()` is made public, so the code above presented here more for illustration purposes of possible class inheritance than practical use).

## Override methods in Advanced Mode

First, make sure that [Advanced Mode](https://github.com/Spirik/GEM#advanced-mode) is enabled (by edition of [config.h](https://github.com/Spirik/GEM/blob/master/src/config.h) or by defining `GEM_ENABLE_ADVANCED_MODE` flag). Then it will be possible to override some of library methods, potentially further expanding (or altering in other ways) GEM functionality without the need to modify source code.

```cpp
class GEMProxy : public GEM_u8g2 {
  public:
    using GEM_u8g2::GEM_u8g2;

    GEM_u8g2& drawMenu() override {
      // Override drawMenu() code here
    }
};

GEMProxy menu(u8g2, GEM_POINTER_ROW, GEM_ITEMS_COUNT_AUTO);
```

## Use with STM32 environment

Pull request by __@mrc96__ is [available](https://github.com/Spirik/GEM/pull/126) to see how it is possible to modify U8g2 version of GEM to use outside of the Arduino framework. Note that it may not be fully backward compatible.

## Additional examples

Collection of additional examples and tricks:

* **[test_34_gem-u8g2_auto-load.ino](https://gist.github.com/Spirik/9d41973b13b6759ce0a2f8c5694f8771)**  
  Modification of the [Blink](https://github.com/Spirik/GEM/wiki/Example-02%3A-Blink) example. Loads Blink routine as soon as sketch starts.

* **[test_38_gem_dynamic-title.ino](https://gist.github.com/Spirik/42793033f5009c2826a3ca9ac62120b2)**  
  Temporary change title of the button upon pressing it.

* **[test_42_gem-agfx_loop-creation.ino](https://gist.github.com/Spirik/191fafd4095627cea7460ec47ae8a954)**  
  Create menu items with user-defined callback argument in a loop.

* **[Control GEM via Serial](https://github.com/Spirik/GEM/issues/57)**  
  Example of controlling menu with keyboard via Serial (e.g. Arduino Serial Monitor).

* **[Example-01_Basic_Feather.ino](https://gist.github.com/Spirik/5e3ce403a49f42c1c066989b0342b657)**  
  Modification of the [Basic](https://github.com/Spirik/GEM/wiki/Example-01%3A-Basic) example to work with [Adafruit Feather M0](https://learn.adafruit.com/adafruit-feather-m0-basic-proto) board equipped with [128x64 OLED FeatherWing](https://learn.adafruit.com/adafruit-128x64-oled-featherwing). Three of the available buttons are mapped to `GEM_KEY_OK` (BUTTON_A), `GEM_KEY_CANCEL` (BUTTON_B) and `GEM_KEY_DOWN` (BUTTON_C). Should be enough for basic navigation (although without an ability to properly edit variables).

* **[test_62_gem-drawMenuCallback_u8g2_sh1106_encoder.ino](https://gist.github.com/Spirik/4e5c51dad9c801b2b5cc7682cb154f60)**  
Add user-defined callback to draw battery icon in top right corner of the screen after menu is drawn. Version available on [Wokwi](https://wokwi.com/projects/388726827759695873).

* **[test_65_gem_u8g2_sh1106_encoder_proxy-menu-page.ino](https://gist.github.com/Spirik/c30f9551485d7c34b3ec07ccc01c344c)**  
Create submenu page that holds proxy variables, which update real variables upon save. Menu can have multiple menu items linked to the same proxy page. Submenu page title updated dynamically based on menu item clicked. "GEM - Proxy Page" version of this example available on [Wokwi](https://wokwi.com/projects/419165406918070273).

* **[test_73_gem-u8g2_sh1106_encoder_spinner-example.ino](https://gist.github.com/Spirik/7d028fe10894da584262cb91729f7072)**  
Example of using GEMSpinner menu items (with callback). Using rotary encoder as an input source. "GEM - Spinners!" version of this example available on [Wokwi](https://wokwi.com/projects/410889496248755201).

* **[test_79_gem-u8g2_sh1106_callback-wizard.ino](https://gist.github.com/Spirik/aa840bf011852db25266c5519e694687)**  
Traversing through menu items in user-defined callback to create wizard-like experience (when focus jumps to the next menu item when previous is saved). Using rotary encoder as an input source. "GEM - Callback Wizard" version of this example (using U8g2 version of GEM) available on [Wokwi](https://wokwi.com/projects/419142050690399233).

* **[test_80_gem-agfx_sh1106_callback-wizard.ino](https://gist.github.com/Spirik/05081aa4de7f0a47c9f511f13c50829c)**  
Adafruit GFX version of the privious example.

* **[test_84_gem-u8g2_sh1106_eeprom-example.ino](https://gist.github.com/Spirik/31e3d32076658470290e5317e2eed859)**  
Modification of the [Encoder](https://github.com/Spirik/GEM/wiki/Example-05%3A-Encoder) example with EEPROM used to store variables. "GEM - Using EEPROM" version of this example (using U8g2 version of GEM) is available on [Wokwi](https://wokwi.com/projects/425151134380135425). Please, be aware that EEPROM has limited amount of write cycles, so consider another storage options for the applications that require intesive writes.

* **[test_86_gem-u8g2_sh1106_onValueChange-callback.ino](https://gist.github.com/Spirik/9abc3e0347fbf45cc659b388458f2324)**  
Getting intermediate values of the variable while in edit mode (imitation of hypothetical onValueChange() callback). Using rotary encoder as an input source. "GEM - onValueChange action" version of this example (using U8g2 version of GEM) available on [Wokwi](https://wokwi.com/projects/425681713719325697).

* **[test_85_gem-agfx_sh1106_onValueChange-callback.ino](https://gist.github.com/Spirik/c6a6f318a5cbf311bb212d3e558798aa)**  
Adafruit GFX version of the privious example.

* **[test_91_gem-u8g2_sh1106_previewCallback_leds.ino](https://gist.github.com/Spirik/f1475d1a86c4bd6ba6a495c4fcacd8bc)**  
Using preview callbacks (available since GEM ver. 1.7.0) to light up some LEDs. "GEM - Preview Callbacks with LEDs!" version of this example (using U8g2 version of GEM) available on [Wokwi](https://wokwi.com/projects/446631371931402241).

* **[test_92_gem-agfx_sh1106_previewCallback_leds.ino](https://gist.github.com/Spirik/45605870b28c5b0bcacdf9b82f8cc536)**  
Adafruit GFX version of the privious example.

* **[test_98_gem-u8g2_sh1106_custom-sprites.ino](https://gist.github.com/Spirik/1bab5ef9eeb1ffad3e1594e44936464c) + [sprites-u8g2-custom.h](https://gist.github.com/Spirik/64b416ace162f81e2c399fcf780a8d95)**  
Using set of custom icons and user-defined callback to override icon of a specific button (available since GEM ver. 1.8.0). "GEM - Custom Icons" version of this example (using U8g2 version of GEM) available on [Wokwi](https://wokwi.com/projects/464259857527523329).

* **[test_99_gem-agfx_sh1106_custom-sprites.ino](https://gist.github.com/Spirik/05d7b9b5f1dd32cf499f7f44106710de) + [sprites-adafruit-gfx-custom.h](https://gist.github.com/Spirik/2cc7e53903497bb1379d4ba7f9eff5d3)**  
Adafruit GFX version of the privious example.

* **[test_105_gem-u8g2_sh1106_language.ino](https://gist.github.com/Spirik/5dc51d179a0eb98cb53db19fbc0e3e10)**  
Example of UI localization using `GEMSelect::setOptions()` method (available since GEM ver. 1.8.1). Slightly modified "GEM - Localization" version of this example (using U8g2 version of GEM) available on [Wokwi](https://wokwi.com/projects/474307667307242497).
