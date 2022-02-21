### Description  
Configure the Modbus slave's coils. Two user defined functions will need to be written for accessing coils. If coils are used, `configureCoils()` needs to be called before `poll()`.  
### Syntax  
`modbus.configureCoils(numCoils, coilRead, coilWrite)`  
### Parameters  
* `modbus`: a Modbus slave object. Allowed data types `ModbusRTUSlave`.  
* `numCoils`: the number of coils to configure. Allowed data types: `word` or `unsigned int`.  
* `coilRead`: the function to call for reading coils; this function must take a `word` or `unsigned int` as a parameter and return a `char` e.g. `char coilRead(word address)`. The parameter is the address of the coil to be read. The return value is the value of the coil; if the coil cannot be accessed a `-1` should be returned.  
* `coilWrite`: the function to call for writing to coils; this function must take a `word` or `unsigned int` followed by a `boolean` as parameters and return a boolean e.g. `boolean coilWrite(word address, boolean value)`. The first parameter is the address of the coil to be written to. The second parameter is the value to be written. The return value should be `true` if the coil was successfully written to and `false` if it was not.  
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
      if (address < 8) return coils[address];
      else return -1;
    }
    
    boolean coilWrite(word address, boolean value) {
      if (address < 8) {
        coils[address] = value;
        return true;
      }
      else return false;
    }
    
    void setup() {
      mySerial.begin(38400);
      modbus.begin(1, 38400);
      modbus.configureCoils(8, coilRead, coilWrite);
    }
    
    void loop() {
      modbus.poll();
    }