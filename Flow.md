# About
The flow plug-in allows SIP to track data sent from a hall flow sensor attached to the main water line.  The plugin:

* Populates a downloadable log of water usage
* Displays real-time flow rate and water usage in the SIP UI footer
* Integrates with the email and SMS Twilio plugins to send flow error information when water is flowing when all stations are off or when flow rate differs substantially from prior averages.

# Requirements
## Hardware
The use of the flow plugin requires additional hardware:

* Hall flow sensor
* Controller to monitor hall sensor and report back to SIP man controller, either:

  * Arduino (I've used this from Adafruit, but any should work)
  * ESP32 (I've tested with XIAO ESP32C3 from Seeed Studio)

## Software
The following software is required:

* Flow Plugin
* Depending on flow controller:
  * If using Arduino: I2C installed on Pi, Arduino code can be found here.
  * If using ESP32:  UART must be installed on Pi.  ESP32 code can be found here.


## Hardware Installation/Wiring
***Arduino:***

<img width="908" height="479" alt="image" src="https://github.com/user-attachments/assets/d26baeca-d3a5-47c8-bb70-40f5dc5143f8" />



***ESP32***
Wiring diagram for XIAO ESP32C3.  If using a different ESP32 package, pins may be different.
<img width="874" height="430" alt="image" src="https://github.com/user-attachments/assets/c5b1a7f3-c6e0-42a5-a384-fe0180c96048" />





