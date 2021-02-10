# Datalogger Serial Commands & Arguments

## Serial Communication Check "handshake"
Test if serial communication is setup correctly
```
abc
```

## Analog Sensors
Command to obtain readings from analog sensors

`analog,<analog pin>`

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
**Search I2C Multiplexer**
```
9548_search
```
**Sensor Reading**
`9548,<i2c sensor type>`

***Acceptable Types:***
- 5803
- 58031
- sht31
- si1145

***Arguments:***
 - **power:** *Power switch number, -1 or omit if not switching*
 - **points:** *Number of readings to be stored, default if omitted*
 - **dummies:** *Number of readings to be discarded prior to taking actual readings, default if omitted*
 - **interval_mm:**  *Time in milliseconds between readings, default if omitted*
 - **debug:** *1, show debug. 0 or omit, do not show debug info.*

Example:
```
9548,sht31,power,-1,points,5,dummies,3,interval_mm,10,debug,1
9548,sht31,points,5,dummies,3,interval_mm,10,debug,1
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