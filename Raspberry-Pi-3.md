# Setup
### Operating System install:
Latest version of Rasbian OS from https://www.raspberrypi.org/downloads/raspbian/ \
Currently using:  Raspbian Stretch with desktop and recommended software \
 \
Use Balena Etcher to flash the image to an SD card https://www.balena.io/etcher/

### Touchscreen settings:
Open terminal and navigate to the boot folder (cd .. all the way, cd boot)\
`sudo nano config.txt`

#### In the file:
uncomment framebuffer and change values to width 800 and height 480\
Set hdmi_force_hotplug = 1\
Set hdmi_group = 2, hdmi_mode = 87\
Add hdmi_cvt 800 480 60 6 0 0 0


### ODrive:
Currently not needed as the Teensy microcontrollers will communicate with the odrive. \
Otherwise: \
`sudo apt-get update` \
`pip3 install monotonic` \
`pip3 install odrive `

# Powering the Pi
The Raspberry Pi is powered with a micro-USB cable.  If the Pi is plugged in but is turned off, the only way to turn on the Pi is to power cycle it. \
 \
### Shutdown Procedure
Open terminal: \
`sudo shutdown now` \

or to reboot: \
`sudo reboot`

# Dev Environment:
## Github:
### Setup
Follow the reference linked below. \
https://projects.raspberrypi.org/en/projects/getting-started-with-git/

If there is no connection on the raspberry pi to the github server run the following in terminal:\
`sudo ip route add default via 192.168.1.xxx` \
// using the result from windows’ ipconfig : default gateway

Github repository at https://github.com/carbon-video-systems/LX-1-pi \
Navigate to the desired file path and run the following in terminal: \
`git clone https://github.com/carbon-video-systems/LX-1-pi.git`

### Using Git
Open terminal:
`lx1`

If fatal: unable to access, no route to host:\
`sudo ip route add default via 192.168.1.xxx` \
where xxx is filled using the result from windows > cmd > ipconfig == default gateway. \
And then continue with your push


## IDE:
Currently using Rasbian’s built in Thonny IDE to run python scripts.

## Text editor:
VS Code on RP3

To install: \
`sudo -s` \
`. <( wget -O - https://code.headmelted.com/installers/apt.sh )` 

OR: \
`wget https://packagecloud.io/headmelted/codebuilds/gpgkey -O - | sudo apt-key add -` \
`curl -L https://code.headmelted.com/installers/apt.sh | sudo bash `

If the code editor does not work (black screen of nothing):\
` sudo apt-get install code-oss=1.29.0-1539702286` \
`sudo apt-mark hold code-oss `


