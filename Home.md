Simple, Low cost MIDI to Hz/Octave converter.

I created this circuit to convert MIDI into the older Hertz per Volt so that I can use my PAIA synthesizer modules.
The project uses an Arduino Nano and a SparkFun MCP4725 I2C DAC Breakout board. Since the DAC only outputs 5V, you only get around a 3 octaves of usable range.

The Arduino reads a midi note and then uses a lookup table to send a voltage out of the DAC board. I could have just used an exponential formula to get the voltage, but I figured I would use the look up table to tune each note to my system. This worked well for me.

The knob in the circuit can be used to tune each note when the arduino is in tuning mode. My process was to press a key on the midi keyboard and have the output come out of a midi synth. Then I used the knob to match the pitch of the PAIA synth. As the knob changes, the Nano sends the 12bit value to the serial port on the PC. I add each value to the table and move on to the next note. This is a bit tedious, but doesn't take too long. 

As I mention in the schematic, you can skip several sections. If you don't need a MIDI through, you can omit that. You can omit the entire 
Eurorack power section and just supply the NANO with power on the Vin Pin. This pin will take up to 12V and use an onboard voltage regulator to take the power down to 5V. I would suggest using 9V or 12V so that you get as close to 5V as possible on the 5V line. You can power the Nano with USB, but I find that the voltage then drops to around 4V.

On the schematic I included a jumper on the 5V in line on the NANO. For debugging purposes, it is useful to have the Nano connected to a PC with the USB, while the DAC is powered with a solid 5V. If you remove the jumper, this is possible. You never want to connect the Nano to external power while it is also connected to USB - you will fry it!!

On the schematic, I included an analog input - this could be used for converting a 0-5V control voltage (volts per octave) into a hertz per volt voltage. The Nano analog inputs only accept 0-5V. Anything else can fry the input. I have used a 5.1V zener diode as protection on these inputs and it has worked fine for me, but your mileage may vary. 

Schematic:
![SCHEMATIC](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/Schematic_MIDI%20to%20Hertz-_-2021-09-17.png)

Perfboard verstion:
![](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/MIDI-HERTZ-PERFBOARD.jpg)

BOM:
[Excel Spreadsheet](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/BOM_MIDI%20to%20Hertz_2021-09-17.xls)
![](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/BOM_MIDI%20to%20Hertz_2021-09-17.png)