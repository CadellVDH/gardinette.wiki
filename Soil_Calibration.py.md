# Soil_Calibration.py

The Soil_calibration.py script allows a user connected to the terminal to calibrate the soil moisture sensor. This is entirely optional. It works by prompting the user to place the soil moisture sensor into several containers of soil with known moisture content. The script generates a csv calibration table and performs a linear regression to determine the calibration constants. It then writes those calibration constants to the Pinout.ini file. 

## Default Calibration Table

* Moisture Percent,ADC Reading
* 20, 15430
* 25, 13367
* 30, 11389
* 35, 10132
* 40, 9235
* 45, 8370
* 50, 8115
* 55, 7543
* 60, 7430