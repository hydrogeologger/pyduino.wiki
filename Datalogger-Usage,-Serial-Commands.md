# Datalogger Serial Commands & Arguments

## NOTE
1. Onboard humidity and temperature sensor, DHT22 is attached to `analog 0` do not connect analog sensor to the port if onboard DHT22 is installed
2. Vsense: used for detecting battery voltage for offgrid deployment, attached to `analog 15` and `power switch 9`, do not use analog 15 or power 9 if vsense is implemented
	* Please make sure both vsense jumper/shunt are connected

## Serial Communication Check "handshake"
Test if serial communication is setup correctly
```
abc
```

## Analog Sensors
Command to obtain readings from analog sensors

`analog,<analog pin>`

***Analog Ports:*** 0 - 15

- 0: *Do not use if onboard DHT22 is installed*
- 15: *Used in conjunction with vsense, do not use if vsense is employed*

***Arguments:***
 - **power:** *Power switch number*
 - **points:** *Number of readings to be stored*
 - **dummies:** *Number of readings to be discarded prior to taking actual readings*
 - **interval_mm:**  *Time in milliseconds between readings*
 - **debug:** *1, show debug. 0, do not show debug info.*

Example:
```
analog,1,power,22,points,5,dummies,3,interval_mm,10,debug,1
```

## DHT22 Temperature and Humidity

`dht22,<Data Pin>`

***Arguments:***
 - **power:** *Power switch number*
 - **points:** *Number of readings to be stored, default if omitted*
 - **dummies:** *Number of readings to be discarded prior to taking actual readings, default if omitted*
 - **interval_mm:**  *Time in milliseconds between readings, default if omitted*
 - **debug:** *1, show debug. 0 or omit, do not show debug info.*

Example:
```
Onboard
dht22,54,power,2,points,5,dummies,3,interval_mm,1000,debug,1
```


## I2C Sensors
**Scan I2C Multiplexer**
List i2c devices installed via multiplexer
```
9548_search
```
**Sensor Reading**

`9548,<i2c channel>,type,<i2c sensor type>`

***Acceptable Types:***
- 5803
- 58031
- sht31: humidity,temp
- si1145: uv

***Arguments:***
 - **power:** *Power switch number, -1 or omit if not switching*
 - **points:** *Number of readings to be stored, default if omitted*
 - **dummies:** *Number of readings to be discarded prior to taking actual readings, default if omitted*
 - **interval_mm:**  *Time in milliseconds between readings, default if omitted*
 - **debug:** *1, show debug. 0 or omit, do not show debug info.*

Example:
```
9548,0,type,sht31,power,-1,points,5,dummies,3,interval_mm,10,debug,1
9548,0,type,sht31,points,5,dummies,3,interval_mm,10,debug,1
9548,0,type,si1145,debug,1
```

## SDI-12 Sensors
`sdi-12,<sdi12 data pin>`

***Data Pins:***
50, 51, 52, 53

***Arguments:***
 - **power:** *Power switch number, -1 or omit if not switching*
 - **power_off:** *1, Default turns off power switch when done, 0, leave switch on when done*
 - **default_cmd:** *"change", "read"*
	 - ***read:*** *Obtain sensor reading*
	 - ***change:*** *Change sensor address*
 - **custom_cmd:** *Non-Standard SDI-12 commands*
 - **debug:** *1, show debug. 0 or omit, do not show debug info.*

Example:
```
Take reading, no power switch used
sdi-12,50,default_cmd,read,debug,1
sdi-12,50,power,-1,default_cmd,read,debug,1

Take reading, do not power off
sdi-12,50,power,22,power_off,0,default_cmd,read,debug,1

Change address, power off when done
sdi-12,50,power,22,default_cmd,change,7,debug,1
```

## Manual Power Switching
Used to manually toggle power switches

`power_switch,<power switch pin>`

***Switches:***
- 3 - 5: *Digital/PWM only ports*
- 8, 9: *12 volt capable switches, pwm compatible*
	 - 9: Used in conjunction with vsense, do not use if vsense employed
- 10 - 13: *Reverse logic switches, default state is on. pwm compatible*
- 22 - 49: *Standard 5 volt switches*

***Arguments:***
 - **power_switch_status:** *0 - off. 1 - On*

Example:
```
Turn on switch 22
power_switch,22,power_switch_status,1

Reverse logic switches
Turn off switch 10
power_switch,10,power_switch_status,1
```

### Note
Current bug exists for switches 8 to 13 incorrectly operating as PWM switches if using "power_switch" command


## Suction Sensor
### Search Sensor
Find address of suction sensor on data pin

`ds18b20_search,<data pin>`

***Arguments:***
 - **power:** *Power switch number*

***Returns:*** *Rom = <64-bit ROM Code>*

Example:
```
> ds18b20_search,5,power,49
ds18b20_search,5,0ROM = 28 5A 40 A1 A 0 0 5A,  Temperature = 85.00 Celsius, 185.00 Fahrenheit
```

| 8-bit family | 48-bit serial | 8-bit CRC
|--|--|--|
| 28 | 5A 40 A1 A 0 0 | 5A |


### Read Sensor
Command to obtain suction sensor readings, readings is performed in following group/case.
<1x baseline><[otno]x heated><[otno]x unheated>. There for for otno=5, will return (5 * 2) + 1 = 11 values.

`fred,<address>`
or
`fred9,<address>`

***Address:***
Address is comprised of first 3 bytes (24-bit) ROM 48-bit serial and 8-bit CRC, see above.

`<24-bit address><8-bit CRC>`

Example:
| 24-bit Address| ??? |
| -- | -- |
| 5A 40 A1 | A 0 0 |

| 24-bit Address|
| -- |
| 5A |

Address of Device to Send
| 24-bit Address| 8-bit CRC|
| -- | -- |
| 5A 40 A1 | 5A |

`Addr= 5A 40 A1 5A`


***Arguments:***
 - **dgin:** *Digital port number, 3 - 5, 50 - 53*
 - **snpw:** *Power switch number*
 - **htpw:** *Heater power port number*
 - **itv:** *Time in milliseconds between readings*
 - **otno:** *Number of readings when heater is on and off, i.e otno=2, 4 readings total*

Example:
```
fred,5A40A15A,dgin,5,snpw,49,htpw,48,itv,1000,otno,5,debug,0
fred9,5A40A15A,dgin,5,snpw,49,htpw,48,itv,1000,otno,5,debug,0
```
