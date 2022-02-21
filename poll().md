### Description  
Checks for requests from the master device, and processes them if there are any. `poll()` should be run frequently in `loop()`.  
### Syntax  
`modbus.poll()`  
### Parameters  
* `modbus`: the interface object. Allowed data types `ModbusRTUSlave`.   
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