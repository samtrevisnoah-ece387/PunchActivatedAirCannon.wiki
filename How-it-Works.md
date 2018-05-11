**Overall Function** <br/>
  The Punch Activated Air Cannon has a combination of multiple components to achieve the desired effect of "shooting" air when the user punches. A touchscreen is the main component the user interacts with that 

**LIS3DH Accelerometer**
  The LIS3DH Accelerometer is a fairly simple, low power triple-axis accelerometer. It is inexpensive and provides all of the utility required in this project. The accelerometer is implemented with an SPI interface as the I2C pins that would be required are taken up by the touchscreen. The accelerometer can measure the location of itself in the X-Y-Z plane with its location at the start the 0-0-0 point as well the acceleration of the chip. For this project, only the acceleration of the chip was needed to measure whether or not a punch was made. A certain acceleration and deceleration threshold is programmed into the Uno that Accelerometer must measure for the air cannon to activate.

**Solenoid**
  The solenoid utilized in this project is a 12V DC air-tight solenoid that allows a small amount of air through it when a 12V signal is received, otherwise


**L298n Motor Driver**


**TouchScreen**

**Air Tanks and Mount**

**Arduino Uno**