# 4-Bit Accumulator-Based Processor
A 4-bit accumulator-based processor built in Logisim Evolution, featuring a carry-lookahead ALU, Wallace-tree multiplier, and instruction decoder.
4-Bit Accumulator-Based Processor
A modular 4-bit processor designed and simulated in Logisim Evolution. It combines a carry-lookahead adder, an unsigned Wallace-tree multiplier, bitwise logic, an accumulator datapath, and a central instruction decoder. The project demonstrates how a small ALU and clocked registers work together to execute operations entered at the circuit's input pins.
System overview
The 4-bit accumulator (ACC) supplies the ALU's first operand. The external DATA_IN[3:0] pins supply its second operand. A 3-bit instruction (INST[2:0]) selects the operation and controls which value is written back to ACC on the rising edge of SYS_CLK.
- The 4-bit carry-lookahead adder handles addition; subtraction uses two's complement.
- An unsigned 4 × 4 Wallace-tree multiplier produces an 8-bit product. Its low nibble goes to ACC, while its high nibble is written to REG_HI on a multiply instruction.
- AND, OR, and XOR operate bit by bit on the two 4-bit inputs.
- The instruction decoder generates the ALU operation, accumulator input selection, and multiplication write enable.
REG_HI retains its previous value during non-multiplication instructions. The ALU exposes carry and zero status signals for inspection. The instruction and data inputs are set externally; this implementation does not fetch instructions from memory.
Circuit image
<img width="1429" height="650" alt="ACCmain" src="https://github.com/user-attachments/assets/abc3ead0-f223-4648-8b5d-872202598667" />
<img width="653" height="189" alt="CTRL_DECODER" src="https://github.com/user-attachments/assets/75dcddc7-f821-44fb-82d9-21935fb8e554" />
<img width="1193" height="643" alt="ALU" src="https://github.com/user-attachments/assets/f1484eb0-fceb-4757-b288-e32d0fa8befc" />
<img width="1047" height="692" alt="CLA" src="https://github.com/user-attachments/assets/b3c3dac4-e9bc-444c-b2fb-cf9f832fad91" />
<img width="2003" height="941" alt="Wallacetree" src="https://github.com/user-attachments/assets/eb7989cb-7529-4ba3-942c-5f840712ca8d" />


Instruction set
INST	Instruction	Effect after the next rising clock edge
000	ADD	ACC ← ACC + DATA_IN + Cin (4-bit result)
001	SUB	ACC ← ACC − DATA_IN (4-bit result)
010	MUL	{REG_HI, ACC} ← ACC × DATA_IN
011	AND	ACC ← ACC AND DATA_IN
100	OR	ACC ← ACC OR DATA_IN
101	XOR	ACC ← ACC XOR DATA_IN
110	Unused	No defined operation; avoid selecting it
111	LOAD	ACC ← DATA_IN


For addition without an incoming carry, set Cin = 0. Arithmetic results in ACC wrap modulo 16. LOAD changes ACC but leaves REG_HI unchanged.
Run in Logisim Evolution
1. Open the final integrated .circ circuit in Logisim Evolution and select its top-level processor circuit.
2. Set INST, DATA_IN, and Cin at the input pins.
3. Apply a rising edge to SYS_CLK. Read the updated ACC and REG_HI values from their output displays.
4. Change the inputs and repeat for the next instruction. Set Cin = 0 for the example below.
The supplied project report documents the architecture, circuit blocks, and verification. Include the final integrated .circ file alongside this README when distributing a runnable version; the report PDF alone is not a Logisim circuit.
Example verification sequence
Values in the last two columns are hexadecimal register contents after each rising clock edge. Begin with REG_HI = 0.
Step	Instruction	INST	DATA_IN	ACC	REG_HI
1	LOAD 6	111	6	6	0
2	ADD 7	000	7	D	0
3	SUB 5	001	5	8	0
4	MUL 4	010	4	0	2
5	SUB 2	001	2	E	2
6	AND F	011	F	E	2


At step 4, 8 × 4 = 0x20: the low nibble (0) enters ACC, and the high nibble (2) enters REG_HI.
Project documentation
See Group_5_design_and_simulation_of_4bit_accumulator_based_processor.pdf for the design equations, implementation details, circuit figures, and test results.

Team: Ramith, Umair Khan, and Shivansh Pandey.
