**Overall Function** <br/>
  The Punch Activated Air Cannon has a combination of multiple components to achieve the desired effect of "shooting" air when the user punches. A touchscreen is the main component the user interacts with that acts as a "safety" for the air cannon. Once the "safety" is switched off the accelerometer chip measures the acceleration of the user's arm. If it registers as a punch, then a 12V pulse signal is sent to the solenoid through the motor driver, causing it to briefly open up and allow the air to come through.

**LIS3DH Accelerometer** <br/>
  The LIS3DH Accelerometer is a fairly simple, low power triple-axis accelerometer. It is inexpensive and provides all of the utility required in this project. The accelerometer is implemented with an SPI interface as the I2C pins that would be required are taken up by the touchscreen. The accelerometer can measure the location of itself in the X-Y-Z plane with its location at the start the 0-0-0 point as well the acceleration of the chip. For this project, only the acceleration of the chip was needed to measure whether or not a punch was made. A certain acceleration and deceleration threshold is programmed into the Uno that the accelerometer must measure for the air cannon to activate.

**Solenoid** <br/>
  The solenoid utilized in this project is a 12V DC air-tight solenoid that allows a small amount of air through it when a 12V signal is received, otherwise it remains closed. The 12V signal is received from the L298n motor driver which in turn gets the 12V from the 12V battery powering the system.

**L298n Motor Driver/12V Battery** <br/>
  The L298n and the 12V Battery power the whole enclosed system and control the signal sent to the 12V DC solenoid. The battery connects to the 12V input on the motor driver and a separate GND that the motor driver and solenoid are also wired to. The motor driver has a built in 12V to 5V converter that is utilized to power the Uno and in turn the other components of the system. The motor driver also 4 output pins on the side, designed to be 2 per motor. One pin on each side acts as a HIGH and LOW pin for the motor connected. Since the solenoid only needs a HIGH signal through its positive wire, that wire is connected to OUT 1 on the side of the motor driver. To control the signal sent through OUT 1, one of the Uno's digital pins is connected to INPUT 1 on the motor driver and whenever a HIGH signal is sent to INPUT 1, the solenoid opens.

**TouchScreen** <br/>

**Air Tanks and Mount** <br/>
  The air tanks were created by using two liter bottles. 7/16" holes were drilled into the cap and the bottom of the bottle. We used tire valves to slide into these holes allowing for air to be put in and to be released. A normal tire valve requires a special bump in the middle in order to push the pin on the inside, opening the valve. We left this how it is for the top in order to pressurize the bottle, but removed the core for the bottom valve. This allows air to flow freely through the tube and go to the solenoid. The mount was simply made out of cardboard and duct tape but allowed for all of the components to be attached to the forearm. We used telco strips in order to attach all of the components.

**Arduino Uno** <br/>