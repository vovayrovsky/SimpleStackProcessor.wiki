# SSP architecture

## Common
There are two registers in SSP: SR and PC.

SR - stack register. It saves the top of the stack address.

PC - program counter. It saves present executing command address.

Program starts it's executing at 0x20 address. 

Stack starts at the penultimate memory address and grows into address decreasing direction.

## Command system
[1] - the top of the stack

[2] - under [1] element

mem [x] - memory element by x address

command_value - command word value

| instr | opcode | description                              | FPGA version support |
|-------|--------|------------------------------------------|:--------------------:|
| push  | 0x00   | push (command_value & 0x03FF) into stack |           +          |
| pop   | 0x01   | Extracts [1]                             |           +          |
| dup   | 0x02   | dublicates top of the stack              |           +          |
| swap  | 0x03   | swap two upper stack elements            |           +          |
| ftch  | 0x04   | push (mem[1])                            |           -          |
| ftcc  | 0x05   | push (mem[command_value & 0x03FF)        |           -          |
| jmp   | 0x10   | jmp ([1]);                               |           +          |
| je    | 0x11   | if ([1] == 0) jmp ([2]); [2] saves       |           -          |
| add   | 0x20   | push ([2] + [1])                         |           +          |
| sub   | 0x21   | push ([2] - [1])                         |           +          |
| mul   | 0x22   | push ([2] * [1])                         |           -          |
| div   | 0x23   | push ([2] / [1])                         |           -          |
| mov   | 0x30   | moves [2] by [1] address. Extracts [1]   |           +          |
| msr   | 0x31   | moves [1] into SR. Extracts [1]          |           +          |
| psr   | 0x32   | push SR                                  |           +          |
| ppc   | 0x33   | push PC                                  |           -          |
| wint  | 0x3e   | wait while wint_flag == 1                |           -          |
| hlt   | 0x3f   | stops the processor work                 |           +          |

## Push command format explonation

SSP works with 16-bit words. When the CPU loads word and starts it's executing CU takes 6 high bits to determine the command. In push command all others bits form pushing value.