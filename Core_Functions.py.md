# Core_Functions 
This module contains essential classes which are used in the [Main.py](https://github.com/CadellVDH/gardinette/wiki/Main.py#mainpy) script, or which are necessary for target value storage and retrieval. All classes used in [Main.py](https://github.com/CadellVDH/gardinette/wiki/Main.py#mainpy) inherit from threading.Thread and are used to initialize and run threads. 

## actuatorControl(threading.Thread)

This class monitors the most recent sensor data and controls timing of the actuators. The fan timing is determined based off temperature and humidity; the pump timing is based off the soil-moisture sensor and the float sensor, and the light timing is simply based off user choice. 

### __init__(self, pi, PUMP, LIGHT, FAN_ONE, FAN_TWO) 

stores instance specific pin numbers, as well as the instances of `pigpio.pi()` and `target()` 

**Arguments:** 
* pi - instance of pigpio.pi(), to communicate with GPIO pins 
* PUMP - pump in number
* LIGHT - light pin number
* FAN_ONE - exhaust fan pin number
* FAN_TWO - intake fan pin number

**Returns:** None

### endTime(self, start, hours) 

determines end time given a start time and length in hours

**Arguments:** 
* start - start time formatted as `HH:MM`
* hours - number of hours, rounded to whole minutes

**Returns:** string - `HH:MM` formatted end time

### run(self)

controls all actuators on a loop, based on values in the Target.ini file and sensor data

**Arguments:** None

**Returns:** None

## dataCollect(threading.Thread)

This class collects sensor data and updates `global_vars.current_temperature`, `global_vars.current_humidity`, `global_vars.current_soil`, and `global_vars.current_float` based on actual sensor values. It also logs the values to a csv as well as if pump or lighting events occured.

This class inherits from threading.Thread.

### __init__(self, TEMP, FLOAT)

initializes DHT22 sensor and gets starting values for `global_vars.current_temperature`, `global_vars.current_humidity`, `global_vars.current_soil`, and `global_vars.current_float` based on actual sensor values 

**Arguments:**
* TEMP - pin number for the temperature sensor
* FLOAT - pin number for the float sensor 

**Returns:** None

### run(self)

runs the thread which updates sensor data and logs it every 5 minutes to a csv file, along with pump and lighting events

**Arguments:** None

**Returns:** None

## dataGlance(threading.Thread) 

This class periodically checks and displays temperature, humidity, and soil-moisture on the OLED display at 10 second intervals, and does so in it's own thread. The thread can be killed by setting `global_vars.data_glance_exit_flag` to `True`.

This class inherits from threading.Thread. 

### __init__(self)

initializes OLED display based on i2c address in Pinout.ini

**Arguments:** None

**Returns:** None 

### run(self)

starts running a loop to continuously display data on the OLED 

**Arguments:** None

**Returns:** None 

## target

This class creates and accesses the Target.ini file. The Target.ini file stores target values for each controllable environmental variable. Simultaneous attempts to access the Target.ini file will result in a `No such Section` exception, but will not generally cause adverse effect if the exceptions are handled.

### __init__(self)

This function checks if the Target.ini file already exists and creates it using some default values if it doesn't. 

**Arguments:** None

**Returns:** None

### getTarget(self, param, parent=None)

This function obtains the corresponding target value for the parameter from the Target.ini file.

**Arguments:** 
* param - parameter to search Target.ini for
* (optional) parent - section title to search, only used for "Light" currently

**Returns:**
* String - contains the target value for the parameter at the time of access
* None - nothing if no section or search otherwise fails

### setTarget(self, param, parent=None)

This function updates the Target.ini file with new target values. 

**Arguments:** 
* param - parameter to search Target.ini for
* (optional) parent - section title to search, only used for "Light" currently

**Returns:**
* String - 'Failed' if the function failed to write to Target.ini
* None - nothing if function succeeded               


## targetAdjust(threading.Thread)

This class calls the `target_select()` function in it's own thread, and updates the Target.ini file based on the result.

### __init__(self)

creates the needed instance of `target()` object

**Arguments:** None

**Returns:** None

### run(self)

starts the thread and calls the `target_select()` function, then updates Target.ini file based on result 

**Arguments:** None

**Returns:** None