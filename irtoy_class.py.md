# Dependencies
1. This tool requires USBIrToy device - http://dangerousprototypes.com/docs/USB_Infrared_Toy  
2. Install Python3 package:  
   apt-get install python3-serial

# Usage  
## Read data from remote (You can simulate any infrared remote). irCode is simple array.
```
#!/usr/bin/python3
from py3tools.irtoy_class import IrToy
import serial

with serial.Serial('/dev/ttyACM0') as serialDevice:
    # create a new instance of the IrToy class
    toy = IrToy(serialDevice)

    # receive an IR signal from the IR Toy, stored in a list.
    # Note: this call will block (hang) until an IR code has been received.
    irCode = toy.receive()
    print(irCode)
```
  
## Send data (sample data from Air conditioner remote)
```
#!/usr/bin/python3
from py3tools.irtoy_class import IrToy
import serial

with serial.Serial('/dev/ttyACM0') as serialDevice:
    # create a new instance of the IrToy class
    toy = IrToy(serialDevice)

    # receive an IR signal from the IR Toy, stored in a list.
    # Note: this call will block (hang) until an IR code has been received.
    irCode = [0, 162, 0, 78, 0, 24, 0, 62, 0, 24, 0, 60, 0, 24, 0, 21, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 60, 0, 24, 0, 21, 0, 23, 0, 21, 0, 23, 0, 62, 0, 24, 0, 60, 0, 24, 0, 21, 0, 23, 0, 60, 0, 24, 0, 21, 0, 23, 0, 21, 0, 23, 0, 60, 0, 24, 0, 60, 0, 24, 0, 23, 0, 23, 0, 60, 0, 24, 0, 60, 0, 24, 0, 21, 0, 23, 0, 21, 0, 23, 0, 60, 0, 24, 0, 20, 0, 23, 0, 21, 0, 23, 0, 62, 0, 24, 0, 20, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 22, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 22, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 60, 0, 25, 0, 20, 0, 23, 0, 20, 0, 23, 0, 62, 0, 25, 0, 59, 0, 24, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 22, 0, 23, 0, 60, 0, 25, 0, 59, 0, 25, 0, 20, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 62, 0, 25, 0, 20, 0, 23, 0, 60, 0, 24, 0, 60, 0, 24, 0, 20, 0, 23, 0, 60, 0, 24, 0, 21, 0, 23, 0, 21, 0, 23, 0, 23, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 23, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 23, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 20, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 62, 0, 24, 0, 60, 0, 24, 0, 60, 0, 24, 0, 20, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 21, 0, 23, 0, 23, 0, 23, 0, 60, 0, 24, 0, 21, 0, 23, 0, 21, 0, 23, 0, 60, 0, 24, 0, 60, 0, 24, 0, 60, 0, 24, 0, 21, 0, 23, 255, 255]
    toy.transmit(irCode)
```