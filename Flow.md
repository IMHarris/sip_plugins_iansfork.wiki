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
  * If using Arduino: 
    * I2C enabled on Pi (done in raspi-config), Arduino code can be found here.
  * If using ESP32: 
    * UART must be installed on Pi (ESP32 has known issues with I2C.)  ESP32 code can be found here.
    * smbus must be installed on the Pi (sudo apt install python3-smbus)
    * pyserial must be installed on the Pi (sudo apt install python3-serial)

By default, flow.py is set up to work with UART/ESP32.  To change to Arduino/I2C, the code must be updated here:
```
# ========================================
# FLOW SENSOR CONFIGURATION
# ========================================
# Set to True for ESP32C3 (UART), False for Arduino (I2C)
USE_UART_MODE = True

# UART Configuration (for ESP32C3)
UART_PORT = "/dev/ttyAMA0"  # Default UART on Pi. Alternative: "/dev/serial0"
UART_BAUD = 115200

# I2C Configuration (for Arduino)
I2C_CLIENT_ADDR = 0x44
```

## Hardware Installation/Wiring
***Arduino:***

<img width="908" height="479" alt="image" src="https://github.com/user-attachments/assets/d26baeca-d3a5-47c8-bb70-40f5dc5143f8" /><br/>
  

***ESP32:***
  
Wiring diagram for XIAO ESP32C3.  If using a different ESP32 package, pins may be different.
<img width="877" height="430" alt="image" src="https://github.com/user-attachments/assets/e0233fef-091b-41df-8115-fd204b812a2e" />


# Configuration/Calibration
When using Arduino, the I2C address is defaulted to 0x44. If this needs to be changed, it must be changed in both the SIP plugin code and the Arduino C code.

## Ensure the controller is connected
First ensure that the PI can see the flow controller:
  
<img width="570" height="430" alt="image" src="https://github.com/user-attachments/assets/ce2b12ec-ce3d-4180-ae2e-1454011db98f" />

If the plugin and the controller are not connected there is an issue with the Pi I2C setup when using Arduino or the UART installation when using ESP32.
  
  
## Calibrate the sensor
The next step is to calibrate the controller. The sensor sends pulses as water flows. We need to determine how many pulses per unit volume (gallons, liters, etc.) The plugin has a calibration mode to facilitate this measurement. Checking the "Calibration Mode" checkbox will display additional information on the page:
<img width="710" height="401" alt="image" src="https://github.com/user-attachments/assets/965ca9cb-61c8-47cb-a889-8753f7686848" />
  
  
Once selected, the system will ensure there is no flow.  Once the plugin confirms there is no flow it will enable the "Start Calibration" button.
  
You'll need a Container of Known Volume.  Press the "Start Calibration" button and fill your container (obviously from a line that runs through the flow sensor). The UI will show you the pulse count.  I used a 2-gallon container and divided the pulse count by two.  You may want to run this exercise several times and take the average.  Once you determine the number of pulses for the volume you want to measure, enter the count into the "Sensor pulses per volume" and the volume you are measuring (e.g. "gallons" or "liters") in the "Volume measure" box.

If you messed up or you want to run again, press the "Restart Calibration" button and the counter will reset to zero.
<img width="390" height="129" alt="image" src="https://github.com/user-attachments/assets/8221c4a7-c14c-488a-addf-7ba9faa5aa89" />
  
You're calibrated!!







