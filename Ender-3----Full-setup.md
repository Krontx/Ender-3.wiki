# Complete Guide

## Hardware

* Ender 3
* SKR Mini E3 V2
* ANTCLABS BLTouch
* Raspberry Pi 4 Model B
* Adafruit 3.5" Resistive Screen


## 1. Installing Octoprint

a. Download **Raspberry Pi Imager** from [here](https://www.raspberrypi.com/software/)

![image](https://user-images.githubusercontent.com/73203110/186883084-abfa3373-e993-4342-971b-5c4db6bad111.png)


b. Install and Open the Pi imager

![image](https://user-images.githubusercontent.com/73203110/186883413-7369d07c-f0c9-4b36-b28f-d6b03a533878.png)

c. Choose OS > Other Specific-Purpose OS> 3D Printing > OctoPi

![image](https://user-images.githubusercontent.com/73203110/186883848-598f62f9-143f-4aef-b032-37073b00f852.png)

c. Clic gear icon > Checkmark and fill options > Choose Wireless country > Clic on Save

Checkmark options to enable:

* Enable SSH
* Set username and password
* Configure Wireless LAN

![image](https://user-images.githubusercontent.com/73203110/186884964-75e8630f-81ae-4489-84a4-84e7f6c0968f.png)

d. Once the wizard is over with the process of Downloading > Verifying > Writing > Verifying

* Insert Memory Card in Raspberry Pi
* Wait until ACT green LED stops blinking on your device
* Open http://octopi.local/ or use a Network Scannner app to find the IP the router has given to you Raspberry PI 
* Make sure both the PC and the Raspberry PI are connected to the same router in a Multi-Router WLAN

e. Complete the setup Wizard for OctoPI, your installation is up and running


## 2. Connect to your Raspberry PI using SSH

a. Download and install PUTTY from: [Official](https://www.putty.org/)  or [Direct link](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
b. Connect to the raspberry Pi using its IP 
c. SSH Default credendials are: 
* username: pi
* password: raspberry

d. If still need additional help go to : [here](https://howchoo.com/g/mgi3mdnlnjq/how-to-log-in-to-a-raspberry-pi-via-ssh)

## 3. Installing Octodash

a. Make sure your Raspberry Pi is up to date, run the following commands on the SSH Terminal
> sudo apt update

> sudo apt full-upgrade

b. Make sure your Octoprint is up to date, navigate to your settings window visiting: http://octopi.local/ 

c. Go to the official website: [Here](https://unchartedbull.github.io/OctoDash/index.html)

d. Run the installation script: bash <(wget -qO- https://github.com/UnchartedBull/OctoDash/raw/main/scripts/install.sh) 

e. If for some reason the installation script does not start perform a manual installation: 
https://github.com/UnchartedBull/OctoDash/wiki/Installation#manual-installation

f. During the setup you may get and prompt indicating that ? Please specify OctoPrints full virtualenv path manually (no trailing slash) 
it should be either: 
> /home

> /home/octoprint/OctoPrint/venv

g. If there are any issues visit the official troubleshooting page: https://github.com/UnchartedBull/OctoDash/wiki/Troubleshooting

## 4. Installing GPIO Screen on your raspberry PI: Adafruit PiTFT 3.5" Resistive touchscreen

a. Navigate to the official resources:
> https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/touchscreen-install-and-calibrate

> https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/easy-install-2

b. If installing Raspberry Pi upside down and using 270 instead of 90 for landscape rotation, the screen input will have the axis reversed.
Therefore install lightdm > Install Adafruit screen > Remove lightdm:

**Installing LigthDM**
> sudo apt update

> sudo apt install lightdm 

**Installing Screen: Interactive installation**
> sudo python3 adafruit-pitft.py

* On the prompt: Would you like the console to appear on the PiTFT display? Indicate No(n)

![image](https://user-images.githubusercontent.com/73203110/186895282-f4c138df-099d-45bf-9fb8-e4f07b36fa7c.png)


* On the prompt: Would you like the HDMI display to mirror to the PiTFT display? Indicate Yes(y)

![image](https://user-images.githubusercontent.com/73203110/186895479-1369a810-d994-4d7f-9e40-adc054bacaf7.png)

> sudo apt remove lightdm 

* Finally reboot your Pi, it all should be working otherwise check [Issues](https://github.com/UnchartedBull/OctoDash/issues/1029)

> Sudo reboot 

c. If the screen is laggy you might need to overclock your raspberry pi and update its screen refresh rate

> sudo nano /boot/config.txt

> Scroll down to the section "#uncomment to overclock the arm. 700MHZ is the default" and uncomment the second line "arm_freq=800"

> Scroll down to the section # --- added by adafruit-pitft-helper -

> Switch the speed to 60000000 and fps to 60: dtoverlay=pitft35-resistive,rotate=90,speed=60000000,fps=60 

d. Octodash should be up and running, complete the setup wizard to connect it to OctoPrint, you can simplify the process by requesting the API key and approving it on http://octopi.local/ 

![image](https://user-images.githubusercontent.com/73203110/186899211-446dc55a-8666-4e23-b592-382c513d44fa.png)

e. By default Octodash will enter sleep mode if Octoprint is not setup properly, therefore perform the following fixes:

* On Octoprint enable  **Save connection settings** and **Auto-connect on server startup**.

![image](https://user-images.githubusercontent.com/73203110/186899592-fb9a5264-c028-491b-940d-755179d4b16b.png)

* On Octoprint settings enable Allow Cross Origin Resource Sharing (CORS)

![image](https://user-images.githubusercontent.com/73203110/186900018-8ca23bf0-1acf-4043-b9a5-c277e06cb1c5.png)

## 5. Setting up Octoprint

a. Install popular plugins

* Bed visualizer
* Octolapse
* BLTouch Plugin
* Cura Thumbnails
* Filament Manager

b. Add Gcode for Be Visualizer to work, find it [here](https://github.com/jneilliii/OctoPrint-BedLevelVisualizer/blob/master/wiki/gcode-examples.md)

I removed the beep indication at the start and finish of the bed levelling and prefer not to save to EEPROM but to remesh on every print.
> M140 S60 ; starting by heating the bed for nominal mesh accuracy

> M117 Homing all axes ; send message to printer display

> G28      ; home all axes

> M420 S0  ; Turning off bed leveling while probing, if firmware is set ; to restore after G28

> M117 Heating the bed ; send message to printer display

> M190 S60 ; waiting until the bed is fully warmed up

> M117 Creating the bed mesh levels ; send message to printer display

> M155 S30 ; reduce temperature reporting rate to reduce output pollution

> @BEDLEVELVISUALIZER	; tell the plugin to watch for reported mesh

> G29 T	   ; run bilinear probing

> M155 S3  ; reset temperature reporting

> M117 Bed mesh levels completed ; send message to printer display
