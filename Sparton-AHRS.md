# Sparton AHRS Reference: Sparton AHRS Driver Program - AHRS.py
The Sparton GEDC-6 Attitude Heading Reference Systems(AHRS) provides heading, pitch, and roll data with reliable performance. It contains on-board "adaptive" algorithms to ensure accurate results from the 3-axis magnetometer, accelerometer, and gyroscope. This device communicates over simple 2-wire serial (UART).  

## Class SpartonAHRSDataPackets
This class implements the getters and setters commands for the Sparton AHRS. It handles the sending values to configure the device and request data specified.
    data.
> **AHRS.SpartonAHRSDataPackets(com_port)**

Example Usage:
```python
sparton_ahrs = SpartonAHRSDataPackets('COM7')

while(1):
    sparton_ahrs.get_raw_magnetics() #request raw magnetic data
    
    #using serial, read the 9 byte data packet sent by the ahrs
```

> \_\_init\_\_(self, com_port)

```
Initializes connection with the AHRS device at a baud rate of 115200.
        Sets up the array of location values.

        Parameters:
            com_port: A string value of the serial COM port that the AHRS
                            device is connected to.
        Returns:
            N/A
```

> get_raw_magnetics(self)
```
        Send request to get the raw magnetics from the magnetometers (Mx, My,
        and Mz). These are raw sensor readings and do not yet have any
        calibration.

        Reference: Software-Interface-Manual page 38

         Send: 3 Byte (0xA4,0x01,0xA0)

        Response: 9 Bytes (0xA4,0x01,<Mx>,<My>,<Mz as 16-bit integers MS
         byte first>,0xA0)

         Parameters:
            N/A
        Returns:
            N/A
        '''
```
## Class AHRS
Communicate with the AHRS module and receive the necessary data need for
autonomy. Publish data to sensor hub to be routed to the mission planner and
movement control.
> **AHRS.AHRS(com_port)**

Example Usage:
```python
ahrs = AHRS.AHRS("COM7")
ahrs.run() #runs a continuous while loop
```
> \_\_init\_\_(self, com_port)
```
Initialize communcication path with the Sparton AHRS.

        Parameters:
            com_port: The serial communication port communicating with the AHRS
                        board.

```