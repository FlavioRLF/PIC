# PIC microcontroller labs in C

**English** · [Português (Brasil)](README.pt-BR.md)

Six independent Proteus labs for the PIC16F628A and PIC16F877A. Each pairs a circuit with the C firmware that drives it. In the soil moisture lab below, the PIC samples the sensor on `AN0` and shows the reading on a 16×2 LCD. The percentage is a fraction of the ADC's full scale, not a calibrated soil moisture measurement.

![Proteus simulation of a soil moisture probe connected to a PIC16F877A; the LCD shows the changing sensor reading as a percentage.](SensorUmidade/sensorumidade.gif)

## Lab guide

| Lab | PIC | Input | Output | C source | Proteus project |
| --- | --- | --- | --- | --- | --- |
| Seven-segment countdown | PIC16F628A | None; the loop advances once per second | `PORTB` drives a repeating 9-to-0 countdown | [Countdown code](CodigoDisplay7SEG/CodigoDisplay7SEG.c) | [Display circuit](Display7SEG.pdsprj) |
| Matrix keypad and LCD | PIC16F877A | A key on the matrix keypad (`PORTD`) | The LCD shows up to 16 characters on its second line; `ON/C` clears the entry | [Keypad code](CodigoDisplayLCD/ProjectDisplayLCD.c) | [Keypad circuit](ProjectLCD.pdsprj) |
| Soil moisture readout | PIC16F877A | Analog sensor signal on `RA0/AN0` | The LCD shows `ADC_Read(0) / 1023 × 100` as a percentage | [Sensor code](SensorUmidade/CodigoSolo/CodigoSolo.c) | [Sensor circuit](SensorUmidade/solo.pdsprj) |
| Motor output sequence | PIC16F877A | None; a timed loop sets the sequence | `RB3`, then `RB4` + `RB5`, then `RB6` + `RB7` pulse in turn to drive the simulated motor circuit | [Sequencer code](Projeto%20Motor/CodigoMotor/ProjectMotor.c) | [Motor circuit](Projeto%20Motor/ProjectMotor.pdsprj) |
| UART LED control | PIC16F877A | Type `r`, `y`, or `g` in the virtual terminal at 9600 baud | The PIC echoes the character and lights the red, yellow, or green LED for one second | [UART code](Terminal%20Virtual/CodigoTerminal/TerminalProject.c) | [Terminal circuit](Terminal%20Virtual/TerminalProject.pdsprj) |
| External interrupt | PIC16F628A | A falling edge on `RB0/INT` | The interrupt toggles `RB5` while the main loop switches `RB4` every two seconds | [Interrupt code](Projeto%20Interrupt/Codigo%20Interrupt/ProjectInterrupt.c) | [Interrupt circuit](Projeto%20Interrupt/ProjectInterrupt.pdsprj) |

## Opening a lab

1. Open the linked `.pdsprj` in Proteus. Keep the directory structure intact: the two display projects are at the repository root, and the other four are in their lab folders.
2. Check the PIC's **Program File** before starting the simulation. Each project references the compiled `.hex` beside its linked `.c` source. If the path no longer resolves, select that lab's `.hex` again.
3. To change the behavior, edit the `.c` source, rebuild with the lab's mikroC for PIC project (`.mcppi`), then select the rebuilt `.hex` on the PIC. Files such as `.asm`, `.lst`, `.log`, and `.dbg` are compiler or debugger output, not the C source.

**Soil sensor dependency:** The [soil circuit](SensorUmidade/solo.pdsprj) has two separate **Program File** settings. The PIC uses the included [CodigoSolo.hex](SensorUmidade/CodigoSolo/CodigoSolo.hex). The `SOIL1` sensor model references `SoilMoistureSensor2TEP.HEX` from an external Proteus library directory; that third-party file is **not included** in this repository. To run this lab with that model, point `SOIL1` to the matching model HEX from your library, not to `CodigoSolo.hex`. The GIF above shows the recorded simulation without requiring Proteus or the model file.
