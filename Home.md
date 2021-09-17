Simple, Low cost MIDI to Hz/Octave converter.

I created this circuit to convert MIDI into the older Hertz/Octave so that I can use my PAIA synthesizer modules.
The project uses an Arduino Nano and a SparkFun MCP4725 I2C DAC Breakout board. Since the DAC only outputs 5V, you only get around a 3 octaves of usable range.

The Arduino reads a midi note and then uses a lookup table to send a voltage out of the DAC board. I could have just used an exponential formula to get the voltage, but I figured I would use the look up table to tune each note to my system. This worked well for me.

The knob in the circuit can be used to tune each note when the arduino is in tuning mode. My process was to press a key on the midi keyboard and have the output come out of a midi synth. Then I used the knob to match the pitch of the PAIA synth. As the knob changes, the Nano sends the 12bit value to the serial port on the PC. I add each value to the table and move on to the next note.

Schematic:
![SCHEMATIC](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/Schematic_MIDI%20to%20Hertz-_-2021-09-17.png)

Perfboard verstion:
![](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/MIDI-HERTZ-PERFBOARD.jpg)

BOM:
[Excel Spreadsheet](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/BOM_MIDI%20to%20Hertz_2021-09-17.xls)
![](https://github.com/VoluteModular/MIDI-to-Hertz/blob/main/BOM_MIDI%20to%20Hertz_2021-09-17.png)