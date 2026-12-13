# Day 3: Digital Logic using TL-Verilog and Makerchip

## Lab 1: Combinational Logic

Implemented basic logic gates, arithmetic operations and multiplexers using TL-Verilog in the Makerchip IDE. The functionality of each circuit was observed using the generated logic diagrams and simulation waveforms.

### 1. Basic Logic Gates

**Inverter (NOT Gate)**
```verilog
$out = !$in1;
```
<img width="1912" height="953" alt="Screenshot 2026-12-11 162021" src="https://github.com/user-attachments/assets/0381fbfb-d146-433b-bcc4-1e4b062946eb" />


**AND Gate**
```verilog
$out = $in1 && $in2;
```
<img width="1917" height="946" alt="Screenshot 2026-12-11 162952" src="https://github.com/user-attachments/assets/0946a162-3573-4fa4-acca-05a23f101511" />


**OR Gate**
```verilog
$out = $in1 || $in2;
```
<img width="1917" height="942" alt="Screenshot 2026-12-11 162926" src="https://github.com/user-attachments/assets/0887b528-7b19-4f8a-b548-580dd49fec09" />


**XOR Gate**
```verilog
$out = $in1 ^ $in2;
```
<img width="1911" height="877" alt="Screenshot 2026-12-11 162843" src="https://github.com/user-attachments/assets/b7773886-f5ac-41af-a1c1-e6fcaac8c391" />

**NAND Gate**
```verilog
$out = !($in1 && $in2);
```
<img width="1917" height="942" alt="Screenshot 2026-12-11 162624" src="https://github.com/user-attachments/assets/d2486eb9-2a28-4afd-bbfd-b5f84294353c" />

**NOR Gate**
```verilog
$out = !($in1 || $in2);
```
<img width="1917" height="992" alt="Screenshot 2026-12-11 171735" src="https://github.com/user-attachments/assets/3c2d422b-6fab-4774-98f6-7b0d05e767d3" />

The logic gates were simulated using randomly generated single-bit inputs.

### 2. Arithmetic Operations using Vectors

Implemented addition and subtraction using two 4-bit input vectors and a 5-bit output vector.

**Addition**
```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```
<img width="1917" height="996" alt="Screenshot 2026-12-11 173532" src="https://github.com/user-attachments/assets/77af215e-2ccf-434e-9755-4f8f1846ae48" />

**Subtraction**
```verilog
$out[4:0] = $in1[3:0] - $in2[3:0];
```
<img width="1917" height="998" alt="Screenshot 2026-12-11 173205" src="https://github.com/user-attachments/assets/c3da2a5e-5045-4ddb-8f78-7be773612601" />

A 5-bit output was used to accommodate the carry generated during addition. Negative subtraction results are represented in two's complement form.

### 3. Multiplexer (MUX)

Implemented a 2:1 multiplexer using the conditional operator. The output is selected based on the value of the select signal.

**Single-bit Multiplexer**
```verilog
$out = $sel ? $in1 : $in2;
```
<img width="1917" height="997" alt="Screenshot 2026-12-11 173726" src="https://github.com/user-attachments/assets/1bb4c2c3-711f-4dea-97e5-46b23e5cbd1f" />

**8-bit Vector Multiplexer**
```verilog
$out[7:0] = $sel ? $in1[7:0] : $in2[7:0];
```
<img width="1917" height="950" alt="Screenshot 2026-12-11 173936" src="https://github.com/user-attachments/assets/57a0dcb7-c285-46ea-a6f7-4d8b29674787" />

| Select | Output |
|--------|--------|
| 0 | in2 |
| 1 | in1 |

The single-bit multiplexer was extended to operate on 8-bit vectors while retaining a single-bit select signal.


## Lab 2: Combinational Calculator

Implemented a 32-bit combinational calculator capable of performing addition, subtraction, multiplication and division. A 4:1 multiplexer selects the required arithmetic operation using a 2-bit operation select signal.

### Operation Selection

| Select ($op) | Operation | Output |
|--------------|-----------|--------|
| 00 | Addition | Sum |
| 01 | Subtraction | Difference |
| 10 | Multiplication | Product |
| 11 | Division | Quotient |

Although the calculator operates on 32-bit vectors, 4-bit random inputs are used to keep the values between 0 and 15 for easier waveform verification.

All four arithmetic operations are performed in parallel, and the required result is selected using nested conditional operators.

### Simulation Results

<img width="1917" height="997" alt="Screenshot 2026-12-11 200121" src="https://github.com/user-attachments/assets/9191b301-9bf5-4e4e-9ba6-a35d5a412d9a" />

<img width="1498" height="530" alt="Screenshot 2026-12-11 195554" src="https://github.com/user-attachments/assets/7eb8ca40-aeb5-44ae-bca8-855cc14bfcb7" />


## Lab 3: Sequential Calculator

