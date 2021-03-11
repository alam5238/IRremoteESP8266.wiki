
## Welcome to the IRremoteESP8266 wiki!

Notes:

## IR Receiving

If you are using the (Serial) RX pin to connect to the IR receiver module, make sure to add the following line in the setup() function. Serial.begin(115200,SERIAL_8N1,SERIAL_TX_ONLY); That should limit in-bound serial communications from interfering on the ESP8266.

[Fritzing/Diagram] NodeMCU v1.0 with ESP-12E and IR Reciever NodeMCU v1.0
![](https://user-images.githubusercontent.com/12723980/86740657-28b95880-c07a-11ea-9e87-f8f76ac4400f.jpg)

ESP-01 module sender circuit is [here](https://github.com/crankyoldgit/IRremoteESP8266/wiki/ESP01-Send-&-Receive-Circuit#sender)

## IR Sending

[Fritzing/Diagram] NodeMCU with a 940nm IR LED and NPN transistor (e.g a 2N3904).
![](https://user-images.githubusercontent.com/12723980/86740657-28b95880-c07a-11ea-9e87-f8f76ac4400f.jpg)

## IR Sending Circuit

![](https://user-images.githubusercontent.com/12723980/86740282-df690900-c079-11ea-8cdc-e22d9f271095.png)

Similarly as with [Receiving](https://github.com/crankyoldgit/IRremoteESP8266/wiki#ir-receiving), if you are using the RX pin to drive the IR LED/transmitter, make sure to add the following line in the `setup()` function. `Serial.begin(115200,SERIAL_8N1,SERIAL_TX_ONLY);` That `should` limit in-bound serial communications from interfering on the ESP8266.

ESP-01 module sender circuit is [here](https://github.com/crankyoldgit/IRremoteESP8266/wiki/ESP01-Send-&-Receive-Circuit#sender)



***



# ESP01 Send & Receive Circuit

The circuit is quite simple, similar to many IR blasters online.

## Receiver

Output PIN of TSOP IR receiver is connected to GPIO-0 or 2 (without pullup resistor as TSOP pin pulls up anyways).

## Sender
To avoid problems with GPIO-0/2 stability, use GPIO-3 (RX port) for IR output directly connected to the base of a 2n2222 transistor. IR LED anode is connected to VCC with 10-100 Ohm current limiting resistor and cathode is connected to the collector of 2n2222 and Emitter to GND.

## Circuit Diagram
VCC=3.3v


IR Sender & Receiver circuit for the ESP-01

![](https://user-images.githubusercontent.com/96162/56062383-93c69300-5d42-11e9-8f0a-f79c24bac245.png)

(Diagram by @glmnet)