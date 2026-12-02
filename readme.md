## 4-bit CPU
A simple 4-bit CPU connected with RAM.
So, it is even a simple 4-bit computer.

The complete design can run inside digital design tool "Digital", which
also can run a simulation of designed circuits.
There you can single-step though microcode, see what is happening in
various registers and other fancy things.

![complete.png](doc/complete.png)

### Features
#### CPU
* 4-bit data bus
* 8-bit address bus, to address up to 256 memory locations
* Microcode ROM 16 instructions (128 x 24-bit)
  * 16 instruction, 8 steps per instruction, so 128 lines
  * per line 24-bits to control the hardware
* Microcode Stepper 7 steps based on 74138
* 74181 ALU (registers ACC,B)
* PC program counter
* IR instruction register
* OUT output register

#### RAM
* 256x8-bit RAM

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

## Code for the 4-bit CPU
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
* [4-bit Computer](Computer_4bit.dig)

### CPU Stepper
The CPU uses multiple steps to do all tasks required by some CPU
Opcode. It can execute a maximum of 8 steps. 

A 74161 4-bit counter is driven by CLK signal. By allowing 8 steps
per Opcode, 8 clock periods are required in worst case to execute an Opcode.

Because we need only 3 bits of the four provided by 74161 to have a 
counter 0..7, only 3 lines go from the counter to the 74138 3-to-8
Demultiplexer. For demonstrational purpose, all output lines are provided
as output signals. The CPU itself does not use these outputs, it uses
the 3 bit bus output STEP8. A HEX display shows current step value.

![cpu-stepper.png](doc/cpu-stepper.png)

### CPU Microcode

The microcode uses 3 bit signal STEP8 from CPU Stepper and
Opcode value (from IR) to create a 7-bit address into microcode
ROM. This ROM has 128 lines with 24-bit per line.

These lines are control lines for various hardware sections. Like
/RAM_OE which is output enable signal for RAM.

![cpu-microcode.png](doc/cpu-microcode.png)

Digital allows to define ROM content, which is part of ROM object settings.

The address created is 4-bits from opcode, coming from IR. This is leading
part of address. The lower 3 bits are STEP8 signal from stepper. So we 
have 8 words (of 24-bit length) to do everything required for some Opcode.

### PC
PC is 8-bit wide, created from two 4-bit latches 74161. 
It has an input PC_INC to increment PC by 1. Also an input /PC_LOAD,
to load an 8-bit address JMP_ADDR into PC.

Output PC_ADDR delivers current 8-bit address. This value is used by RAM.

![pc.png](doc/pc.png)

### IR
IR is an 8-bit register, created from 2 74173 latches. By definition
upper nibble is opcode, lower nibble is (can be) an operand, for immediate
opcodes.

To load instruction from RAM, we have a 8-bit input RAM_IN and a control line
/IR_LOAD. 

OpCode Nibble and Operand Nibble is provided via outputs OPCODE and OPERAND.

Finally, a 74125 driver is used to control if IR is provided to output 
data to 4-bit data bus DBUS_OUT. Controlling line is /IR_OE.

![ir.png](doc/ir.png)

### ALU
A 74181 ALU is used as main chip. It has two registers A (Accumulator) and B. We latch
values coming in from DBUS_IN in two 4-bit latches 74173. With signals
/ACC_LOAD and /B_LOAD we can control which register is loaded from bus.

74181 allows a logical and an arithmetic mode. This is controlled by input signal
ALU_M. It can execute 6 different functions s on A and B. The selection of function
is done by 4-bit input signal ALU_S. There is also a signal ALU_CN to enter a carry flag value
(for operations larger than 4-bit) and an output enable driver 74125 with signal 
/ALU_OE.

Output signals are 4-bit result value ALU_OUT. Also a carry flag signal,
a signal ALU_ZERO if result in A is zero. For demonstrational purpose, we also
expose 4-bit values A and B.

![alu.png](doc/alu.png)

### RAM
RAM offers 256 lines (addresses) with 8-bit data. Address can be loaded from
DATA_IN or from PC_ADDR, based on ADD_SEL value. Two latches 74173 keep address
if loaded from DATA_IN. The selection is realized with 2 x 74157 Quad 2:1 multiplexers.

RAM value read is provided 8-bit wide at output RAM_OUT, controlled by RAM_OE.

Read/Write from/to RAM is controlled by RAM_WE signal.

![ram.png](doc/ram.png)

### OUT Register
A 74173 latch can hold a 4-bit value. Signal /OUT_LOAD controls loading of OUT
from data bus DBUS_IN. 

![out.png](doc/out.png)

## Opcodes
An opcode has width 4 bits. So we can have 16 different opcodes.

In following table:
* x means a 4-bit value [0..F]

| OpCode | Mnemnonic | Meaning                           |
|--------|-----------|-----------------------------------|
| 0x     | NOP       | No Operation                      |
| 1x     | LDI x     | Load Immediatedly value x to ACC  |
| 2x     |           |                                   |
| 3x     |           |                                   |
| 4x     | ADDI x    | Add Immediatedly value x to ACC   |
| 5x     |           |                                   |
| 6x     |           |                                   |
| 7x     |           |                                   |
| 8x     |           |                                   |
| 9x     |           |                                   |
| Ax     |           |                                   |
| Bx     |           |                                   |
| Cx     |           |                                   |
| Dx     |           |                                   |
| E0     | OUT       | copy value of ACC to OUT register |
| F0     | HALT      | Halt CPU, stops any execution     |

### What is microcode for opcodes

#### NOP


## References
The code was created in heavy discussion with Gemini AI.