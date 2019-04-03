Welcome to the two_wheeler wiki!

# Sensor data handling
Acceleration and gyro data will be pulled from MPU6050 to Arduino. The vehicle position is calculated on Arduino using different methods. 

## Method 1
Pure integration from the gyro

## Method 2
Pure raw data from acceleration

# Wiring

## Wiring for GY521

Here is the wiring connection between GY521 and Arduino

GY521 | Arduino

## test
---------------------
Vcc | Vcc 3.3V
GND | GND
SCL | SCL 21
SDA | SDA 20
XCL (not connected)
XDA (not connected)
AD0 (not connected)
INT | PIN2
----------------------