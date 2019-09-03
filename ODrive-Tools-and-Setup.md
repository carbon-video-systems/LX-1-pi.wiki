# Setup:
Install ODrive tool on your computer if you are interfacing over USB:
https://docs.odriverobotics.com/#downloading-and-installing-tools

I downloaded and used Anaconda to run the scripts but any python3 tool will work.

### IF USING ASCII COMMANDS (i.e. interfacing over UART from a microcontroller)
Update firmware on ODrive to the latest:\
https://docs.odriverobotics.com/odrivetool.html#device-firmware-update

### Familiarize yourself with the ODrive: 
https://docs.odriverobotics.com/

## Modus Operandi:
https://docs.odriverobotics.com/control

### Trajectory control:
Will be our main method of control.  Command can be sent to change the setpoint, the odrive will handle modulating the movement of the motor to smooth out the trajectory.

### Position control:
Simply moves to a setpoint as quickly as possible within the odrive’s PID parameters

### Circular position control:
The counter rolls over to 0 on every revolution, it will be hard (maybe even impossible) to know our position as the system is geared at a ratio.  0 count on the motor does not translate to 0 count on the moving head.

Velocity control:
	

Current control:

## ODrive Live Plotter:
https://docs.odriverobotics.com/odrivetool.html#liveplotter

Below are some useful commands for plotting ODrive position, velocity, etc.

	start_liveplotter(lambda: [odrv0.axis1.encoder.pos_estimate])
