### Description  
This is a function definition. This is used by a Modbus slave to read boolean values. `configureCoils()` and `configureDiscreteInputs()` each need a function of this type as a parameter. This function is written by the user.  
### Syntax  
`boolRead(address)`  
### Parameters  
`boolRead`: a function for reading boolean values. Allowed data types `char` or `ModbusRTUSlave::BoolRead`.  
`address`: the address of the boolean value to be read. Allowed data types: `word` or `unsigned int`.   
### Returns  
`value` the boolean value at the specified address; a negative value indicates that there was an error in retrieving the value. Data type: `char`.  
### Example  
    char discreteInputRead(word pin) {
      return digitalRead(pin);
    }