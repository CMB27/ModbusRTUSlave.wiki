### Description  
Configure the Modbus slave's holding registers. Two user defined functions will need to be written for accessing holding registers. If holding registers are used, `configureHoldingRegisters()` needs to be called before `poll()`.  
### Syntax  
`modbus.configureHoldingRegisters(numHoldingRegisters, holdingRegisterRead, holdingRegisterWrite)`  
### Parameters  
* `modbus`: a Modbus slave object. Allowed data types `ModbusRTUSlave`.  
* `numHoldingRegisters`: the number of holding registers to configure. Allowed data types: `word` or `unsigned int`.  
* `holdingRegisterRead`: the function to call for reading holding registers; this function must take a `word` or `unsigned int` as a parameter and return a `long` e.g. `long holdingRegisterRead(word address)`. The parameter is the address of the holding register to be read. The return value is the value of the holding register; if the holding register cannot be accessed a `-1` should be returned.  
* `holdingRegisterWrite`: the function to call for writing to holding registers; this function must take a `word` or `unsigned int` followed by a `word` or `unsigned int` as parameters and return a boolean e.g. `boolean holdingRegisterWrite(word address, word value)`. The first parameter is the address of the holding register to be written to. The second parameter is the value to be written. The return value should be `true` if the holding register was successfully written to and `false` if it was not.  
### Returns  
Nothing  
### Example  
    #include <SoftwareSerial.h>
    #include <ModbusRTUSlave.h>
    
    byte buf[256];
    word holdingRegisters[8];
    
    SoftwareSerial mySerial(10, 11);
    ModbusRTUSlave modbus(mySerial, buf, 256);
    
    long holdingRegisterRead(word address) {
      if (address < 8) return holdingRegisters[address];
      else return -1;
    }
    
    boolean holdingRegisterWrite(word address, word value) {
      if (address < 8) {
        holdingRegisters[address] = value;
        return true;
      }
      else return false;
    }
    
    void setup() {
      mySerial.begin(38400);
      modbus.begin(1, 38400);
      modbus.configureHoldingRegisters(8, holdingRegisterRead, holdingRegisterWrite);
    }
    
    void loop() {
      modbus.poll();
    }