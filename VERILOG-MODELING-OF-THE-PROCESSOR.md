

# How instructions are executed in a pipeline?


The typical stages in a pipeline are:

**Instruction Fetch (IF):** In this stage, the processor fetches the next instruction from memory based on the program counter (PC). The PC is incremented to point to the next instruction.

**Instruction Decode (ID):** The fetched instruction is decoded to determine its type and the operands it requires. The necessary control signals are generated to prepare for the next stages.

**Execution (EX):** The ALU (Arithmetic Logic Unit) performs the actual computation or operation specified by the instruction. For example, it may perform arithmetic calculations, logical operations, or memory accesses.

**Memory Access (MA):** If the instruction involves memory operations, such as reading from or writing to memory, this stage is responsible for accessing the memory subsystem.

**Write Back (WB):** The results of the executed instruction are written back to the appropriate registers.

Each stage in the pipeline operates independently, and multiple instructions can be present in different stages simultaneously. As one instruction progresses from one stage to the next, a new instruction enters the pipeline, keeping the pipeline busy and improving the overall throughput.

## Verilog Implementation of MIPS32 Pipeline
### Halted and Taken_Branch are the 2 special 1-bit variables used
 
## 1. HALTED: 

<img src="https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/83e8f7e2-57cf-43fe-8bc5-1265b8bc8206" height="420" width="620">

Suppose At the (i+1)th stage we have a HALT instructions, at the decoding stage the processor comes to know that there is halt instruction, but then the previous (i)th stage will be at Ex, (i-1)th stage will be at MEM stage so on..

<img src="https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/5c4cbd52-0021-4e18-a740-6253a22973e7" height="360" width="620">

We cannot stop the processor as soon as HALT instruction is detected. We need to wait till Write Back(WB) stage is reached and only then we can HALT the processor. It will be identified as a  flipflop set to 1(HALTED). The next succeeding stages will be stopped.


<img src="https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/4dbec42e-ce25-4c20-8d5a-4370ee61f153" height="300" width="300" >


## 2. TAKEN_Branch: 

<img src="https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/a841641d-1e2a-4e19-ab9c-31add504bd66" height="420" width="600">



If there is a branch instruction in (i+1)th instruction, at Decode stage it detects that there is a branch instruction and only at end of EX stage it chooses whether the branch is actually taken or not.

<img src="https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/7ecb46c2-ce59-4992-b07b-851cc600f38f" height="400" width="650">

We choose a flipflop with output 1 (TAKEN_BRANCH).

<img src="https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/b2761fe5-4cc5-4d4c-9d0f-cec8b572e25e" height="300" width="300">



