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
 
1. HALTED: (PUT IMAGE)


Suppose At the (i+2)th stage we have a HALT instructions, at the decoding stage the processor comes to know that there is halt instruction, but then the previous (i+1)th stage will be at Ex, (i)th stage will be at MEM stage so on..

We cannot stop the processor as soon as HALT instruction is detected. We need to wait till Write Back(WB) is reached and only then we can HALT the processor. It will be identified as a  flipflop set to 1(HALTED). The next succeeding stages will be stopped.


2. TAKEN_Branch: If there is a branch instruction in (i+1)th instruction, at Decode stage it detects that there is a branch instruction and only at end of EX stage it chooses whether the branch is actually taken or not.
We choose a flipflop with output 1 (TAKEN_BRANCH).




CODE: 

Type: First 6 bits will be a opcode in instruction encoding, depending on that we will be decoding the opcodes into various types like Register to Register ALU (RR_ALU), Register to Memory ALU (RM_ALU), LOAD, STORE, BRANCH or HALT.

(put code)

 



