# CPU
```
CHIP CPU {

    IN  inM[16],         // M value input  (M = contents of RAM[A])
        instruction[16], // Instruction for execution
        reset;           // Signals whether to re-start the current
                         // program (reset=1) or continue executing
                         // the current program (reset=0).

    OUT outM[16],        // M value output
        writeM,          // Write into M? 
        addressM[15],    // Address in data memory (of M)
        pc[15];          // address of next instruction

    PARTS:
    // A Register
    Not(in=instruction[15], out=a-command);
    Mux16(a=alu-output, b[15]=false, b[0..14]=instruction[0..14], sel=a-command, out=a-register-input);
    Or(a=a-command, b=instruction[5], out=a-register-load);
    ARegister(in=a-register-input, load=a-register-load, out=a-register-output, out[0..14]=addressM);
    
    // D Register
    And(a=instruction[4], b=instruction[15], out=load-d-register);
    DRegister(in=alu-output, load=load-d-register, out=alu-x-input);

    // ALU
    Mux16(a=a-register-output, b=inM, sel=instruction[12], out=alu-y-input);
    ALU(x=alu-x-input, zx=instruction[11], nx=instruction[10], y=alu-y-input, zy=instruction[9], ny=instruction[8], f=instruction[7], no=instruction[6], out=alu-output, out=outM);

    // PC
    PCController(data=alu-output, jmp=instruction[0..2], type=instruction[15], inc=inc-pc, load=load-pc);
    PC(in=a-register-output, load=load-pc, inc=inc-pc, reset=reset, out[0..14]=pc);

    // writeM
    And(a=instruction[3], b=instruction[15], out=writeM);
}
```