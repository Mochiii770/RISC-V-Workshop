# Day 5 — Pipelined RISC-V CPU

## Pipelining the CPU

Pipelining improves processor throughput by dividing instruction execution into multiple stages, allowing different instructions to be processed simultaneously.

### Lab 1: Three-Cycle Validity

A validity signal is generated to allow a valid instruction once every three clock cycles. This provides sufficient time for an instruction to complete execution 
before the next valid instruction enters the pipeline.

The validity signal repeats every three cycles after reset.

<img width="1840" height="962" alt="Screenshot 2026-12-16 015513" src="https://github.com/user-attachments/assets/08486d50-9b16-4a72-a181-d0ca2103e9c7" />
<img width="1600" height="615" alt="Screenshot 2026-12-16 024713" src="https://github.com/user-attachments/assets/f94e6b4d-c916-4f7a-a551-54f77a0ec3f8" />


### Lab 2: Three-Cycle RISC-V CPU

The PC logic and register file write enable are modified to support three-cycle instruction execution.

```verilog
$pc[31:0] = >>3$reset ? 0 :
            >>3$valid_taken_br ? >>3$br_tgt_pc :
            (>>3$pc[31:0] + 32'd4);

$valid_taken_br = $valid && $taken_br;

$rf_wr_en = ($rd[4:0] == 5'b0) ? 1'b0 :
            $rd_valid && $valid;
```

The validity signal ensures that only valid instructions can modify the register file or redirect the PC.
<img width="1842" height="971" alt="Screenshot 2026-12-16 023951" src="https://github.com/user-attachments/assets/6ba274d2-a588-49c8-99bc-e8826e7ba90b" />

### Lab 3: Partitioning the Pipeline

The CPU logic is distributed across multiple pipeline stages.

| Stage | Operations |
|-------|------------|
| @0 | PC generation and instruction memory addressing |
| @1 | Instruction fetch and decode |
| @2 | Register file read and branch target calculation |
| @3 | ALU operations, branch decision and register file write |

The instruction memory and register file macros are updated accordingly.

```verilog
m4+imem(@1)
m4+rf(@2, @3)
m4+cpu_viz(@4)
```

This partitions instruction execution into smaller stages, reducing the amount of combinational logic within each stage.

<img width="1430" height="311" alt="Screenshot 2026-12-16 031835" src="https://github.com/user-attachments/assets/77e456e3-63b3-4abf-a722-8d2a7cf5be07" />
<img width="721" height="833" alt="Screenshot 2026-12-16 031946" src="https://github.com/user-attachments/assets/8365ea94-e669-45b7-ba4d-6911f97e90de" />
<img width="1611" height="581" alt="Screenshot 2026-12-16 032002" src="https://github.com/user-attachments/assets/00d8a498-2c8a-44e0-92cc-f931add163c0" />
<img width="1911" height="922" alt="Screenshot 2026-12-16 032323" src="https://github.com/user-attachments/assets/a7f4c61f-275b-445e-bc52-0f359793202e" />


## Solutions to Pipeline Hazards

Pipeline hazards occur when dependencies between instructions or changes in control flow interfere with normal instruction execution.

### Lab 4: Register File Bypassing

Register file bypassing is implemented to resolve read-after-write (RAW) data hazards.
If the source register of the current instruction matches the destination register of the preceding instruction and register writing is enabled, 
the previous ALU result is forwarded directly.
This allows dependent instructions to access updated register values without waiting for register file to write.

<img width="1248" height="342" alt="Screenshot 2026-12-16 035234" src="https://github.com/user-attachments/assets/98ba4b60-52cb-46e1-b69d-e92f8033639a" />

### Lab 5: Branches

The PC is modified to increment every clock cycle instead of every three cycles.

<img width="997" height="322" alt="Screenshot 2026-12-16 041105" src="https://github.com/user-attachments/assets/a845e4b8-8a84-4be9-b579-dd1e00a87044" />

Since the branch decision is made at @3, two subsequent instructions may be incorrectly fetched when a branch is taken.
These instructions are invalidated using the following logic at @3:

<img width="1147" height="662" alt="Screenshot 2026-12-16 045732" src="https://github.com/user-attachments/assets/791872d9-772a-40f2-ad7b-6b9cb1cb8911" />

Invalid instructions are prevented from modifying the register file or redirecting the PC. This resolves control hazards while allowing normal instructions to enter the pipeline every clock cycle.

### Lab 6: Complete Instruction Decode

The instruction decoder is extended to identify the remaining RV32I instructions, excluding FENCE, ECALL and EBREAK.

<img width="642" height="945" alt="Screenshot 2026-12-16 052308" src="https://github.com/user-attachments/assets/ca0a45fa-745c-47c5-962e-902f920532f6" />

### Lab 7: Complete ALU

The ALU is extended to support additional arithmetic, logical, shift and comparison operations.

The implemented operations include:

