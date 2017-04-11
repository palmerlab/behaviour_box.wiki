The basic hardware requirements

Full parts list:
----------------

*I have included links to the manufacturer websites for all non-standard parts*

| QTY       | item        |
| ---------:| :---------- |
| 1 &times; | Arduino Uno |
|  |  Wires |
|  | **Amplifier** |
| 1 &times; | [LM358N Op Amp](http://www.ti.com/product/LM358-N)|
| 2 &times; | 1 K&ohm; resistors |
| 1 &times; | 220 K&ohm; resistor |
| 1 &times; |  1 M&ohm; resistor |
| 1 &times; | 240 &micro;F capacitor |
| 1 &times; | 10 &ohm; - 2 M&ohm; [trimpot (Bourns 3386)](https://www.digikey.com/catalog/en/partgroup/trimpot-3386-sealed-series/5834)  |
| 1 &times; | 1N4001 diode |
|             | **Sensor** |
| 1 &times; | [0.6 mm Range Piezo Bender Actuator](http://www.piezodriveonline.com/0-6mm-range-piezo-bender-actuator-ba3502/) |
| 1 &times; | blunted 24 G needle |
|            | **Water Delivery** |
| 1 &times; | [24 V DC Solenoid pinch valve PS-1615NC](http://www.takasago-fluidics.com/p/valve/s/pinch/PS/) |
| 1 &times; | TTL gated 24 V DC power supply |
|               | **Speaker** |
| | **Air Puffer** |
| | **Stimulus** |
| | BNC headers |


Wiring of the Amplifier
-----------------------

[Amplifier wiring](
  https://github.com/AndrewMicallef/behaviour_box/blob/master/documentation/Amplifier_circuit.svg
)

Wiring the Arduino
-------------------

The following table outlines the wiring of the Arduino for the program in this
repository. This indicates the power / signal lines only. Each of these
connections also needs to be wired to the Arduino ground. As the Uno only has
3 GND pins you have to make an additional set of headers to wire into.

| pin | Physical connection                                            |
| --- | -------------------------------------------------------------- |
| D3  | short recording trigger (10ms TTL pulse )                      |
| D4  | full trial duration signal (bulb style trigger)                |
| D5  | Connect to Stimulus device, outputs a variable duration pulse  |
| D6  | Connect to punishment device, (TTL trigger)                    |
| D7  | output to auditory cue speaker                                 |
| D10 | Connect to water valve gated power supply                      |
| A0  | The Piezo Amplifier is connected to the analog input           |
| 5V  | Connect to the power input (5V) of the Piezo linear Amplifier  |

Table: connections
