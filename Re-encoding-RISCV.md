# Re-encoding RISC-V

RISC-V instruction encodings are not pretty. It is difficult to believe that they are optimal for hardware decoding. More so, they show a flagrant contempt for compiler writers, debuggers, validation, JITs, emulators, and generally people who have to look at the instruction bits. The below is an attempt at re-encoding rv32i without significantly changing it, while making it much more humane. It is intended to show what a mess the current ISA really is and how it could have been done better.

First, a quick summary of what we're dealing with. rv32i has supposedly 4 instruction formats. Realistically it's more like 7. For some reason it abuses the immediate value format in terrible ways. For example, the BEQ instruction is encoded as such:

    offset[12|10:5] src2 src1 func3 offset[11|4:1] 1 opcode

The offset immediate is in two parts, each of which must be split and interleaved. This is easy to do in hardware for one instruction, but there are so many variations of this, all of them inconsistent. A uniform approach must be easier, and is certainly easier to validate. For those of us dealing with these bits in software, the current approach is a disaster.

# Changes

I've made two significant changes to the ISA

## Added S bit
The S bit specifies the size of the register being operated on. (`s=0 32-bit, s=1 64-bit`). This replaces the need for many of the awkward 'W' instructions that exist throughout the ISA extensions. Instructions targeting 32-bit ops on 64-bit capable architectures will clear the top 32 bits of the destination register on writeback. This also makes 32-bit math available directly in rv64, which is more energy-efficient than forcing all operations to 64-bits. (Note: I absolutely do not care about rv128)

## Simpler Instruction Formats

This document replaces all of the instruction formats with just 3 new ones, I, R2, and R3. Encoding layout is maximally shared between formats, and all of the insane immediate formats are removed.

```
type I
imm(21)                             rs0(5), opcode(6)

type R2
imm(12)            rs1(5), func(4), rs0(5), opcode(6)

type R3
imm(7)     rs2(5), rs1(5), func(4), rs0(5), opcode(6)
```

# The instructions

## ALU REG

### Current
```
0000000 rs2 rs1 000 rd 0110011 ADD
0100000 rs2 rs1 000 rd 0110011 SUB
0000000 rs2 rs1 001 rd 0110011 SLL
0000000 rs2 rs1 010 rd 0110011 SLT
0000000 rs2 rs1 011 rd 0110011 SLTU
0000000 rs2 rs1 100 rd 0110011 XOR
0000000 rs2 rs1 101 rd 0110011 SRL
0100000 rs2 rs1 101 rd 0110011 SRA
0000000 rs2 rs1 110 rd 0110011 OR
0000000 rs2 rs1 111 rd 0110011 AND
```

### Revised
```
type=R3
opcode=s000000
func = ADD SUB AND OR XOR SLL SRL SRA SLT SLTU
imm(7) = sshift(rs2)
```

```
signed_shift(7) rs2 rs1 0000 rs0 s-00000 ADD
signed_shift(7) rs2 rs1 0001 rs0 s-00000 SUB
signed_shift(7) rs2 rs1 0010 rs0 s-00000 AND
signed_shift(7) rs2 rs1 0011 rs0 s-00000 OR
signed_shift(7) rs2 rs1 0100 rs0 s-00000 XOR
0               rs2 rs1 0101 rs0 s-00000 SLL
0               rs2 rs1 0110 rs0 s-00000 SRL
0               rs2 rs1 0111 rs0 s-00000 SRA
signed_shift(7) rs2 rs1 1000 rs0 s-00000 SLT
signed_shift(7) rs2 rs1 1001 rs0 s-00000 SLTU
```

### improvements
* Added 7 bit immediate shift value that is applied to rs2 in most instructions. The shift value is signed and can be negative, ranging between [-64,63]. Negative (right) shifts are sign extending for ADD, SUB, and SLT, non-extending for OR, XOR, and SLTU.
* 32-bit and 64-bit modes of each instruction with no loss of capability.

```
; ADD SUB AND OR XOR
rs0 = rs1 OP (rs2 << shift)

; SLL
rs0 = rs1 << rs2

; SRL
rs0 = rs1 >> rs2

; SRA
rs0 = sign_extend(rs1 >> rs2)

; STL
rs0 = rs1 < (rs2 << shift) ? 1 : 0
```

## ALU IMM

### Current
```
imm[11:0]       rs1 000 rd 0010011 ADDI
imm[11:0]       rs1 100 rd 0010011 XORI
imm[11:0]       rs1 110 rd 0010011 ORI 
imm[11:0]       rs1 111 rd 0010011 ANDI
0000000 shamt   rs1 001 rd 0010011 SLLI
0000000 shamt   rs1 101 rd 0010011 SRLI
0100000 shamt   rs1 101 rd 0010011 SRAI
imm[11:0]       rs1 010 rd 0010011 SLTI
imm[11:0]       rs1 011 rd 0010011 SLTIU
```

### Revised
```
type=R2
opcode=s00001
func = ADDI SUBI ANDI ORI XORI SLTI SLTIU
    imm(12) = uimm[11:0]
func = SLLI SRLI SRAI
    imm(12) = sshift(12)
```

