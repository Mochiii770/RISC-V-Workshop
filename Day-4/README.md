# Day 4: Basic RISC-V CPU micro-architecture
## Fetch and Decode
### Lab 1: Program Counter (PC)

Implemented a 32-bit program counter that increments by 4 every clock cycle, since each instruction occupies 4 bytes. The PC is initialized to zero during reset.

```verilog
|cpu
   @0
      $reset = *reset;
      $pc[31:0] = >>1$reset ? 0 : (>>1$pc[31:0] + 32'd4);
```
<img width="1917" height="997" alt="Screenshot 2026-12-14 190402" src="https://github.com/user-attachments/assets/17b977ad-6673-4153-b063-59fd1e7ef1c6" />
<img width="1872" height="338" alt="Screenshot 2026-12-14 190551" src="https://github.com/user-attachments/assets/9e1a4e76-882f-40ca-8783-34880c75b54b" />


### Lab-2: Instruction Fetch

Connected the program counter to the instruction memory interface to fetch instructions.

- Read enable is active after reset.
- The two least significant bits of the PC are excluded to convert the byte address into an instruction memory index.
- The fetched 32-bit instruction is available at stage `@1`.

### Simulation Results

<img width="1917" height="997" alt="Screenshot 2026-12-14 194801" src="https://github.com/user-attachments/assets/d5f06b06-7aaa-4f56-a54c-68f713701d21" />
<img width="1901" height="417" alt="Screenshot 2026-12-14 194714" src="https://github.com/user-attachments/assets/b8ffb22d-b66e-4cc8-bdc9-5c23c5f53b05" />


### Lab-3: Instruction Type Decode

The instruction type is identified using bits `[6:2]` of the fetched instruction. Wildcard equality (`==?`) is used to compare opcode patterns containing don't-care bits.

<img width="1405" height="732" alt="Screenshot 2026-12-14 222527" src="https://github.com/user-attachments/assets/ad6db93d-6cd9-45cc-bd6a-510708d70e3a" />

### Simulation Results

<img width="1917" height="992" alt="Screenshot 2026-12-14 223609" src="https://github.com/user-attachments/assets/e406c8dc-ca7d-4d45-8854-ff4963800d50" />
<img width="1847" height="977" alt="Screenshot 2026-12-14 223650" src="https://github.com/user-attachments/assets/067e4d5b-d0c3-404b-a6e3-b039876b328a" />


### Lab-4: Instruction Immediate Decode

The immediate value is reconstructed according to the instruction format. Concatenation, replication and sign extension are used to obtain a 32-bit immediate.

<img width="1231" height="712" alt="Screenshot 2026-12-14 224540" src="https://github.com/user-attachments/assets/b00fe444-1e55-4487-8fdf-9796ec8f4eca" />


### Simulation Results

<img width="1917" height="1001" alt="Screenshot 2026-12-15 012218" src="https://github.com/user-attachments/assets/cdd1404c-7cd1-48ea-8100-9362f087ec8f" />
<img width="1852" height="961" alt="Screenshot 2026-12-15 011713" src="https://github.com/user-attachments/assets/117225ad-d892-4d31-a2f5-c577370c6fb1" />


### Lab-5: Instruction Field Decode

Extracted the register addresses, function fields and opcode from the 32-bit instruction.

<img width="1467" height="786" alt="Screenshot 2026-12-15 012342" src="https://github.com/user-attachments/assets/ab29ec9b-0c5d-4d11-9b1d-59707915be42" />

| Field | Instruction bits | Width |
|---|---|---:|
| funct7 | [31:25] | 7 |
| rs2 | [24:20] | 5 |
| rs1 | [19:15] | 5 |
| funct3 | [14:12] | 3 |
| rd | [11:7] | 5 |
| opcode | [6:0] | 7 |

### Simulation Results

<img width="1916" height="988" alt="Screenshot 2026-12-15 014308" src="https://github.com/user-attachments/assets/4fef41a5-3644-4e33-9467-01819ac0271f" />
<img width="1832" height="977" alt="Screenshot 2026-12-15 014353" src="https://github.com/user-attachments/assets/79386432-6182-4d4d-b624-44b21ae566f4" />


### Lab-6: Instruction Field Decode with Validity

Improved the instruction field decoder using TL-Verilog `when` conditions. Each field is marked valid only for the instruction formats in which it is required.

### Simulation Results

<img width="1916" height="981" alt="Screenshot 2026-12-15 021206" src="https://github.com/user-attachments/assets/6ff9af39-5726-48cd-b545-e9831cb2ef42" />
<img width="1855" height="962" alt="Screenshot 2026-12-15 021253" src="https://github.com/user-attachments/assets/9b5a11d1-e40d-4181-af40-52bc890fb694" />
<img width="1852" height="962" alt="Screenshot 2026-12-15 021336" src="https://github.com/user-attachments/assets/f8d8ec1b-e37b-4b57-8033-a56f7e43e5b4" />


### Lab-7: Actual Instruction Decode

Implemented decoding for eight RISC-V instructions by combining the opcode, funct3 and bit 5 of funct7 into an 11-bit decoding signal.

<img width="952" height="662" alt="image" src="https://github.com/user-attachments/assets/a4a13813-1ee3-4a0f-9a81-0ee3df18fab2" />

| Instruction | Operation |
|---|---|
| BEQ | Branch if equal |
| BNE | Branch if not equal |
| BLT | Branch if less than (signed) |
| BGE | Branch if greater than or equal (signed) |
| BLTU | Branch if less than (unsigned) |
| BGEU | Branch if greater than or equal (unsigned) |
| ADDI | Add immediate |
| ADD | Add registers |

### Simulation Results

<img width="1917" height="985" alt="Screenshot 2026-12-15 023222" src="https://github.com/user-attachments/assets/d08719c5-290d-471a-9f92-503a03ae603d" />
<img width="1847" height="975" alt="Screenshot 2026-12-15 023402" src="https://github.com/user-attachments/assets/12870824-753c-4590-b0a6-5b6bc5efbc32" />
<img width="1847" height="977" alt="Screenshot 2026-12-15 023415" src="https://github.com/user-attachments/assets/ac670012-243c-40f7-b04d-6868ac3b6c0f" />
