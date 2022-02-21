### Description  
Checks for requests from the master device, and processes them if there are any. `poll()` should be run frequently in `loop()`.  
### Syntax  
`modbus.poll()`  
### Parameters  
* `modbus`: the Modbus slave object. Allowed data types `ModbusRTUSlave`.   
### Returns  
Nothing  
### Example  
    #include <SoftwareSerial.h>
    #include <ModbusRTUSlave.h>
    
    byte buf[256];
    boolean coils[8];
    
    SoftwareSerial mySerial(10, 11);
    ModbusRTUSlave modbus(mySerial, buf, 256);
    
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