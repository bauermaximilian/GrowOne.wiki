The software was written using an development board with an **ESP32-WROOM-32** chip, 4MB flash, 
520KB SRAM (without PSRAM). It can either be used on a breadboard and then connected with
all required components and a power source via jumper wires, or soldered to a prototype board.
As the approach described below was built using parts already available, it might not be the best 
or most economic - so the following should be seen as the description of a proof-of-concept rather
than a step-by-step instruction.

### Power source

In the approach described here, an external 12V power source was both
connected to a step-down converter that had a 5V output, as well as to a magnetic valve that 
released water into the plant when powered. The 5V from the step-down converter were then used to 
power the relais, the **HC-SR04** sensor (described below) and the ESP32 board itself. It should 
be noted that this could be simplified to connect a 5V converter directly to the board and use a 
pump with a lower voltage instead - but the small low-voltage pumps used in early development got 
clogged and stalled frequently due to sediments from the fertilizer in the water.

### HC-SR04 (water fill level)

As mentioned above, the **HC-SR04** sensor used for checking the fill level of a connected water 
tank requires a 5V power input. The "HC-SR04 echo pin" and the "HC-SR04 trigger pin" (25 and 26 
by default) need to be connected to the "ECHO" and the "TRIGGER" pin of the module. For additional 
protection of the ESP32 from overvoltage, an additional 1kΩ resistor was added between the "ECHO" 
pin of the module and the GPIO pin of the board ([source](https://sheldondwill.wordpress.com/2014/02/04/using-an-ultrasonic-sensor-hc-sr04-with-a-3-3v-micro-controller-tiva-c-series/)).

### DHT22 (temperature and humidity)

For connecting the temperature/humidity sensor **DHT22**, the "DHT22 echo pin" and the 
"DHT22 trigger pin" (12 and 14 by default) need to be connected to the "DATA" pin of the sensor.
If the module doesn't have a built-in 10kΩ resistor, one has to be added between the data pin and
+3.3V. For more information, see the Github page of the used NuGet package 
[Iot.Device.Dhtxx.Esp32](https://github.com/nanoframework/nanoFramework.IoT.Device/blob/develop/devices/Dhtxx.Esp32/README.md).
When trying to boot the ESP32 using an external power source while the sensor was connected, the 
used device seemed to freeze before even loading GrowOne - as it wasn't possible to find the bug
in GrowOne, the "Sensor switch pin" (22 by default) can be used to control a relais that interrupts 
the connection to the sensor data pin until the program is actually initializing. Alternatively, 
that "SensorSwitchPin" could also be used as +3.3V for the sensor - but this hasn't been tested.

### Capacitive soil moisture sensor 

The analog soil moisture sensor (like the ones with the "Capacitive Soil Moisture 
Sensor v1.2" label) can be connected by wiring the "AOUT" pin of the component with the 
"Moisture sensor pin" of the ESP32 board (as well as the VCC to 3.3V )

### Relais

The relais used for this approach has 4 separate switches, where one was used for controlling 
the magnetic valve and another one for interrupting the data connection to the DHT22, as mentioned 
before. While the relais requires a 5V power source, the switches can be triggered with the 
3.3V coming from the ESP32 board. Therefore, after connecting the "Sensor switch pin" (22 by 
default) to the associated relais pin interrupting the data connection to the ESP32, the other 
relais pin needs to be connected to the "Irrigator switch pin" (23 by default).

### Piezo buzzer (signaler)

For informing the user of the device state, configurable warnings or errors during operation, 
a piezo buzzer can be connected by wiring the "Buzzer pin" (18 by default) to the "+" of the buzzer 
and its "-" to the GND pin of the board.