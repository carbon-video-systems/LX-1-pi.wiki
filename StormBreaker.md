## Teensy to Pi Communication
### Sending Data
The data sent from the Teensy must be written to the serial port (utilizing `Serial.write(x)`) and not printed to the serial port (utilizing `Serial.print(x)`).  Each communique must be terminated with a newline or a carriage return.  This can either be an empty `Serial.println();` line or by appending `"\n"` to the string written to the serial line.
### Receiving Data
The data received on the Pi is read using the `serial_port.readline().strip()` function.  This reads off of the serial port until a newline or carriage return character is received.  The `.strip()` then strips off the newline and carriage return characters and leaves you with the raw data. \
\
In order to cross-reference the received data or to check the data, the variable you are comparing it with must be packed into a byte. Examples of this are given below.\
\
**Receiving data example:**\
`received = serial.readline().strip()`
\
\
**How not to check the received data:**\
`if received == 0x99:`\
`    do something`
\
\
**How to check the received data:**\
`check = pack('>B', 0x99)`\
`if received == check:`\
`    do something`