Modified the combinational calculator to perform sequential operations by using the result of the previous clock cycle as the first input for the next calculation. A reset signal was also introduced to initialize the output to zero.

### Simulation Results

<img width="1917" height="927" alt="Screenshot 2026-12-12 164210" src="https://github.com/user-attachments/assets/39856388-c97c-4113-88fa-9c8440c027ea" />

<img width="1866" height="540" alt="image" src="https://github.com/user-attachments/assets/725ad0d2-2695-4db4-ba47-bf0c75505ad7" />

## Lab 4: Pipelining and Timing Alignment

Implemented a simple error detection circuit across multiple pipeline stages to understand timing alignment and automatic
register insertion in TL-Verilog.

### TL-Verilog Code
```verilog
|comp
   @1
      $err1 = $bad_input || $illegal_operation;
   @2
   @3
      $err2 = $err1 || $over_flow;
   @4
   @5
   @6
      $err3 = $err2 || $div_by_zero;
```

### Pipeline Stages

| Stage | Operation |
|-------|-----------|
| @1 | Detection of bad input and illegal operation |
| @2 | Propagation of err1 |
| @3 | Detection of overflow along with previous errors |
| @4 | Propagation of err2 |
| @5 | Propagation of err2 |
| @6 | Detection of division by zero along with previous errors |

TL-Verilog automatically inserts the required registers to align signals across pipeline stages without explicitly
defining flip-flops.

### Simulation Results

<img width="1917" height="1000" alt="Screenshot 2026-12-12 201226" src="https://github.com/user-attachments/assets/aee58958-c788-49ba-b216-00e7f7b9177d" />
<img width="1871" height="466" alt="Screenshot 2026-12-12 201244" src="https://github.com/user-attachments/assets/123df646-04e6-4909-9e4b-4e3746b2d8bf" />

## Lab 5: 2-Cycle Calculator

Modified the sequential calculator by dividing the computation into two pipeline stages. A valid signal was introduced to perform meaningful calculations on alternate clock cycles, allowing sufficient time for the feedback result to become available.

### Pipeline Stages

| Stage | Function |
|-------|----------|
| @1 | Input assignment and arithmetic operations |
| @2 | Operation selection and output generation |

### Modifications

<img width="740" height="675" alt="Screenshot 2026-12-12 213941" src="https://github.com/user-attachments/assets/df10d2a8-f0ba-4cc5-9425-f8096fec4a50" />

### Simulation Results

<img width="1910" height="985" alt="Screenshot 2026-12-12 215747" src="https://github.com/user-attachments/assets/0fef6336-2bc9-4dcb-9fd7-5d6db1afae08" />
<img width="1876" height="565" alt="Screenshot 2026-12-12 215814" src="https://github.com/user-attachments/assets/7abc3e91-6c16-44b7-8e38-70fb68e5a5b0" />

### Lab 5: 2-Cycle Calculator with Validity

Modified the 2-cycle calculator by introducing a validity-based when condition to control the arithmetic operations and output selection.

### Modifications

<img width="1303" height="743" alt="Screenshot 2026-12-13 012252" src="https://github.com/user-attachments/assets/8c204229-823a-4e1d-bdfa-90e7cfc49a3f" />

- Introduced the `$valid_or_reset` signal by combining the valid and reset signals.
- Used the when condition `?$valid_or_reset` to specify when the calculation is meaningful.
- Removed the explicit invalid-cycle condition from the output expression.
- Included reset in the when condition to allow initialization of the calculator.


## Lab 6: Calculator with Single-Value Memory

Extended the 2-cycle calculator with validity to support memory storage and recall operations. A 32-bit memory signal and an additional multiplexer were introduced to store and retrieve a calculator result.

### Operation Selection

The operation select signal was extended from 2 bits to 3 bits to accommodate the additional memory operations.

| Select ($op) | Operation |
|--------------|-----------|
| 000 | Addition |
| 001 | Subtraction |
| 010 | Multiplication |
| 011 | Division |
| 100 | Memory Recall |
| 101 | Memory Store |
| 110 | Unused |
| 111 | Unused |

### Modifications

<img width="1440" height="782" alt="Screenshot 2026-12-14 013747" src="https://github.com/user-attachments/assets/b7a01598-4283-410d-b954-b8c1f9bc68f8" />

- Extended the operation select signal to 3 bits.
- Introduced a 32-bit memory signal.
- Implemented a memory MUX to store the previous calculator result.
- Extended the output MUX to support memory recall.

### Simulation and Verification

<img width="1917" height="992" alt="Screenshot 2026-12-14 022917" src="https://github.com/user-attachments/assets/149c43d9-527c-4ce4-8725-95e0539fd2a8" />
<img width="1832" height="573" alt="Screenshot 2026-12-14 022837" src="https://github.com/user-attachments/assets/4a967e98-b7d5-4579-ba8c-85668792f745" />



