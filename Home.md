Welcome to the Home-Automation wiki!

# **Objective:**
To create a Home Automation System based on the Fibaro Home Center 2 

## **Key requirements:**
Alarm System
Heating control - Multi-zoned
Automated Lighting in key areas

# Alarm System
The Alarm system has the following components:
* Alarm Panel - Part of the HC2 suite
* Zapato RFID Keypad and fobs
* Fortrezz [SSA Indoor Strobe Alarm](http://www.fortrezz.com/siren-alarms) 

### [Code](https://github.com/Buster1959/Home-Automation/blob/master/keypad%20door%20entry%20alarm.lua)
# Heating System
This is probably the biggest challenge.
Requirements:
* Each room independently controlled - MultiZoned
* Ability to Set heating by time of day
1. Day
2. Evening
3. Night
4. Morning
* Ability for anyone to change the local temperature setpoint, but this is overwritten by main program at the next interval
* Multiple modes - Home, Away, Vacation
* Ability to mark a room unoccupied 

My current heating system has the following components:
* HC2 with heating panel
* Thermostatic Radiator Valves = Danfoss LC-13 (Tried Stella but Fibaro would not talk to them)
* Boiler Controller = Secure SSR303
* Lounge Thermostat = Secure SRT321
* Other rooms = Aeon MultiSensor 6
* Virtual Thermostat PID

#Bathroom Light & Fan
## Objective  
Turn on the bathroom light when motion is detected and off if no motion is detected for 120s or more.
Turn on the bathroom fan with the light and off at the same time unless the humidity in the bathroom is greater than 5% above what is was before the fan was triggered on. My bathroom has no window so this is to keep the fan on until it falls to less than 5% of starting humidity. 

## Components:
* AEON Multisensor 6
* Fibaro Dual Relay

### [Code](https://github.com/Buster1959/Home-Automation/blob/master/bathroomLight%20and%20Fan.lua) 