```
imm[11:0]   rs1 0000 rs0 s-00001 ADDI
imm[11:0]   rs1 0001 rs0 s-00001 SUBI
imm[11:0]   rs1 0010 rs0 s-00001 ANDI
imm[11:0]   rs1 0011 rs0 s-00001 ORI
imm[11:0]   rs1 0100 rs0 s-00001 XORI
imm[11:0]   rs1 0101 rs0 s-00001 SLLI
imm[11:0]   rs1 0110 rs0 s-00001 SRLI
imm[11:0]   rs1 0111 rs0 s-00001 SRAI
imm[11:0]   rs1 1000 rs0 s-00001 SLTI
imm[11:0]   rs1 1001 rs0 s-00001 SLTIU
```

### Improvements
* Introduced SUBI instruction, allowing ADDI to use an unsigned immediate for more range.


## TEST AND BRANCH

### Current
```
imm[12|10:5]    rs2 rs1 000 imm[4:1|11] 1100011 BEQ
imm[12|10:5]    rs2 rs1 001 imm[4:1|11] 1100011 BNE
imm[12|10:5]    rs2 rs1 100 imm[4:1|11] 1100011 BLT
imm[12|10:5]    rs2 rs1 101 imm[4:1|11] 1100011 BGE
imm[12|10:5]    rs2 rs1 110 imm[4:1|11] 1100011 BLTU
imm[12|10:5]    rs2 rs1 111 imm[4:1|11] 1100011 BGEU
```

### Revised

```
type=R2
opcode=s00010
func=BEQ BNE BLT BGE BLTU BGEU
    imm(12) = simm[13:1]
```

```
imm[12:1]    rs2 0000 rs1 s-00010 BEQ
imm[12:1]    rs2 0001 rs1 s-00010 BNE
imm[12:1]    rs2 0010 rs1 s-00010 BLT
imm[12:1]    rs2 0011 rs1 s-00010 BGE
imm[12:1]    rs2 0100 rs1 s-00010 BLTU
imm[12:1]    rs2 0101 rs1 s-00010 BGEU
```

### Improvements
* Removed insane immediate encoding
* 32-bit comparisons now available in 64-bit mode


## LOAD-STORE
### Current

```
imm[11:0]       rs1 000 rd 0000011 LB
imm[11:0]       rs1 001 rd 0000011 LH
imm[11:0]       rs1 010 rd 0000011 LW
imm[11:0]       rs1 100 rd 0000011 LBU
imm[11:0]       rs1 101 rd 0000011 LHU

imm[11:5]       rs2 rs1 000 imm[4:0] 0100011 SB
imm[11:5]       rs2 rs1 001 imm[4:0] 0100011 SH
imm[11:5]       rs2 rs1 010 imm[4:0] 0100011 SW
```

### Revised

```
type=R2
opcode=s00011
func=LB LH LW LD LBU LHU LWU SB SH SW SD
imm(12) = imm[11:0]
```

```
imm[11:0]      rs1 0000 rs0 s-00011 LB
imm[12:1]      rs1 0001 rs0 s-00011 LH
imm[13:2]      rs1 0010 rs0 s-00011 LW
imm[14:3]      rs1 0011 rs0 1-00011 LD  ; rv64i
imm[11:0]      rs1 0100 rs0 s-00011 LBU
imm[12:1]      rs1 0101 rs0 s-00011 LHU
imm[13:2]      rs1 0110 rs0 1-00011 LWU ; rv64i
imm[11:0]      rs1 1000 rs0 s-00011 SB
imm[12:1]      rs1 1001 rs0 s-00011 SH
imm[13:2]      rs1 1010 rs0 s-00011 SW
imm[14:3]      rs1 1011 rs0 1-00011 SD ; rv64i
```

### Improvements
* Scaled immediate offset for load and store size. Unaligned accesses still possible but require unaligned base pointer.
* Same instruction format for loads and stores, sharing address computation logic


## IMMEDIATE GENERATION

### Current
```
imm[31:12]  rd  0110111 LUI
imm[31:12]  rd  0010111 AUIPC
```

### Revised

```
type=I
opcode=s00100 LUI
opcode=s00101 AIUPC
imm(21) = imm[31:13]
```

```
imm[31:13]      rs0 s-00100 LUI
imm[31:13]      rs0 s-00101 AIUPC
```

### Improvements
* immediate grows from 20 to 21 bits.


## JUMP AND LINK

```
imm[20|10:1|11|19:12]   rd  1101111 JAL
imm[11:0]       rs1 000 rd  1100111 JALR
```

### Revised
```
type=I
    opcode=s01000 JAL
    imm(21) = simm[22:1]
type=R2
    opcode=s01001 JALR
    func=JALR
    imm(12) = imm[11:0]
```

```
imm[22:1]            rs0 s-00110 JAL
imm[13:1]   rs1 0000 rs0 s-00111 JALR
```

### Improvements
* JAL immediate, just look at it.
* JALR immediate grows by one bit, is shifted by one.
