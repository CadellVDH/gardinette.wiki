# helpers.py

The helpers.py modules contains necessary data structures for the Core_Functions.py module and the main script. It also contains many abstractions for interacting with sensors and the OLED display. 

## menu_tree

This class creates a data structure to store menu option.

### __init__(self, option)

creates root node for menu tree

### add_child(self, child)

adds a child node to parent

**Arguments:** child - child node to add

**Returns: None

## oled_utility

This class initializes and writes to the OLED display.

### __init__(self, width, height, address)

initializes OLED library i2c instance 

**Arguments:**
* width - OLED width in pixels
* height - OLED height in pixels
* address - OLED i2c address

**Returns:** None

### write_center(self, message, font_size=10, title="")

writes a message to the center of the OLED display 

**Arguments:**
* message - message to write to OLED
* font_size - text size, defaults to `10`
* title - message to write to top of screen, defaults to nothing

**Returns:** None

### write(self, message, x_pos, y_pos, font_size=10, clear=True)

writes a message at any location on screen

**Arguments:**
* message - message to write to OLED
* x_pos - x position on OLED
* y_pos - y position on OLED
* font_size - text size, defaults to `10`
* clear - clears screen before write if `True`, otherwise does not, defaults to `True`

## pinout

This class creates the Pinout.ini file if it doesn't exist and accesses the Pinout.ini file. This is done to accommodate alternate carrier boards with different pinouts and additionally sensor and actuators.

### __init__(self)

creates the default Pinout.ini file if it doesn't exist 

**Arguments:** None 

**Returns:** None

### getPin(self, pin)

accesses Pinout.ini file to get pin number for peripherals based on name

**Arguments:** pin - peripheral to get pin number for

**Returns:** int - pin number for the peripheral

### getAddr(self, device)

access Pinout.ini file to get i2c address for i2c peripheral devices

**Arguments:** device - string with i2c device name

**Returns:** string - i2c address for the device

## Helper Functions

### menu

determines which target parameter the user wants to select

**Arguments:** None

**Returns:**
* menu_tree object - node which the user selected
* None - if user selected no node