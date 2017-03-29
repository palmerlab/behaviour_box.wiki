The basic hardware requirements

1. a microcontroller
    * [Arduino uno Rev3](https://www.arduino.cc/en/Main/ArduinoBoardUno)
        Connects to the main computer via USB serial

2. a delivery system for water reward,
    * The reward delivery is controlled by a solenoid pinch valve
        ([24 V DC PS-1615NC](http://www.takasago-fluidics.com/p/valve/s/pinch/PS/),
        Takasago Fluidic SysteSms, Nagoya, Japan).

         The pinch valve is wired to a gated 24 V power supply, which accepts
         5 V logic to switch on and off.

        - I use a 24 V pinch valve. This is in many ways over kill, a 3 V valve
          would be much better, because it would not require an additional gated
          power supply.

3. a lick sensor
    * lick port

        I use peizo electric wafers, specifically a [0.6mm Range Piezo
        Bender Actuator](
        http://www.piezodriveonline.com/0-6mm-range-piezo-bender-actuator-ba3502/)
        from PiezoDrive Pty Ltd, (Callaghn NSW)

        - The signal from these is very small. The piezos require a linear
          amplifier so that the arduino can detect the signal they produce.
          I use custom made linear amplifiers that each take 5V DC input
          and output in a range from 0-3 V.

        - ([LM358N](http://www.ti.com/product/LM358-N), Texas Instruments)
          This signal is then amplified using a simple operational amplifier
          circuit to ensure the Ardunio microcontroller detects the lick-evoked
          voltage changes.

4. a sensory stimulus.
    * The stimulus needs to take 5 V digital signal.

5. A speaker
   * I have wired my speaker up directly to the Arduino. Ideally you should
    wire the speaker through a resistor to protect the Arduino.

6. A punishment
    * buzzer or air puff.

7. Recording devices



Full parts list:
----------------

| QTY       | item       |
| ---------:| ---------- |
| 1 &times; | Arduino Uno|
|  Wires |
| **Amplifier** |
| 1 &times; | [LM358N Op Amp](http://www.ti.com/product/LM358-N)|
| 2 &times; | 1 K&ohm; resistors |
| 1 &times; | 220 K&ohm; resistor |
| 1 &times; |  1 M&ohm; resistor |
| 1 &times; | 240 &micro;F capacitor |
| 1 &times; | 10 &ohm; - 2 M&ohm; [trimpot (Bourns 3386)](https://www.digikey.com/catalog/en/partgroup/trimpot-3386-sealed-series/5834)  |
| 1 &times; | 1N4001 diode |
| **Sensor** |  |
| 1 &times; | [0.6 mm Range Piezo Bender Actuator](http://www.piezodriveonline.com/0-6mm-range-piezo-bender-actuator-ba3502/) |
| 1 &times; | blunted 24 G needle |
