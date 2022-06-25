### Description  
Creates an object of type ModbusRTUSlave.  
### Syntax  
`ModbusRTUSlave(serial, buf, bufSize)`  
`ModbusRTUSlave(serial, buf, bufSize, dePin)`  
`ModbusRTUSlave(serial, buf, bufSize, dePin, responseDelay)`
### Parameters  
- `serial`: a serial port. Allowed data types: `Stream`.  
- `buf`: a byte array; used to store Modbus messages; nominally 256 bytes long. Allowed data types: array of `byte`.  
- `bufSize`: the size of the byte array. Allowed data types: `word` or `unsigned int`.  
- `dePin`: optional pin connected to the DE and RE pins of an RS-485 transceiver. Can be set to `NO_DE_PIN` if a response delay is desired, without a DE pin. Allowed data types: `byte`.  
- `responseDelay`: optional parameter to delay the response to the master device. Units are in milliseconds. Allowed data types: `unsigned long`.
### Returns  
An instance of this class. Data type `ModbusRTUSlave`.  
### Example  
    #include <SoftwareSerial.h>
    #include <ModbusRTUSlave.h>
    
    byte buf[256];
    boolean coils[8];
    
    SoftwareSerial mySerial(10, 11);
    ModbusRTUSlave modbus(mySerial, buf, 256, 12, 10);
    
    char coilRead(word address) {
      return coils[address];
    }
    
    boolean coilWrite(word address, boolean value) {
      coils[address] = value;
      return true;
    }
    
    void setup() {
      mySerial.begin(38400);
      modbus.begin(1, 38400);
      modbus.configureCoils(8, coilRead, coilWrite);
    }
    
    void loop() {
      modbus.poll();
    }