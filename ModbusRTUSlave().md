# ModbusRTUSlave()  
### Description  
Creates an object of type ModbusRTUSlave.  
### Syntax  
`ModbusRTUSlave(serial, buf, bufSize)`  
`ModbusRTUSlave(serial, buf, bufSize, dePin)`  
### Parameters  
`serial`: the stream object to use. Allowed data types: `Stream`.  
`buf`: a byte array; used to store Modbus messages; nominally 256 bytes long. Allowed data types: array of `byte`.  
`bufSize`: the size of the byte array. Allowed data types: `word` or `unsigned int`.  
`dePin`: optional pin connected to the DE and RE pins of an RS-485 transceiver. Allowed data types: `byte`.  
### Returns  
An instance of this class. Data type `ModbusRTUSlave`.  
### Example  
    #include <ModbusRTUSlave.h>
    
    byte buf[256];
    ModbusRTUSlave modbus(Serial, buf, 256);
    
    void setup() {
      Serial.begin(9600);
      modbus.begin(1, 9600);
      modbus.configureCoils(8, coilRead, coilWrite);
    }
    
    void loop() {
      modbus.poll();
    }
    
    char coilRead(word address) {
      // read coil value
    }
    
    boolean coilWrite(word address, boolean value) {
      // write coil value
    }