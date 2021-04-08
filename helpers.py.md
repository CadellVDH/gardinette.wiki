# helpers.py

The helpers.py modules contains necessary data structures for the Core_Functions.py module and the main script. It also contains many abstractions for interacting with sensors and the OLED display. 

## menu_tree

This class creates a data structure to store menu option.

### __init__(self, option)

creates root node for menu tree

### add_child(self, child)

adds a child node to parent

**Arguments:** child - [menu_tree()](https://github.com/CadellVDH/gardinette/wiki/helpers.py#menu_tree) object, child node to add

**Returns: None

## oled_utility

This class initializes and writes to the OLED display.

### __init__(self, width, height, address)

initializes OLED library i2c instance 

**Arguments:**
* width - int, OLED width in pixels
* height - int, OLED height in pixels
* address - 10-bit int, OLED i2c address

**Returns:** None

### write_center(self, message, font_size=10, title="")

writes a message to the center of the OLED display 

**Arguments:**
* message - string, message to write to OLED
* font_size - int, text size, defaults to `10`
* title - string, message to write to top of screen, defaults to nothing

**Returns:** None

### write(self, message, x_pos, y_pos, font_size=10, clear=True)

writes a message at any location on screen

**Arguments:**
* message - string, message to write to OLED
* x_pos - int, x position on OLED
* y_pos - int, y position on OLED
* font_size - int, text size, defaults to `10`
* clear - bool, clears screen before write if `True`, otherwise does not, defaults to `True`

## pinout

This class creates the Pinout.ini file if it doesn't exist and accesses the Pinout.ini file. This is done to accommodate alternate carrier boards with different pinouts and additionally sensor and actuators.

### __init__(self)

creates the default Pinout.ini file if it doesn't exist 

**Arguments:** None 

**Returns:** None

### getPin(self, pin)

accesses Pinout.ini file to get pin number for peripherals based on name

**Arguments:** pin - int, peripheral to get pin number for

**Returns:** int - pin number for the peripheral

### getAddr(self, device)

access Pinout.ini file to get i2c address for i2c peripheral devices

**Arguments:** device - string, i2c device name

**Returns:** string - i2c address for the device

## Helper Functions

### adc_read(retry=1)

gets a sampled reading of the ADC

**Arguments:** retry - int, number of samples per reading, defaults to 1

**Returns:** int - raw ADC reading

### config_write(section, name, value)

writes to the Pinout.ini file

**Arguments:**
* section - string, section name
* name - string, name of value to be changed
* value - string, value to change to 

**Returns:** None

### easy_input(prompt)

easily prompt users for yes or no questions

**Arguments:** prompt - string, question to ask user

**Returns:** bool - `True` if user selected yes or `False` if the user selected no

### getFloat(pi, FLOAT)

gets float sensor status

**Arguments:** 
* pi - instance of pigpio.pi() object
* FLOAT - int, float sensor pin number

**Returns:** bool - `True` if floating, `False` otherwise

### getSoilMoisture()

gets the current soil moisture by calling [adc_read()](https://github.com/CadellVDH/gardinette/wiki/helpers.py/_edit#adc_readretry1) and using the regression variables in the Pinout.ini file

**Arguments:** None

**Returns:** int - soil moisture value between 20% and 80%

### getTempHumidity(DHT_SENSOR, samples=2)

obtains the current temperature and humidity 

**Arguments:** 
* DHT_SENSOR - pigpiodht DHT22 object
* samples - int, number of valid samples needed for a reading

**Returns:**
* float - temperature value
* float - humidity value

### menu()

determines which target parameter the user wants to select

**Arguments:** None

**Returns:**
* [menu_tree()](https://github.com/CadellVDH/gardinette/wiki/helpers.py#menu_tree) object - node which the user selected
* None - if user selected no node

### param_adjust(choice_list, unit="")

allows user to select from the choice list

**Arguments:** 
* choice_list - list, contains all choices user can choose from
* unit - string, unit for choice type (ex: F, C, hours, etc)

**Returns:**
* int - chosen value
* None - if user selected no value

### target_select()

allows user to adjust box target values by calling [menu()](https://github.com/CadellVDH/gardinette/wiki/helpers.py/_edit#menu) and [param_adjust()](https://github.com/CadellVDH/gardinette/wiki/helpers.py/_edit#param_adjustchoice_list-unit)

**Arguments:** None

**Returns:**
* int - target value
* [menu_tree()](https://github.com/CadellVDH/gardinette/wiki/helpers.py/_edit#menu_tree) object - node selected by user
* None - if user selected no value or parameter 