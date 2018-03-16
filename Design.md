Circuit Schematic

Essentially, the design of the system is use the Arduino input pins to read the voltage across the flex sensor as the flex sensor is bent to various angles. The value read will then be used to determine and return appropriate audio response by sending signals to the assigned output pin. Note: The tone() and noTone() functions on the Arduino Library was used to generate the tone responses.

Flex Sensor Module

The flex sensor is connected in series to a resistor with the Arduino on board 5V power supply connected at the resistor far end and the Arduino on board ground at the flex sensor far end. The voltage difference across the flex sensor was then measured by connecting the shared node between each of the flex sensor and resistor pair to the Arduino input pins (A0 and A1). Note: The actual resistor used was a 30 kOhms resistor.

Piezoelectric Speaker Module

The buzzer's high node is connected to the assigned output signal pin (3) and the buzzer's low node to the Arduino ground. This allows for easy mapping of audio response to any given combination of user inputs through the flex sensors. The following is the circuit schematic and the actual system used to register user input by flexing the flex sensor and generate audio responses according to the user input.

![](https://github.com/Ranger76/ECE387_Midterm_Flex_Sensor_Buzzer/blob/master/ECE%20387%20B%20-%20Midterm%20Circuit%20Diagam_bb.png)