# rpi camera set up for weather station
To set up a weather station camera, you should prepare:
  1. Pi Zero W camera kit (camera module + Pi Zero W + ribbon cable + SD-card)
  2. One 3D-printed camera housing;
  3. One cable (3m-5m);
  4. Gadgets for soldering (pin headers + wires with header + heat shrink)

The main components of the camera are shown as follows:
![main components of the camera](https://user-images.githubusercontent.com/52191275/108472369-618c0200-72d8-11eb-8500-fba6c8a3b6b5.PNG)

## Soldering 
### Solder pin headers to Pi Zero W
![sensors' wiring sketch](https://user-images.githubusercontent.com/52191275/108473656-08bd6900-72da-11eb-837c-dfc60c304c83.PNG)

### Solder wires to cable
![sensors' connecntion to datalogger v3](https://user-images.githubusercontent.com/52191275/108473648-04914b80-72da-11eb-8d33-09143153a16a.PNG)

## Assemble all components
![sensors' connecntion to datalogger v3](https://user-images.githubusercontent.com/52191275/108473866-50dc8b80-72da-11eb-881b-c02e3712801b.PNG)

## Code
### Crontab
		@reboot home/pi/pyduino/bash/camera_weather_station.sh

### camera_weather_station.sh
		#!/bin/bash
		sleep 120  #need enough time for pi to reboot and load modules required by camera, and connect to wifi
		cd /home/pi/photo_weather_station/
		FILENAME=$(date +"%Y-%m-%d_%H%M")_field_camera.jpg
		raspistill -vf --thumb none --quality 13 -o $FILENAME
		sleep 5
		scp /home/pi/photo_weather_station/$DATE <user>@mango.eait.uq.edu.au:/storage/www/dropbox.eait.uq.edu.au/<user>/Bribie/
		sleep 5
		scp /home/pi/photo_weather_station/$DATE <user>@mango.eait.uq.edu.au:/home/users/<user>/Bribie/photo/
		sleep 5

### raspistill flags
* --vflip, -vf  : Flip image vertically (if camera installed right side up, image viewed as POV)
* --hflip, -hf  : Flip image horizontally (if camera is installed upside down)
* --thumb, -th  : Set thumbnail parameters (x:y:quality) or none.
* --quality, -q	: Set jpeg quality <0 to 100>. Quality is logarithmic. `-q 13` is approximately 80% jpeg quality.\
![raspistill image quality relationship](https://github.com/hydrogeologger/pyduino/assets/76499600/88529d54-9453-43d7-94c0-cb3ad864a8ba)\
![raspistill image filesize](https://github.com/hydrogeologger/pyduino/assets/76499600/f96438ce-4e60-406d-8758-521b36e20553)\
[https://forums.raspberrypi.com/viewtopic.php?t=73174#p526713](https://forums.raspberrypi.com/viewtopic.php?t=73174#p526713)\
[https://forums.raspberrypi.com/viewtopic.php?t=73174#p1727499](https://forums.raspberrypi.com/viewtopic.php?t=73174#p1727499)


### RPI ZERO CAMERA VIA PIN 8 - TEST OK
		try:
			ard.write("power_switch,8,power_switch_status,1,debug,1")
			print(time.strftime("%Y-%m-%d %H:%M:%S", time.localtime()))
			print("Switch on. Taking photo ...... ")

			time.sleep(180) #must be long enough to update images via 3G or 4G connection.

			ard.write("power_switch,8,power_switch_status,0,debug,1")
			print("Switch Off. See you next loop ......")

		except Exception as error:
			if SCREEN_DISPLAY:print('Taking photo failed')
			print(type(error))
			print(error)



## Converting existing large size photos to a reduced size
Below is the commands to convert the existing large jpg files in a folder to reduced sizes.
### convert_to_small photos.sh
        mkdir converted
        for file in *.jpg; do 
           echo $file
           convert -resize 30% $file ${file}_resized.jpg;
           mv ${file}_resized.jpg converted/; 
        done

