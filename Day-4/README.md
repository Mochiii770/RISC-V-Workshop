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


```verilog
\m4_TLV_version 1d: tl-x.org
\SV
   // This code can be found in: https://github.com/stevehoover/RISC-V_MYTH_Workshop
   
   m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
   m4_makerchip_module   // (Expanded in Nav-TLV pane.)
\TLV

   // /====================\
   // | Sum 1 to 9 Program |
   // \====================/
   //
   // Program for MYTH Workshop to test RV32I
   // Add 1,2,3,...,9 (in that order).
   //
   // Regs:
   //  r10 (a0): In: 0, Out: final sum
   //  r12 (a2): 10
   //  r13 (a3): 1..10
   //  r14 (a4): Sum
   // 
   // External to function:
   m4_asm(ADD, r10, r0, r0)             // Initialize r10 (a0) to 0.
   // Function:
   m4_asm(ADD, r14, r10, r0)            // Initialize sum register a4 with 0x0
   m4_asm(ADDI, r12, r10, 1010)         // Store count of 10 in register a2.
   m4_asm(ADD, r13, r10, r0)            // Initialize intermediate sum register a3 with 0
   // Loop:
   m4_asm(ADD, r14, r13, r14)           // Incremental addition
   m4_asm(ADDI, r13, r13, 1)            // Increment intermediate register by 1
   m4_asm(BLT, r13, r12, 1111111111000) // If a3 is less than a2, branch to label named <loop>
   m4_asm(ADD, r10, r14, r0)            // Store final result to register a0 so that it can be read by main program
   
   // Optional:
   // m4_asm(JAL, r7, 00000000000000000000) // Done. Jump to itself (infinite loop). (Up to 20-bit signed immediate plus implicit 0 bit (unlike JALR) provides byte address; last immediate bit should also be 0)
   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   |cpu
      @0
         $reset = *reset;
         $pc[31:0] = >>1$reset ? 0 : (>>1$pc[31:0] + 32'd4);
         $imem_rd_en = !$reset;
         $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];
      @1 
         $instr[31:0] = $imem_rd_data;
         //DECODE INSTRUCTION TYPE
         $is_i_instr = $instr[6:2] ==? 5'b0000x || 
                       $instr[6:2] ==? 5'b001x0 || 
                       $instr[6:2] ==? 5'b11001;
         $is_r_instr = $instr[6:2] ==? 5'b011x0 || 
                       $instr[6:2] ==? 5'b01011 || 
                       $instr[6:2] ==? 5'b10100;
         $is_s_instr = $instr[6:2] ==? 5'b0100x;
         $is_b_instr = $instr[6:2] ==? 5'b11000;
         $is_j_instr = $instr[6:2] ==? 5'b11011; 
         $is_u_instr = $instr[6:2] ==? 5'b0x101; 
         //DECODE INSTRUCTION IMMEDIATES
         $imm[31:0] = $is_i_instr ? {{21{$instr[31]}}, $instr[30:20]}:
                      $is_s_instr ? {{21{$instr[31]}}, $instr[30:25], $instr[11:7]}:
                      $is_b_instr ? {{20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0}:
                      $is_u_instr ? {$instr[31:20], $instr[19:12], 12'b0}:
                      $is_j_instr ? {{12{$instr[31]}}, $instr[19:12],$instr[20], $instr[30:21], 1'b0} : 32'b0 ;
         //DECODE OTHER INSTRUCTION FIELDS (improved)
         $funct3_valid = $is_i_instr || $is_s_instr || $is_b_instr || $is_r_instr;
         ?$funct3_valid
            $funct3[2:0] = $instr[14:12];
         $rs2_valid = $is_s_instr || $is_b_instr || $is_r_instr;
         ?$rs2_valid
            $rs2[4:0] = $instr[24:20];
         $rs1_valid = $is_i_instr || $is_s_instr || $is_b_instr || $is_r_instr;
         ?$rs1_valid
            $rs1[4:0] = $instr[19:15];
         $rd_valid = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;
         ?$rd_valid
            $rd[4:0] = $instr[11:7];
         $funct7_valid = $is_r_instr;
         ?$funct7_valid
            $funct7[6:0] = $instr[31:25];
         $opcode[6:0] = $instr[6:0];
         //DECODE ACTUAL INSTRUCTIONS
         $dec_bits[10:0] = {$funct7[5] , $funct3, $opcode};
         $is_beq = $dec_bits ==? 11'bx_000_1100011;
         $is_bne = $dec_bits ==? 11'bx_001_1100011;
         $is_blt = $dec_bits ==? 11'bx_100_1100011;
         $is_bge = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu = $dec_bits ==? 11'bx_111_1100011;
         $is_addi = $dec_bits ==? 11'bx_000_0010011;
         $is_add = $dec_bits ==? 11'b0_000_0110011;

         //REGISTER FILE INPUTS AND OUTPUTS
         $rf_wr_en = ($rd[4:0] == 5'b0) ? 1'b0 : $rd_valid;
         $rf_wr_index[4:0] = $rd[4:0];
         $rf_wr_data[31:0] = $result[31:0];
         $rf_rd_en1 = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1[4:0];
         $rf_rd_en2 = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2[4:0];

         $src1_value[31:0] = $rf_rd_data1;
         $src2_value[31:0] = $rf_rd_data2;
         //ALU RESULTS
         $result[31:0] = $is_addi ? $src1_value + $imm :
                              ($is_add ? $src1_value + $src2_value : 32'bx);
         //BRANCH INSTRUCTIONS
         
         $taken_br = $is_beq ? $src1_value == $src2_value : 
                        $is_bne ? $src1_value != $src2_value : 
                           $is_bltu ? $src1_value < $src2_value : 
                              $is_bgeu ? $src1_value >= $src2_value : 
                                 $is_blt ? ($src1_value < $src2_value)^($src1_value[31] != $src2_value[31]) :
                                    $is_bge ? ($src1_value >= $src2_value)^($src1_value[31] != $src2_value[31]) :
                                       1'b0;
         
      // Note: Because of the magic we are using for visualisation, if visualisation is enabled below,
      //       be sure to avoid having unassigned signals (which you might be using for random inputs)
      //       other than those specifically expected in the labs. You'll get strange errors for these.

   
   // Assert these to end simulation (before Makerchip cycle limit).
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
   
   // Macro instantiations for:
   //  o instruction memory
   //  o register file
   //  o data memory
   //  o CPU visualization
   |cpu
      m4+imem(@1)    // Args: (read stage)
      m4+rf(@1, @1)  // Args: (read stage, write stage) - if equal, no register bypass is required
      //m4+dmem(@4)    // Args: (read/write stage)
   m4+cpu_viz(@4)    // For visualisation, argument should be at least equal to the last stage of CPU logic. @4 would work for all labs.
\SV
   endmodule
```
