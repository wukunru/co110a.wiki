# RAM64
```
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load,sel=address[3..5],a=l0,b=l1,c=l2,d=l3,e=l4,f=l5,g=l6,h=l7);
    RAM8(in=in,load=l0,address=address[0..2],out=c0);
    RAM8(in=in,load=l1,address=address[0..2],out=c1);
    RAM8(in=in,load=l2,address=address[0..2],out=c2);
    RAM8(in=in,load=l3,address=address[0..2],out=c3);
    RAM8(in=in,load=l4,address=address[0..2],out=c4);
    RAM8(in=in,load=l5,address=address[0..2],out=c5);
    RAM8(in=in,load=l6,address=address[0..2],out=c6);
    RAM8(in=in,load=l7,address=address[0..2],out=c7);
    Mux8Way16(a=c0,b=c1,c=c2,d=c3,e=c4,f=c5,g=c6,h=c7,sel=address[3..5],out=out);
}
```
# RAM512
```
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load,sel=address[6..8],a=l0,b=l1,c=l2,d=l3,e=l4,f=l5,g=l6,h=l7);
    RAM64(in=in,load=l0,address=address[0..5],out=c0);
    RAM64(in=in,load=l1,address=address[0..5],out=c1);
    RAM64(in=in,load=l2,address=address[0..5],out=c2);
    RAM64(in=in,load=l3,address=address[0..5],out=c3);
    RAM64(in=in,load=l4,address=address[0..5],out=c4);
    RAM64(in=in,load=l5,address=address[0..5],out=c5);
    RAM64(in=in,load=l6,address=address[0..5],out=c6);
    RAM64(in=in,load=l7,address=address[0..5],out=c7);
    Mux8Way16(a=c0,b=c1,c=c2,d=c3,e=c4,f=c5,g=c6,h=c7,sel=address[6..8],out=out);
}
```
# RAM4K
```
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load,sel=address[9..11],a=l0,b=l1,c=l2,d=l3,e=l4,f=l5,g=l6,h=l7);
    RAM512(in=in,load=l0,address=address[0..8],out=c0);
    RAM512(in=in,load=l1,address=address[0..8],out=c1);
    RAM512(in=in,load=l2,address=address[0..8],out=c2);
    RAM512(in=in,load=l3,address=address[0..8],out=c3);
    RAM512(in=in,load=l4,address=address[0..8],out=c4);
    RAM512(in=in,load=l5,address=address[0..8],out=c5);
    RAM512(in=in,load=l6,address=address[0..8],out=c6);
    RAM512(in=in,load=l7,address=address[0..8],out=c7);
    Mux8Way16(a=c0,b=c1,c=c2,d=c3,e=c4,f=c5,g=c6,h=c7,sel=address[9..11],out=out);
}
```
# RAM16K
```
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux4Way(in=load,sel=address[12..13],a=l0,b=l1,c=l2,d=l3);
    RAM4K(in=in,load=l0,address=address[0..11],out=c0);
    RAM4K(in=in,load=l1,address=address[0..11],out=c1);
    RAM4K(in=in,load=l2,address=address[0..11],out=c2);
    RAM4K(in=in,load=l3,address=address[0..11],out=c3);
    Mux4Way16(a=c0,b=c1,c=c2,d=c3,sel=address[12..13],out=out);
}
```
# PC
```
CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];

    PARTS:
    // Put your code here:
    Inc16(in=a1,out=b1);
    Mux16(a=a1,b=b1,sel=inc,out=c1);
    Mux16(a=c1,b=in,sel=load,out=c2);
    Mux16(a=c2,b=false,sel=reset,out=c3);
    Register(in=c3,load=true,out=a1,out=out);
}
```