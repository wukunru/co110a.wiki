# Memory
```
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    DMux(in=load, sel=address[14], a=load-ram, b=load-devices);
    DMux(in=load-devices, sel=address[13], a=load-screen);
    RAM16K(in=in, load=load-ram, address=address[0..13], out=ram-out);
    Screen(in=in, load=load-screen, address=address[0..12], out=screen-out);
    Keyboard(out=keyboard-out);
    Mux16(a=screen-out, b=keyboard-out, sel=address[13], out=devices-out);
    Mux16(a=ram-out, b=devices-out, sel=address[14], out=out);
}
```
# Computer
```
CHIP Computer {

    IN reset;

    PARTS:
    ROM32K(address=pc-output, out=program-memory-output);
    CPU(inM=data-memory-output, instruction=program-memory-output, reset=reset, outM=data-memory-input, writeM=write-data-memory, addressM=data-memory-address, pc=pc-output);
    Memory(in=data-memory-input, load=write-data-memory, address=data-memory-address, out=data-memory-output);
}

```