- Arithmetic: ADD, ADDI, SUB
- Logical: AND, ANDI, OR, ORI, XOR, XORI
- Shift: SLL, SLLI, SRL, SRLI, SRA, SRAI
- Comparison: SLT, SLTI, SLTU, SLTIU
- Upper immediate: LUI, AUIPC
- Return address calculation: JAL, JALR

Intermediate signals are generated for unsigned comparisons.

<img width="1917" height="985" alt="Screenshot 2026-12-16 052735" src="https://github.com/user-attachments/assets/4f59d917-d0e2-4d1b-81ee-2fd40124dfcc" />

The ALU now supports a wider range of RV32I instructions. Load/store execution and jump target redirection are yet to be implemented.

## Load/Store Instructions and Completing RISC-V CPU

### Lab 8: Redirect Loads

Implemented load redirection to handle data hazards caused by the additional pipeline stages required for memory access.
- Defined `$valid_load` to identify valid load instructions.
- Invalidated the two instruction slots following a valid load.
- Modified the PC logic to redirect execution to the instruction immediately following the load.

<img width="1470" height="637" alt="Screenshot 2026-12-16 171100" src="https://github.com/user-attachments/assets/62059560-c135-4788-a68a-7765feaefca8" />
<img width="1476" height="517" alt="Screenshot 2026-12-16 171200" src="https://github.com/user-attachments/assets/648a7a48-6031-4e93-a6a9-168811cc983b" />


### Lab 9: Load Data

Modified the ALU and register file write-back logic to support load and store instructions.
<img width="1917" height="981" alt="Screenshot 2026-12-16 175928" src="https://github.com/user-attachments/assets/f55aa5b4-b4fb-4761-8539-21ecfeb8591a" />


### Lab 10: Data Memory Implementation

Enabled the provided data memory module using `m4+dmem(@4)`.
- Connected the memory read and write enable signals.
- Used address bits `[5:2]` to select one of the 16 memory entries.

<img width="1917" height="942" alt="Screenshot 2026-12-16 182308" src="https://github.com/user-attachments/assets/b9d44935-8c94-431c-9cd2-4913685ed0e2" />

### Lab 11: Load/Store in Program

Modified the summation test program to store the final result in data memory and retrieve it into register x15.

```verilog
m4_asm(SW, r0, r10, 100)
m4_asm(LW, r15, r0, 100)
```
Updated the testbench passing condition to verify the result in x15.

<img width="735" height="602" alt="Screenshot 2026-12-16 202118" src="https://github.com/user-attachments/assets/7c9af5f5-d319-43fb-a099-0f3ed1646b88" />
<img width="1016" height="183" alt="Screenshot 2026-12-16 202130" src="https://github.com/user-attachments/assets/71b3b36a-65f7-45b8-b24d-3e67360a6519" />
<img width="1917" height="927" alt="Screenshot 2026-12-16 182924" src="https://github.com/user-attachments/assets/28bb49f0-3344-4b68-932f-e195ff771f8b" />

The simulation passed successfully, with the expected result of 45 (0x2D).

### Lab 12: Jump Instructions

Implemented unconditional jump instructions JAL and JALR.
- Defined `$is_jump` and `$valid_jump` signals.
- Invalidated the two instruction slots following a valid jump.
- Used the existing branch target calculation for JAL.
- Calculated the JALR target using `rs1 + imm`.
- Modified the PC selection logic to support both jump instructions.
- Retained `PC + 4` as the return address written to the destination register.

<img width="1087" height="311" alt="Screenshot 2026-12-16 194641" src="https://github.com/user-attachments/assets/15b5824f-08fa-4a43-9673-9a482289db6d" />
<img width="1042" height="447" alt="image" src="https://github.com/user-attachments/assets/817ae21d-bdbb-49ae-b0a7-7dab6111e1ad" />
<img width="1792" height="605" alt="image" src="https://github.com/user-attachments/assets/3c2601dc-8faf-4783-9b0b-a53dca6acae5" />


## Final Simulation and Verification

The completed pipelined RISC-V CPU was simulated in Makerchip.
The final simulation and waveforms demonstrated:
- Instruction fetch and decoding.
- Pipelined execution and register file operations.
- Branch redirection and hazard handling.
- Successful summation of integers from 1 to 9.
- Data memory store and load operations.
- Delayed load write-back into x15.
- JAL redirection and invalidation of subsequent instruction slots.

The expected final result of 45 (0x2D) was successfully obtained.

<img width="615" height="876" alt="Screenshot 2026-12-16 195121" src="https://github.com/user-attachments/assets/f6036c23-2629-4d10-b964-bd37acfbc5f3" />
<img width="1841" height="967" alt="Screenshot 2026-12-16 195721" src="https://github.com/user-attachments/assets/3f4318e9-33cf-4d15-b1cb-bd321e0e85bf" />
<img width="1837" height="971" alt="Screenshot 2026-12-16 195707" src="https://github.com/user-attachments/assets/7ab62a8c-cb68-43ef-b208-5a65526f63ef" />
<img width="1842" height="975" alt="Screenshot 2026-12-16 195603" src="https://github.com/user-attachments/assets/5411c8b6-30b9-45d8-b74c-7226fba9ad0e" />
