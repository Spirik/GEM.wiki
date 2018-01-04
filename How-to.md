The following is a small cheatsheet on how to do common tasks when creating a menu.

## Create menu object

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
```

## Init and draw menu to the screen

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

## Create menu page

Create menu page labeled "Main Menu":

```cpp
GEMPage menuPageMain("Main Menu");
```

Add menu page to menu and set it as current (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menu.setMenuPageCurrent(menuPageMain);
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

## Create `boolean` menu item

Define `boolean` variable:

```cpp
boolean flag = false;
```

Create menu item linked to `flag` variable and labeled "Bored?":

```cpp
GEMItem menuItemFlag("Bored?", flag);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemFlag);
```

## Create `char[17]` (a.k.a. `char[GEM_STR_LEN]`) menu item

`GEM_STR_LEN` (equals 17) is the only length of the editable `char` string currently supported by GEM. Using length different from `GEM_STR_LEN` may cause overflows and unpredicted behaviour. Define `char[17]` or `char[GEM_STR_LEN]` variable:

```cpp
char myName[GEM_STR_LEN] = "Jack Daniels"
```

Create menu item linked to `myName` variable and labeled "Name":

```cpp
GEMItem menuItemName("Name", myName);
```

Add menu item to existing menu page (generally in `setup()` function of the sketch, before `menu.drawMenu()` is called):

```cpp
menuPageMain.addMenuItem(menuItemName);
```