# Modbus RTU Slave Library  
## Description  
This is an Arduino library that implements the slave logic of the Modbus RTU protocol. This library implements function codes 1 (Read Coils), 2 (Read Discrete Inputs), 3 (Read Holding Registers), 4 (Read Input Registers), 5 (Write Single Coil), 6 (Write Single Holding Register), 15 (Write Multiple Coils), and 16 (Write Multiple Holding Registers).  
## Modbus  
Modbus is an industrial communication protocol. The RTU variant communicates over serial lines such as RS-232 or RS-485. The full details of the Modbus protocol can be found at [modbus.org](https://modbus.org). A good summary can also be found on [Wikipedia](https://en.wikipedia.org/wiki/Modbus). A brief summary is also provided here.  
### Modbus Master and Slave
All communication using Modbus RTU occurs between a master device and at least one slave device. More than one slave device can be used in a Modbus RTU network, but only one master device can be used. The master initiates all communication and slave devices only speak when they are spoken to. This ensures that only one device is transmitting at a time.  
### Modbus Message Frame
* A Modbus RTU frame will start with a slave device address/id. This is a value typically in the range of 1 to 247.  
* This is followed by a function code. The function codes supported by this library are listed in the description. These are the most commonly used function codes.  
* The function code is followed by data. The formatting of this data will depend on the function code used and on whether the message is a request from a master device or a response from a slave device.  
* The data is followed by a cyclical redundancy check (CRC). This is a two byte value used to check if a messages was corrupted in transit.  
### Modbus Data Model
Modbus primarily deals with four datatypes: coils, discrete inputs, holding registers, and input registers. All of these reside on slave devices.
* Coils are boolean values that can be read and written to by the master device.
* Discrete inputs are boolean values that can be read by the master device, but not written to. As the name implies these are intended to be values from inputs such as sensors.
* Holding registers are 16 bit values that can be read and written to by the master device.
* Input registers are 16 bit values that can be read by the master device, but like discrete inputs, they cannot be written to by the master device.
## Library Details  
This library will work with any Stream object such as HardwareSerial or SoftwareSerial. A driver enable pin can be set up, enabling an RS-485 transceiver to be used. This library also requires data access functions to be passed to it for accessing coils, discrete inputs, holding registers, and input registers.