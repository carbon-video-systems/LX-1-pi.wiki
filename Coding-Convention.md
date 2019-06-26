# C/C++
C/C++ is used to develop our microcontroller system.  We are using a Teensy 3.6 and compiling it on Arduino 1.8.9 with the Teensyduino add-on.\
 \
We are using the Linux Kernel Coding Style written by Linus Torvalds with a couple of minor modifications for ease of microcontroller development.  The Linux Kernel Coding Style is linked below. \
 \
https://www.kernel.org/doc/html/v4.10/process/coding-style.html

## Notable Differences or Departures from Linux Kernel Style
### Indentation
#### 4 spaces 
We pay homage to Linus by utilizing the Linux Kernal Coding Style, but believe his excessive use of white space is wildin.  Windows and Macintosh are the platforms on which the majority of this code will be written, and their default indentation is 4 spaces.  Please configure your text editor to insert 4 spaces instead of a tab character.
### Microcontroller RT Environment
Remember that microcontrollers are resource-constrained and that we are running the code on a single core, real time system with no threading.
#### Arduino and Open-Source Libraries
Open-source libraries and Arduino libraries help shorten development times.  All open-source code needs to be both tested thoroughly and properly documented with the appropriate license or credit given.

# Python
Python is used to develop our microcomputer system.  We are using a Raspberry Pi Model 3 B+ and using Python 3.5.3.