# Day 1 - Introduction to RISC-V ISA and GNU Compiler Toolchain
## Lab 1: C programme to calculate the sum of 1 to n 

The C programe on gedit text editor:

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_09_12_2026_20_34_14" src="https://github.com/user-attachments/assets/d067d21d-b028-461c-b7e4-844d56f42a21" />

**Compilation and Execution using GCC:**

```bash
gcc sum1ton.c
./a.out
```

**Results:**

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_09_12_2026_20_43_47" src="https://github.com/user-attachments/assets/b8c471ff-d285-4bfa-b79f-90b3e4879c8c" />

The program was tested for N = 5, 11 and 100, producing the expected results of 15, 66 and 5050, respectively.

## Lab 2: Compilation using RISC-V GCC

The C program was cross-compiled using the RISC-V GCC toolchain.

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```
The generated file can be verified using: 
```bash
ls -ltr
```
<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_10_12_2026_17_10_37" src="https://github.com/user-attachments/assets/11e805c6-ca9b-4141-97a9-2c79ee150eec" />

To see the assembly code for the given C program:
The objdump tool is used to disassemble the executable and view the corresponding RISC-V assembly instructions.

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_10_12_2026_17_10_03" src="https://github.com/user-attachments/assets/2432bca9-e99f-4c54-8943-be5ad5769c3c" />

This has 15 instructions in the main section.

Now, we will change the code to:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

Her we changed the Compiler Optimisation-
The program is compiled using two different optimisation flags:

-O1: Performs basic compiler optimisation.

-Ofast: Performs more aggressive optimisation to improve execution performance.

The assembly code generated using both optimisation levels is compared to observe changes in the instruction count and instruction sequence.

<img width="1848" height="992" alt="image" src="https://github.com/user-attachments/assets/0d753b98-9a68-478c-9deb-49eec74e5639" />

With the optimisation level changed from -O1 to -Ofast, the number of assembly instructions in the main function decreased from 15 to 12, resulting in a 20% reduction in instruction count.

## Lab 3: Execution using Spike Simulator

Spike is a RISC-V instruction set simulator used to execute RISC-V machine code without requiring physical RISC-V hardware.
We run the C program with the RISC-V compiler using the following command:
```bash
spike pk sum1ton.o
```
Here, pk refers to the Proxy Kernel, which provides the execution environment required by the program.

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_10_12_2026_17_39_24" src="https://github.com/user-attachments/assets/e90cd18f-f300-4319-896e-fe20e57c9ef8" />

The outputs obtained using native GCC and the Spike simulator are compared. Both return a sum of 5050 for N = 100, verifying the correct execution of the program using the RISC-V instruction set.

**Debugging using Spike**

Spike provides an interactive debugging mode that allows line by line execution of RISC-V instructions and inspection of register values.
```bash
spike -d pk sum1ton.o
```
The following commands are used during debugging:

| Command | Description |
|---|---|
| `until pc 0 100b0` | Runs the program until the starting address of the main function. |
| `reg 0 a2` | Displays the contents of register a2 in core 0. |
| Enter | Executes the next instruction. |
| `q` | Exits the debugger. |

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_10_12_2026_18_57_21" src="https://github.com/user-attachments/assets/f6b34673-24e0-47b7-a533-95bfcc7aaf57" />

*refer to the assembly code for `-Ofast` in Lab 2 to see the instructions executed*

Initially, the value stored in register `a2` is `0x0`.
After executing the instruction:
`lui a2, 0x1`
The register value changes to `0x1000` (4096 in decimal).
The subsequent instruction:
`addi a2, a2, 954`
adds 954 to the register value, resulting in 5050,
which is the expected sum.

This demonstrates how individual RISC-V instructions affect register values and how compiler optimization eliminates the loop in this program.

## Lab 4: Signed and Unsigned Integers

The objective of this lab is to understand the range of values that can be represented using signed and unsigned
integers in a 64-bit RISC-V architecture.

### Unsigned Integers
For an unsigned 64-bit doubleword, the range is from 0 to 2^64 - 1.

**Compilation and Execution**

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_10_12_2026_23_00_19" src="https://github.com/user-attachments/assets/20e972f2-911d-405b-9061-ef5706c7271e" />

The C program is compiled using the RISC-V GCC compiler and executed using the Spike simulator.

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o uhighest.o uhighest.c
spike pk uhighest.o
```
<img width="1920" height="1042" alt="LAB_4_2" src="https://github.com/user-attachments/assets/73334e85-a15c-4ab3-bbaa-859bdb54dd2a" />

### Signed Integers
For an signed 64-bit integer, the range is from 0 to 2^63 - 1 for positive numbers and -1 to (-2^63) for negative numbers.

**Compilation and Execution**

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_10_12_2026_22_56_29" src="https://github.com/user-attachments/assets/52091f34-07cf-4254-b346-6e533d452204" />

<img width="1920" height="1042" alt="VirtualBox_vsdworkshop_10_12_2026_22_56_03" src="https://github.com/user-attachments/assets/423862e7-794a-497e-b317-7bf97d8a0198" />

### Results and Observations

| Data Type | Minimum Value | Maximum Value |
|---|---:|---:|
| Unsigned 64-bit integer | 0 | 18446744073709551615 |
| Unsigned 100-bit integer | 0 | 18446744073709551615* | 
| Signed 64-bit integer | -9223372036854775808 | 9223372036854775807 |

**Shows that even if no. of bits is exceeded max. limit for representation is fixed.*

The results obtained using the Spike simulator agree with the theoretical ranges of signed and unsigned integers.
