## 4-bit CPU
A simple 4-bit CPU connected with RAM.
So, it is even a simple 4-bit computer.

The complete design can run inside digital design tool "Digital", which
also can run a simulation of designed circuits.
There you can single-step through microcode, see what is happening in
various registers and other fancy things.

![complete.png](doc/complete.png)

### Features
#### CPU
* 4-bit data bus
* 8-bit address bus, to address up to 256 memory locations
* Microcode ROM 16 instructions (128 x 25-bit)
  * 16 instruction, 8 steps per instruction, so 128 lines
  * per line 25 bits to control the hardware
* Microcode Stepper 8 steps based on 74161
* 74181 ALU (registers ACC,B)
* PC program counter register
* IR instruction register
* OUT output register (4-bit)
* OUT8 output register (8-bit)
* IN input port/register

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

## Opcodes
An opcode has width 4 bits. So we can have 16 different opcodes.

In following table:
* x means a 4-bit value [0 .. 0xF]
* adr means an 8-bit memory address [0 .. 0xFF]

| OpCode | Mnemnonic | Meaning                                          |
|--------|-----------|--------------------------------------------------|
| 0x     | NOP       | No Operation                                     |
| 1x     | LDI x     | Load immediatedly value x to ACC                 |
| 2x     | LDA adr   | Read from RAM address adr to ACC                 |
| 3x     | STA adr   | Store ACC to RAM address adr                     |
| 4x     | ADDI x    | Add immediatedly value x to ACC                  |
| 5x     | SUBI x    | Subtract immediatedly value x from ACC           |
| 6x     | JMP adr   | Jump to adr                                      |
| 7x     | JZ adr    | Jump to adr, if zero flag is set                 |
| 8x     | JC adr    | Jump to adr, if carry flag is set                |
| 9x     | MOV B,A   | Copy ACC to B register                           |
| Ax     | OUT8      | Copy value of ACC and B to OUT8 register (8-bit) |
| Bx     |           |                                                  |
| Cx     |           |                                                  |
| Dx     | IN        | Copy value of input bits to ACC                  |
| E0     | OUT       | copy value of ACC to OUT register (4-bit)        |
| F0     | HALT      | Halt CPU, stops any execution                    |

The following subsections contain simple programs to test.

## Code for the 4-bit CPU
Code can be filled into RAM on startup of simulation. Code is located in file
[programm.hex](programm.hex).

Run CPU by manually provide clock cycles clicking on the "CLOCK"
input (2 clicks mean a full clock cycle).
Or set some clock frequency for clock input, e.g. 5 Hz or
100 Hz.

### Addition "3+4=7":
```
v2.0 raw
13 44 E0 F0
```
Which means:
```
0x00: 0x13        LDI   3
0x01: 0x44        ADDI  4
0x02: 0xE0        OUT
0x03: 0xF0        HLT
```

### Subtraction "8-5=3"
```
v2.0 raw
18 53 E0 F0
```
Which means:
```
0x00: 0x18        LDI   8
0x01: 0x53        SUBI  3
0x02: 0xE0        OUT
0x03: 0xF0        HLT
```

### STA/LDA:
```
v2.0 raw
15 30 80 12 20 80 E0 F0
```

Which means:
```
0x00: 0x15        LDI   5
0x01: 0x30 0x80   STA   0x80    ; write to memory
0x03: 0x12        LDI   2
0x04: 0x20 0x80   LDA   0x80    ; read from memory
0x06: 0xE0        OUT
0x07: 0xF0        HLT
```

### JZ / JMP
```
v2.0 raw
15 E0 51 70 08 60 01 E0 F0
```
which translates to:
```
0x00:   0x15        LDI   5
0x01:   0xE0        OUT           ; start of loop
0x02:   0x51        SUBI  1       ; loop counter decrement
0x03:   0x70 0x08   JZ    0x08    ; We are finished
0x05:   0x60 0x01   JMP   0x01    ; jump back to start of loop
0x07:   0xE0        OUT
0x08:   0xF0        HLT
```

