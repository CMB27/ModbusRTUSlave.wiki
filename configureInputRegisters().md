### Description  
Configure the Modbus slave's input registers. A user defined function will need to be written for accessing input registers. If input registers are used, `configureInputRegisters()` needs to be called before `poll()`.  
### Syntax  
`modbus.configureInputRegisters(numInputRegisters, inputRegisterRead)`  
### Parameters  
* `modbus`: a Modbus slave object. Allowed data types `ModbusRTUSlave`.  
* `numInputRegisters`: the number of input registers to configure. Allowed data types: `word` or `unsigned int`.  
* `inputRegisterRead`: the function to call for reading input registers; this function must take a `word` or `unsigned int` as a parameter and return a `long` e.g. `long inputRegisterRead(word address)`. The parameter is the address of the input register to be read. The return value is the value of the input register; if the input register cannot be accessed a `-1` should be returned.  
### Returns  
Nothing  
### Example  
    #include <SoftwareSerial.h>
    #include <ModbusRTUSlave.h>
    
    byte buf[256];
    
    SoftwareSerial mySerial(10, 11);
    ModbusRTUSlave modbus(mySerial, buf, 256);
    
    long inputRegisterRead(word address) {
      if (address < 6) return analogRead(A0 + address);
      else return -1;
    }
    
    void setup() {
      for (byte i = A0; i <= A5; i++) {
        pinMode(i, INPUT);
      }
      mySerial.begin(38400);
      modbus.begin(1, 38400);
      modbus.configureInputRegisters(6, inputRegisterRead);
    }
    
    void loop() {
      modbus.poll();
    }