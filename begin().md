### Description  
Initilizes the Modbus slave. `begin()` needs to be called before `poll()`.  
### Syntax  
`modbus.begin(id, baud)`  
`modbus.begin(id, baud, config)`  
### Parameters  
`modbus`: the Modbus slave object. Allowed data types `ModbusRTUSlave`.  
`id`: the Modbus slave id address. Allowed data types: `byte`.  
`baud`: the baud rate of the port used. Allowed data types: `long`.  
`config`: the config of the port used. Valid values are:  
`SERIAL_8N1` (the default)  
`SERIAL_8N2`  
`SERIAL_8E1`: even parity  
`SERIAL_8E2`  
`SERIAL_8O1`: odd parity  
`SERIAL_8O2`  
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