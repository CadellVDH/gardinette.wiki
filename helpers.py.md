# helpers.py

The helpers.py modules contains necessary data structures for the Core_Functions.py module and the main script. It also contains many abstractions for interacting with sensors and the OLED display. 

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