CODE:


    module pipe_MIPS32 (clk1, clk2);
    input clk1, clk2;  // Two-phase clock

    reg [31:0] PC, IF_ID_IR, IF_ID_NPC;
    reg [31:0] ID_EX_IR, ID_EX_NPC, ID_EX_A, ID_EX_B, ID_EX_Imm;
    reg [2:0] ID_EX_type, EX_MEM_type, MEM_WB_type;
    reg [31:0] EX_MEM_IR, EX_MEM_ALUOut, EX_MEM_B;
    reg EX_MEM_cond;
    reg [31:0] MEM_WB_IR, MEM_WB_ALUOut, MEM_WB_LMD;
    reg [31:0] Reg [0:31]; // Register bank (32 x 32)
    reg [31:0] Mem [0:1023]; // 1024 x 32 memory
 
    parameter ADD=6'b000000, SUB=6'b000001, AND=6'b000010, OR=6'b000011,
    SLT=6'b000100, MUL=6'b000101, HLT=6'b111111, LW=6'b001000,
    SW=6'b001001, ADDI=6'b001010, SUBI=6'b001011,SLTI=6'b001100,
    BNEQZ=6'b001101, BEQZ=6'b001110;

    parameter RR_ALU=3'b000, RM_ALU=3'b001, LOAD=3'b010, STORE=3'b011,
    BRANCH=3'b100, HALT=3'b101;
    reg HALTED; // Set after HLT instruction is completed (in WB stage)
    reg TAKEN_BRANCH; // Required to disable instructions after branch (in EX stage)

    always @(posedge clk1) // IF Stage
    if (HALTED == 0)
    begin
         if (((EX_MEM_IR[31:26] == BEQZ) && (EX_MEM_cond == 1)) ||
            ((EX_MEM_IR[31:26] == BNEQZ) && (EX_MEM_cond == 0)))
         begin
              IF_ID_IR <= #2 Mem[EX_MEM_ALUOut];
              TAKEN_BRANCH <= #2 1'b1;
              IF_ID_NPC <= #2 EX_MEM_ALUOut + 1;
              PC <= #2 EX_MEM_ALUOut + 1;
         end
         else
         begin
              IF_ID_IR <= #2 Mem[PC];
              IF_ID_NPC <= #2 PC + 1;
              PC <= #2 PC + 1;
         end
     end

     always @(posedge clk2) // ID Stage
     if (HALTED == 0)
     begin
          if (IF_ID_IR[25:21] == 5'b00000) 
             ID_EX_A <= 0;
     else 
             ID_EX_A <= #2 Reg[IF_ID_IR[25:21]]; // "rs"
     if (IF_ID_IR[20:16] == 5'b00000) 
             ID_EX_B <= 0;
     else 
             ID_EX_B <= #2 Reg[IF_ID_IR[20:16]]; // "rt"
             ID_EX_NPC <= #2 IF_ID_NPC;
             ID_EX_IR <= #2 IF_ID_IR;
             ID_EX_Imm <= #2 {{16{IF_ID_IR[15]}}, {IF_ID_IR[15:0]}};


     case (IF_ID_IR[31:26])
             ADD,SUB,AND,OR,SLT,MUL: ID_EX_type <= #2 RR_ALU;
             ADDI,SUBI,SLTI: ID_EX_type <= #2 RM_ALU;
             LW: ID_EX_type <= #2 LOAD;
             SW: ID_EX_type <= #2 STORE;
             BNEQZ,BEQZ: ID_EX_type <= #2 BRANCH;
             HLT: ID_EX_type <= #2 HALT;
             default: ID_EX_type <= #2 HALT; // Invalid opcode
     endcase
     end

     always @(posedge clk1) // EX Stage
     if (HALTED == 0)
     begin
          EX_MEM_type <= #2 ID_EX_type;
          EX_MEM_IR <= #2 ID_EX_IR;
          TAKEN_BRANCH <= #2 0;
     case (ID_EX_type)
          RR_ALU: 
                begin
                     case (ID_EX_IR[31:26]) // "opcode"
                             ADD: EX_MEM_ALUOut <= #2 ID_EX_A + ID_EX_B;
                             SUB: EX_MEM_ALUOut <= #2 ID_EX_A - ID_EX_B;
                             AND: EX_MEM_ALUOut <= #2 ID_EX_A & ID_EX_B;
                             OR:  EX_MEM_ALUOut <= #2 ID_EX_A | ID_EX_B;
                             SLT: EX_MEM_ALUOut <= #2 ID_EX_A < ID_EX_B;
                             MUL: EX_MEM_ALUOut <= #2 ID_EX_A * ID_EX_B;
                             default: EX_MEM_ALUOut <= #2 32'hxxxxxxxx;
                     endcase
                end

          RM_ALU:
                begin
                     case (ID_EX_IR[31:26]) // "opcode"
                            ADDI: EX_MEM_ALUOut <= #2 ID_EX_A + ID_EX_Imm;
                            SUBI: EX_MEM_ALUOut <= #2 ID_EX_A - ID_EX_Imm;
                            SLTI: EX_MEM_ALUOut <= #2 ID_EX_A < ID_EX_Imm;
                            default: EX_MEM_ALUOut <= #2 32'hxxxxxxxx;
                     endcase
                 end

          LOAD, STORE:
                begin
                     EX_MEM_ALUOut <= #2 ID_EX_A + ID_EX_Imm;
                     EX_MEM_B <= #2 ID_EX_B;
                end
          BRANCH:
                begin
                     EX_MEM_ALUOut <= #2 ID_EX_NPC + ID_EX_Imm;
                     EX_MEM_cond <= #2 (ID_EX_A == 0);
                end
     endcase
     end

     always @(posedge clk2) // MEM Stage
     if (HALTED == 0)
            begin
                 MEM_WB_type <= #2 EX_MEM_type;
                 MEM_WB_IR <= #2 EX_MEM_IR;
                 case (EX_MEM_type)
                          RR_ALU, RM_ALU:
                                   MEM_WB_ALUOut <= #2 EX_MEM_ALUOut;
                          LOAD:    MEM_WB_LMD <= #2 Mem[EX_MEM_ALUOut];
                          STORE:   if (TAKEN_BRANCH == 0)  // Disable write
                                         Mem[EX_MEM_ALUOut] <= #2 EX_MEM_B;
                 endcase
            end

     always @(posedge clk1)
     begin
          if (TAKEN_BRANCH == 0) // WB Stage
                                // Disable write if branch taken
          case (MEM_WB_type)
                    RR_ALU:
                           Reg[MEM_WB_IR[15:11]] <= #2 MEM_WB_ALUOut; // "rd"
                    RM_ALU:
                           Reg[MEM_WB_IR[20:16]] <= #2 MEM_WB_ALUOut; // "rt"
                    LOAD:
                           Reg[MEM_WB_IR[20:16]] <= #2 MEM_WB_LMD; // "rt"
                    HALT:  HALTED <= #2 1'b1;
          endcase
          end
     
     endmodule


Only clock1 and clock2 are the inputs to the code. The instructions are stored inside the memory.

Type: First 6 bits will be a opcode in instruction encoding, depending on that we will be decoding the opcodes into various types like Register to Register ALU (RR_ALU), Register to Memory ALU (RM_ALU), LOAD, STORE, BRANCH or HALT.


**IF Stage**

* IF stage is triggered by clock 1.

Note: BEQZ A, loop ---> If A=0 then cond=1 else if A=1, cond=0.

* If there is no HALT instruction, 

* If branch is taken i.e; if branch is equal to zero and cond is equal to 1 (means it is actually zero) or If branch is not equal to zero and cond is equal to 0 (means it is actually not zero), we need to jump.

* At the end of the EX stage, the address of the branch is already calculated and stored in EX_MEM_ALUOut. That memory location we are loading into IR. 

* Set the TAKEN_BRANCH flipflop to 1.

* PC and NPC pointing to the next instruction are incremented to branch address + 1.

* Else if branch is not taken, fetch the instruction from PC, increment PC and NPC by 1 (Normal sequence of execution).


**ID Stage**

* ID stage is triggered by clock 2.

Note: In instruction Decode Stage, we basically do three things:

* Pre-fetching two source registers.

* Sign extending the 16-bit offset.

* Decode the instruction (using case statements in code).

![image](https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/98445a76-8291-4ca8-a275-5c1ec4921628)


* If HALTED is 0, we check whether rs is zero or not. Zero means we are checking R0 and we directly assign A as 0.

* Otherwise we load whatever there is in register rs into A.

* Similarly for the second operand B, we check whether rt is zero or not(R0), If zero assign B as 0 else load resister rt to B.

* Then forward NPC, IR into next stage. 

* Then for immediate we do the sign extension of 16-bit offset, make it 32-bit and store it in register Imm.

* Next using case statements depending on the OPCODES, set the type whether it is Register to Register ALU (RR_ALU), Register to Memory ALU (RM_ALU), LOAD, STORE, BRANCH or HALT.


**EX Stage**

* This stage is triggered by clock 1.

* Check if HALTED flag is 0, If it is yes then begin by forwarding the register type and IR into the next stage.

* Reset TAKEN_BRANCH back to zero to continue the fetching from the next correct address because already the program counter PC has been updated.

* Then using case statements, carry out different operations based on the type like RR_ALU, RM_ALU, load etc and store the result in register ALUOut.

Note: * SLT = 1 if a<b otherwise 0.
      * for invalid opcode, xxxxx.
      * For load and store we are calculating the address of the memory and storing it in ALUOut. 
      * For branch we calculate the target address of the branch by adding NPC to offset and calculate cond. This ALUout and cond is given 
        into IF stage.


**MEM Stage**

* This stage is triggered by clock 2.

* If HALTED is 0, forward type and IR into next stage.

* If the type is RR_ALU or RM_ALU, forward the ALUOut into next stage.

* If the type is load, store the memory location of AlUOut which is calculated in previous EX stage into register LMD.

* Else if the type is store, check whether TAKEN_BRANCH is 0 or 1. If it is 1 disable the write. Else if it is zero, store whatever there in B to Memory location of ALUout.


**WB Stage**

* This stage is triggered by clock 1.

* If TAKEN_BRANCH is 1, do not write back into the register.

![image](https://github.com/01sharanshetty/VERILOG-MODELING-OF-THE-PROCESSOR/assets/126483491/fbdbf333-e7fe-496a-90f5-013457ef7301)


* Else if TAKEN_BRANCH is 0 and if type is RR_ALU, store the ALUOut in destination register rd.

* if type is RR_ALU, store the ALUOut in destination register rt.

* if the type is LOAD, store LMD in destination register rt.

* And if it is a HALT instruction, set HALTED flag to 1. All further instructions will not be executed and the machine will stop.