### JC / JMP
```
v2.0 raw
11 E0 43 80 09 60 01 1F E0 F0
```
which translates to:
```
0x00:   0x11        LDI   1
0x01:   0xE0        OUT           ; start of loop
0x02:   0x43        ADDI  3       ; loop counter decrement
0x03:   0x80 0x09   JC    0x09    ; We are finished
0x05:   0x60 0x01   JMP   0x01    ; jump back to start of loop
0x07:   0x1F        LDI   0xF     ; (dummy op to make sure JMP/JC wrere executed)
0x08:   0xE0        OUT
0x09:   0xF0        HLT
```

### IN / OUT
While OUT is already used in all examples above, IN is new.
IN reads from input port into register ACC.
It uses internally input register IN.

```
v2.0 raw
D0 E0 60 00
```
which translates to:
```
0x00: 0xD0          IN            ; read from input port to ACC
0x01: 0xE0          OUT           ; write ACC to output port
0x02: 0x60 0x00     JMP   0x00    ; start over
```

### MOV B,A
``` 
v2.0 raw
15 90 10 45 E0 F0
```
which translates to (some not very useful test code):
```
0x00: 0x15          LDI   5
0x01: 0x90          MOV   B,A     ; (in simulation, we see B becoming A)
0x02: 0x10          LDI   0     
0x03: 0x45          ADDI  5       ; (this overwrites B-value just copied)
0x04: 0xE0          OUT
0x05: 0xF0          HLT
```

### OUT8
Write 8 bit value from ACC and Register B content to OUT8 port.

