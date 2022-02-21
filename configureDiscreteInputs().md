### Description  
Configure the Modbus slave's discrete inputs. A user defined function will need to be written for accessing discrete inputs. If discrete inputs are used, `configureDiscreteInputs()` needs to be called before `poll()`.  
### Syntax  
`modbus.configureDiscreteInputs(numDiscreteInputs, discreteInputRead)`  
### Parameters  
* `modbus`: a Modbus slave object. Allowed data types `ModbusRTUSlave`.  
* `numDiscreteInputs`: the number of discrete inputs to configure. Allowed data types: `word` or `unsigned int`.  
* `discreteInputRead`: the function to call for reading discrete inputs; this function must take a `word` or `unsigned int` as a parameter and return a `char` e.g. `char discreteInputRead(word address)`. The parameter is the address of the discrete input to be read. The return value is the value of the discrete input; if the input cannot be accessed a `-1` should be returned.  
### Returns  
Nothing  
### Example  
    #include <SoftwareSerial.h>
    #include <ModbusRTUSlave.h>
    
    byte buf[256];
    boolean discreteInputs[8];
    
    SoftwareSerial mySerial(10, 11);
    ModbusRTUSlave modbus(mySerial, buf, 256);
    
    char discreteInputRead(word address) {
      if (address < 8) return digitalRead(address + 2);
      else return -1;
    }
    
    void setup() {
      for (byte i = 2; i <= 9; i++) {
        pinMode(i, INPUT);
      }
      mySerial.begin(38400);
      modbus.begin(1, 38400);
      modbus.configureDiscreteInputs(8, discreteInputRead);
    }
    
    void loop() {
      modbus.poll();
    }