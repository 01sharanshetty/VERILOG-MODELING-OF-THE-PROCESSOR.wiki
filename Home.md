Welcome to the VERILOG-MODELING-OF-THE-PROCESSOR wiki!


# How instructions are executed in a pipeline?


The typical stages in a pipeline are:

Instruction Fetch (IF): In this stage, the processor fetches the next instruction from memory based on the program counter (PC). The PC is incremented to point to the next instruction.

Instruction Decode (ID): The fetched instruction is decoded to determine its type and the operands it requires. The necessary control signals are generated to prepare for the next stages.

Execution (EX): The ALU (Arithmetic Logic Unit) performs the actual computation or operation specified by the instruction. For example, it may perform arithmetic calculations, logical operations, or memory accesses.

Memory Access (MA): If the instruction involves memory operations, such as reading from or writing to memory, this stage is responsible for accessing the memory subsystem.

Write Back (WB): The results of the executed instruction are written back to the appropriate registers.

Each stage in the pipeline operates independently, and multiple instructions can be present in different stages simultaneously. As one instruction progresses from one stage to the next, a new instruction enters the pipeline, keeping the pipeline busy and improving the overall throughput.

## Verilog Implementation of MIPS32 Pipeline
### Halted and Taken_Branch are the 2 special 1-bit variables used
 
1. HALTED: 
![Untitled design (1)]<img src="https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/5c4cbd52-0021-4e18-a740-6253a22973e7" height="360" width="620">



Suppose At the (i+2)th stage we have a HALT instructions, at the decoding stage the processor comes to know that there is halt instruction, but then the previous (i+1)th stage will be at Ex, (i)th stage will be at MEM stage so on..

We cannot stop the processor as soon as HALT instruction is detected. We need to wait till Write Back(WB) is reached and only then we can HALT the processor. It will be identified as a  flipflop set to 1(HALTED). The next succeeding stages will be stopped.


2. TAKEN_Branch: If there is a branch instruction in (i+1)th instruction, at Decode stage it detects that there is a branch instruction and only at end of EX stage it chooses whether the branch is actually taken or not.
We choose a flipflop with output 1 (TAKEN_BRANCH).




CODE: Explaination

Type: First 6 bits will be a opcode in instruction encoding, depending on that we will be decoding the opcodes into various types like Register to Register ALU (RR_ALU), Register to Memory ALU (RM_ALU), LOAD, STORE, BRANCH or HALT.

(put code)

 

BEQ: Branch Equal to ZERO, If input A==0, then cond will be set to 1.

* We will be loading the memory location of address of branch which is already calculated and  stored in ALUout into IR.

* Set the TAKEN_BRANCH flipflop to 1.

* Next PC (NPC) and PC is incremented.
* Else, fetch the next instruction from PC, increment NPC and PC by 1.

Instruction DECODE PART:
 (put image of opcode,rs,..)
*If HALTED is 0, we check whether rs is zero or not. Zero means we are checking R0 and we directly assign A as 0.
*Otherwise we assign that register value to A.
* Similarly for B, we check whether rt is zero or not and do the same as we did for A.
* We forward NPC, IR and do sign extension and store it in Immediate (Imm).

* Next again check the OPCODE, depending on the opcode set the the type.

EX STAGE:

* This stage is triggered by clock 1.
* Check for HALTED flag for 0, Begin by forwarding type and IR.
* Reset TAKEN_BRANCH back to 0
* Carry out operations based on the type like R_R, R_M, load etc.
 (SLT: 1 if a<b otherwise 0)(for invalid opcode, xxxxx)

MEM stage:

* For HALTED=0, forward type and IR.
* If RR_ALU or RM_ALU, forward ALUout.
* If load, store memory location of AlUout in LMD.
* Else if Store and TAKEN_BRANCH is 0, store whatever there in B to Memory location of ALUout.

WB Stage:

* If TAKEN_BRANCH=1, disable the write 
* Else, if RR_ALU, store ALUout in destination register rs.
* RR_ALU store ALUout in rt
* LOAD LMD in rt.
* HALT, set HALTED to 1. All further instructions will not be executed the machine will stop.









