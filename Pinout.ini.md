# Pinout.ini

The Pinout.ini file stores all pin value - peripheral name pairs, i2c addresses, and soil-moisture sensor calibration constants. This file can be modified from it's default values to move peripherals to other pins, or to add new peripherals on open pins. To modify a pin number, change the value on the right hand side of the `=` sign. To add a new value, add a new line under the appropriate section with the format `[name] = [number]`
