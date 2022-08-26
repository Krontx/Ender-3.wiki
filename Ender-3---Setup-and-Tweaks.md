# Full Guide

## Hardware

* Ender 3
* SKR Mini E3 V2
* Raspberry Pi 4 Model B
* Adafruit 3.5" Resistive Screen


## 1. Installing Octoprint

a. Download **Raspberry Pi Imager** from https://www.raspberrypi.com/software/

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


## 1. Connect to your Raspberry PI using SSH

a. Download PUTTY from: https://www.putty.org/  or https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

