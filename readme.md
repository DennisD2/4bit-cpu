## 4 Bit CPU
A simple 4 Bit CPU connected with RAM.
So, it is even a simple 4 bit computer.

The complete design can run inside digital design tool "Digital", which
also can run a simulation of designed circuits.
There you can single-step though microcode, see what is happening in
various registers and other fancy things.

![complete.png](doc/complete.png)

### Features
#### CPU
* 4 Bit data bus
* 8 Bit address bus, to address up to 256 memory locations
* Microcode ROM 16 instructions (128 x 24 bit)
  * 16 instruction, 8 steps per instruction, so 128 lines
  * per line 24 bits to control the hardware
* Microcode Stepper 7 steps based on 74138
* 74181 ALU (registers ACC,B)
* PC program counter
* IR instruction register
* OUT output register

#### RAM
* 256x8 bit RAM

## Tools required
To load and run the design, the digital design tool "Digital" is required.
The tool can be downloaded from GitHub: https://github.com/hneemann/digital .

#### Download 
Download file Digital.zip 

#### Install and execute
```shell
 unzip Digital.zip 
 cd Digital/
 java -jar Digital.jar 
```

## Code for the 4 Bit CPU
Code to be filled into RAM on startup of simulation is located in file
[programm.hex](programm.hex).

Simplest content to test:
```
v2.0 raw
13 44 e0 f0
```

## Details
Elements of the complete system are organized in files. All files contain
some schematics, which forms a part of CPU or peripheral RAM.

CPU-related files:
* [Microcode Stepper](cpu-stepper.dig)
* [Microcode ROM](cpu-microcode.dig)
* [Program counter](PC_8bit.dig)
* [Instruction register](IR.dig)
* [ALU](ALU_4bit.dig)
* [OUT output register](OUT_4bit.dig)

Peripheral-related files:
* [RAM](RAM_256x8.dig)

Main circuit integrating all files listed above
* [4 Bit Computer](Computer_4bit.dig)

### CPU Stepper

![cpu-stepper.png](doc/cpu-stepper.png)

### CPU Microcode

![cpu-microcode.png](doc/cpu-microcode.png)

### PC
![pc.png](doc/pc.png)

### IR

![ir.png](doc/ir.png)

### ALU

![alu.png](doc/alu.png)

### RAM

![ram.png](doc/ram.png)

### OUT Register

![out.png](doc/out.png)


## References
The code was created in heavy discussion with Gemini AI.