```
v2.0 raw
13 90 15 A0 F0
```
which translates to:
```
0x00: 0x13          LDI   13    ; ACC := 3
0x01: 0x90          MOV   B,A   ; B := ACC (so B=3)
0x02: 0x15          LDI   15    ; ACC := 5
0x03: 0xA0          OUT8        ; write out ACC<<4+B to OUT8 port
0x04: 0xF0          HLT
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
* [OUT 4-bit output register](OUT_4bit.dig)
* [IN input port/register](IN.dig)
* [Address MUX](address-mux.dig)
* [CPU Flags](cpu-flags.dig)
* [OUT8 8-bit output register](OUT8.dig)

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
counter 0..7, only 3 bits go to output STEP8. 
A HEX display shows current step value.

![cpu-stepper.png](doc/cpu-stepper.png)

### CPU Microcode
The microcode uses 4 bit signal STEP8 from CPU Stepper  and
Opcode value (from IR) to create a 7-bit address into microcode
ROM. This ROM has 128 lines with 25-bit per line.

These lines are control lines for various hardware sections. Like
RAM_OE which is output enable signal for RAM.

![cpu-microcode.png](doc/cpu-microcode.png)

Digital allows to define ROM content, which is part of ROM object settings.

The address created is 4-bits from opcode, coming from IR. This is leading
part of address. The lower 3 bits are STEP8 signal from stepper. So we 
have 8 words (of 25-bit length) to do everything required for some Opcode.

Bit meanings (count starts with 0):
* 5: /B_LOAD
* 6: /OUT_LOAD
* 7: /ALU_OE

### PC
PC is 8-bit wide, created from two 4-bit latches 74161. 
It has an input PC_INC to increment PC by 1. Also an input /PC_LOAD,
to load an 8-bit address JMP_ADDR into PC.

Output PC_ADDR delivers current 8-bit address. This value is used by RAM.

![pc.png](doc/pc.png)

### IR
IR is an 8-bit register, created from two 74173 latches. By definition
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
ALU_M. It can execute 16 different functions s on A and B. The selection of function
is done by 4-bit input signal ALU_S. There is also a signal ALU_CN to enter a carry flag value
(for operations larger than 4-bit) and an output enable driver 74125 with signal 
/ALU_OE.

Output signals are 4-bit result value ALU_OUT. Also, a carry flag signal ALU_CARRY,
a signal ALU_ZERO if value in A is zero. For demonstrational purpose, we also
expose 4-bit values A and B.

74181 has strange interpretation of its ZERO pin. So, a different approach was used inside ALU
schematics to get the correct value "A=0". In fact, a 4 input NOR gate 7425 was used, connected
to A1..A3.

![alu.png](doc/alu.png)

### CPU Flag register
For ZERO (ACC is 0) and CARRY, we keep a flag register, created from a
7474 Dual FlipFlop.
Updating of flag values is controlled by control line FLAGS_LOAD. 
Input signals are ALU_ZERO and ALU_CARRY. 
Output signals are CARRY_FLAG and ZERO_FLAG.

The CPU flag register is used for opcodes JZ and JC.

![cpu-flags.png](doc/cpu-flags.png)

### RAM
RAM offers 256 lines (addresses) with 8-bit data. Address can be loaded from
DATA_IN or from PC_ADDR, based on ADD_SEL value. Two latches 74173 keep address
if loaded from DATA_IN, this 8-bit registeris called MAR, memory address
register. The selection is realized with 2 x 74157 Quad 2:1 multiplexers.

RAM value read is provided 8-bit wide at output RAM_OUT, controlled by RAM_OE.

Read/Write from/to RAM is controlled by RAM_WE signal.

![ram.png](doc/ram.png)

### OUT Register
A 74173 latch can hold a 4-bit value. Signal /OUT_LOAD controls loading of OUT
from data bus DBUS_IN. 

![out.png](doc/out.png)

### IN Register
74173 latch offers 4 input pins IN1-IN3. 
Signal /IN_OE controls putting the 4 bit value onto data bus.

![in.png](doc/in.png)

### OUT8 Register
Two 74173 latches offer 8 output pins, a complete byte.

Signal /OUT8_LOAD controls copying ACC as HI nibble and B as LO nibble
into OUT8 register.

![out8.png](doc/out8.png)


## Address MUX
To allow commands that read and write from/to RAM.
output address value is either a 8-bit value from RAM_OUT
or an 4-bit value from data bus with leading nibble set to
zero.

![address-mux.png](doc/address-mux.png)

### Microcode for different opcodes
Opcodes are executed in microcode steps. Three steps are usually always the same:
T0, T1 and the last step, called Tn:

| Step       | ROM Address | ROM value (hex) | Controls        | Meaning                 |
|------------|-------------|-----------------|-----------------|-------------------------|
| T0         | 0           | 000408          | RAM_OE, IR_LOAD | Fetch byte from RAM     |
| T1         | 1           | 000001          | PC_INC          | Increment PC            |
| T2..T[n-1] | 2..[n-1]    | ...             | ...             | Opcode specific actions |
| Tn         | 2           | 000001          | STEP_RST        | restart stepper         |

Below, the opcodes are described in detail. Detail means, what happens when at
control lines.

#### NOP

| Step | ROM Address | ROM value (hex) | Controls        | Meaning             |
|------|-------------|-----------------|-----------------|---------------------|
| T0   | 0           | 000408          | RAM_OE, IR_LOAD | Fetch byte from RAM |
| T1   | 1           | 000001          | PC_INC          | Increment PC        |
| T2   | 2           | 080000          | STEP_RST        | restart stepper     |  

#### LDI x

| Step | ROM Address | ROM value (hex) | Controls        | Meaning             |
|------|-------------|-----------------|-----------------|---------------------|
| T0   | 8           | 000408          | RAM_OE, IR_LOAD | Fetch byte from RAM |
| T1   | 9           | 000001          | PC_INC          | Increment PC        |
| T2   | A           | 000110          | IR_OE, ACC_LOAD | ACC := x            |
| T3   | B           | 080000          | STEP_RST        | restart stepper     |

#### ADDI x
In step T3, a plus operation is done inside ALU. ALU_S = 9 is function code to do plus
operation. We are in arithmetic mode.

| Step | ROM Address | ROM value (hex) | Controls                      | Meaning             |
|------|-------------|-----------------|-------------------------------|---------------------|
| T0   | 20          | 000408          | RAM_OE, IR_LOAD               | Fetch byte from RAM |
| T1   | 21          | 000001          | PC_INC                        | Increment PC        |
| T2   | 22          | 000120          | IR_OE, B_LOAD                 | B := x              |
| T3   | 23          | 252090          | ALU_S=9, CN, ALU_OE, ACC_LOAD | ACC := ACC + B      |
| T4   | 24          | 080000          | STEP_RST                      | restart stepper     |

#### SUBI x
In step T3, a minus operation is done inside ALU. ALU_S = 6 is function code to do minus
operation. We are in arithmetic mode.

| Step | ROM Address | ROM value (hex) | Controls                      | Meaning             |
|------|-------------|-----------------|-------------------------------|---------------------|
| T0   | 28          | 000408          | RAM_OE, IR_LOAD               | Fetch byte from RAM |
| T1   | 29          | 000001          | PC_INC                        | Increment PC        |
| T2   | 2A          | 000120          | IR_OE, B_LOAD                 | B := x              |
| T3   | 2B          | 20C090          | ALU_S=6, CN, ALU_M=0, ALU_CN=0, ALU_OE=1, ACC_LOAD | ACC := ACC - B |
| T4   | 2C          | 080000          | STEP_RST                      | restart stepper     |

#### OUT
Copy ACC to OUT register.

| Step | ROM Address | ROM value (hex) | Controls                       | Meaning             |
|------|-------------|-----------------|--------------------------------|---------------------|
| T0   | 70          | 000408          | RAM_OE, IR_LOAD                | Fetch byte from RAM |
| T1   | 71          | 000001          | PC_INC                         | Increment PC        |
| T2   | 72          | 03E0C0          | ALU_S=F, M=1, ALU_OE, OUT_LOAD | OUT := ACC          |
| T3   | 73          | 080000          | STEP_RST                       | restart stepper     |

#### IN
Reads from input port into ACC.

| Step | ROM Address | ROM value (hex) | Controls             | Meaning             |
|------|-------------|-----------------|----------------------|---------------------|
| T0   | 68          | 000408          | RAM_OE, IR_LOAD      | Fetch byte from RAM |
| T1   | 69          | 000001          | PC_INC               | Increment PC        |
| T2   | 6A          | 0x1000010       | ACC_LOAD=1, /IN_OE=1 | ACC := IN           |
| T3   | 6B          | 080000          | STEP_RST             | restart stepper     |

#### HLT
Halt CPU. Here, last step action is not, like usually, STEP_RST, which would just restart stepper
by zero. Here, we activate HALT line, which stops forwarding clock cycles to stepper.

Only switch off and on again will restart CPU. It would be nice to add some gates to 
make it possible to use RESET button to restart, but this is not done so far.

| Step | ROM Address | ROM value (hex) | Controls        | Meaning             |
|------|-------------|-----------------|-----------------|---------------------|
| T0   | 78          | 000408          | RAM_OE, IR_LOAD | Fetch byte from RAM |
| T1   | 79          | 000001          | PC_INC          | Increment PC        |
| T2   | 7A          | 100000          | HALT            | CPU stops           |

#### STA adr
MAR: memory address register. Teil der RAM Schaltung.

| Step | ROM Address | ROM value (hex) | Controls                                 | Meaning                                |
|------|-------------|-----------------|------------------------------------------|----------------------------------------|
| T0   | 18          | 000408          | RAM_OE, IR_LOAD                          | Fetch byte from RAM                    |
| T1   | 19          | 000001          | PC_INC                                   | Increment PC                           |
| T2   | 1A          | 000404          | RAM_OE, MAR_LOAD                         | MAR := [PC]; lade Adresswert ins MAR   |
| T3   | 1B          | 000001          | PC_INC                                   | Increment PC                           |
| T4   | 1C          | 03F880          | ADDR_SEL=1, RAM_WE, ALU_S=F, ALU_M=1,ALU_OE=1 | [MAR] := ACC, Schreibe von ACC über DBUS ins RAM |
| T5   | 1D          | 080000          | STEP_RST                                 | restart stepper                        |

#### LDA adr
MAR: memory address register. Teil der RAM Schaltung.

| Step | ROM Address | ROM value (hex) | Controls                                 | Meaning                                |
|------|-------------|-----------------|------------------------------------------|----------------------------------------|
| T0   | 10          | 000408          | RAM_OE, IR_LOAD                          | Fetch byte from RAM                    |
| T1   | 11          | 000001          | PC_INC                                   | Increment PC                           |
| T2   | 12          | 000404          | RAM_OE, MAR_LOAD                         | MAR := [PC]; lade Adresswert ins MAR   |
| T3   | 13          | 000001          | PC_INC                                   | Increment PC                           |
| T4   | 14          | 001610          | ADDR_SEL=1, RAM_OE, RAM_BUS_OE, ACC_LOAD | ACC := [MAR], Kopiere von RAM nach ACC |
| T5   | 15          | 080000          | STEP_RST                                 | restart stepper                        |

#### JMP adr
"JMP adr" will read jump adress from ram and set PC to that value. In next
CPU cycle, code at location adr is being executed.

| Step | ROM Address | ROM value (hex) | Controls           | Meaning                                    |
|------|-------------|-----------------|--------------------|--------------------------------------------|
| T0   | 30          | 000408          | RAM_OE, IR_LOAD    | Fetch byte from RAM                        |
| T1   | 31          | 000001          | PC_INC             | Increment PC                               |
| T2   | 32          | 000402          | RAM_OE=1,PC_LOAD=1 | PC := [RAM], load address from RAM into PC |
| T3   | 33          | 080000          | STEP_RST           | restart stepper                            |

#### JZ adr
We use additional control line COND_JZ, which means "we want to test zero flag of ALU".
Zero flag of ALU is provided at ALU output pin ALU_ZERO.

| Step | ROM Address | ROM value (hex) | Controls                      | Meaning                                                              |
|------|-------------|-----------------|-------------------------------|----------------------------------------------------------------------|
| T0   | 38          | 000408          | RAM_OE, IR_LOAD               | Fetch byte from RAM                                                  |
| T1   | 39          | 000001          | PC_INC                        | Increment PC                                                         |
| T2   | 3A          | 400401          | COND_JZ=1, RAM_OE=1, PC_INC=1 | if zero flag is set, then PC := [RAM], load address from RAM into PC |
| T3   | 3B          | 080000          | STEP_RST                      | restart stepper                                                      |

#### JC adr
We use additional control line COND_CN, which means "we want to test carry flag of ALU".
Zero flag of ALU is provided at ALU output pin ALU_CARRY.

| Step | ROM Address | ROM value (hex) | Controls                      | Meaning                                                              |
|------|-------------|-----------------|-------------------------------|----------------------------------------------------------------------|
| T0   | 38          | 000408          | RAM_OE, IR_LOAD               | Fetch byte from RAM                                                  |
| T1   | 39          | 000001          | PC_INC                        | Increment PC                                                         |
| T2   | 3A          | 400401          | COND_JC=1, RAM_OE=1, PC_INC=1 | if carry flag is set, then PC := [RAM], load address from RAM into PC |
| T3   | 3B          | 080000          | STEP_RST                      | restart stepper                                                      |

#### MOV B,A
Copy A value to B.
This is useful if we want to use opcode OUT8, which needs values in ACC and B.

| Step | ROM Address | ROM value (hex) | Controls        | Meaning             |
|------|-------------|-----------------|-----------------|---------------------|
| T0   | 48          | 000408          | RAM_OE, IR_LOAD | Fetch byte from RAM |
| T1   | 49          | 000001          | PC_INC          | Increment PC        |
| T2   | 4A          | 03E0A0          | LOAD_B, ACC_OE  | B := A              |
| T3   | 4B          | 080000          | STEP_RST        | restart stepper     |

#### OUT8
Copy ACC and B as HI- and LO-nibble to OUT8 port, result is 8-bit wide.

| Step | ROM Address | ROM value (hex) | Controls        | Meaning             |
|------|-------------|-----------------|-----------------|---------------------|
| T0   | 50          | 000408          | RAM_OE, IR_LOAD | Fetch byte from RAM |
| T1   | 51          | 000001          | PC_INC          | Increment PC        |
| T2   | 52          | 2000000         | OUT8_LOAD       | OUT8 := ACC<<4|B    |
| T3   | 53          | 080000          | STEP_RST        | restart stepper     |

## References
The code was created in heavy discussion with Gemini AI.

* *Digital* tool, https://github.com/hneemann/digital