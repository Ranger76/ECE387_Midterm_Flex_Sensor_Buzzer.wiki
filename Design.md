Circuit Schematic

The following is the circuit schematic used to register user input by flexing the flex sensor and generate audio responses according to the user input. 

Essentially, the flex sensor is connected in series with a resistor with the Arduino on board 5V power supply connected at the resistor far end and the Arduino on board ground at the flex sensor far end. The voltage difference across the flex sensor was then measured by connecting the shared node between each of the flex sensor and resistor pair to the Arduino input pins (A0 and A1). The buzzer's high node is connected to the assigned output signal pin (3) and the buzzer's low node to the Arduino ground. This allows for easily mapping of audio response to any given combination of user inputs through the flex sensors.