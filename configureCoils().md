### Description  
Configure the Modbus slave's coils. Two user defined functions will need to be written for accessing coils. If coils are used, `configureCoils()` needs to be called before `poll()`.  
### Syntax  
`modbus.configureCoils(numCoils, coilRead, coilWrite)`  
### Parameters  
`modbus`: a Modbus slave object. Allowed data types `ModbusRTUSlave`.  
`numCoils`: the number of coils to configure. Allowed data types: `word` or `unsigned int`.  
`coilRead`: a user defined function passed to the Modbus slave for reading coils. Allowed data types: `ModbusRTUSlave::BoolRead`.  
`coilWrite`: a user defined function passed to the Modbus slave for writing to coils. Allowed data types `ModbusRTUSlave::BoolWrite`.  
### Returns  
Nothing  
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