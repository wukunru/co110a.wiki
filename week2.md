# Not16
```
/**
 * 16-bit Not:
 * for i=0..15: out[i] = not in[i]
 */

CHIP Not16 {
    IN in[16];
    OUT out[16];

    PARTS:
    Nand16(a=in, b=in, out=out);
}
```
# And16
```
/**
 * 16-bit bitwise And:
 * for i = 0..15: out[i] = (a[i] and b[i])
 */

CHIP And16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    Nand16(a=a, b=b, out=notaOrb);
    Not16(in=notaOrb, out=out);
}
```
# Or16
```
/**
 * 16-bit bitwise Or:
 * for i = 0..15 out[i] = (a[i] or b[i])
 */

CHIP Or16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    Not16(in=a, out=nota);
    Not16(in=b, out=notb);
    Nand16(a=nota, b=notb, out=out);
}
```
# Mux16
```
/**
 * 16-bit multiplexor:
 * for i = 0..15 out[i] = a[i] if sel == 0
 *                        b[i] if sel == 1
 */

CHIP Mux16 {
    IN a[16], b[16], sel;
    OUT out[16];

    PARTS:
    Not(in=sel, out=nsel);
    And16Broadcast(a=a, b=nsel, out=x);
    And16Broadcast(a=b, b=sel, out=y);
    Or16(a=x, b=y, out=out);
}
```
# OR8Way
```
/**
 * 8-way Or:
 * out = (in[0] or in[1] or ... or in[7])
 */

CHIP Or8Way {
    IN in[8];
    OUT out;

    PARTS:
    Or(a=in[0], b=in[1], out=t1);
    Or(a=in[2], b=t1, out=t2);
    Or(a=in[3], b=t2, out=t3);
    Or(a=in[4], b=t3, out=t4);
    Or(a=in[5], b=t4, out=t5);
    Or(a=in[6], b=t5, out=t6);
    Or(a=in[7], b=t6, out=out);
}
```
# Mux4Way16
```
/**
 * 4-way 16-bit multiplexor:
 * out = a if sel == 00
 *       b if sel == 01
 *       c if sel == 10
 *       d if sel == 11
 */

CHIP Mux4Way16 {
    IN a[16], b[16], c[16], d[16], sel[2];
    OUT out[16];

    PARTS:
    Mux16(a=a, b=b, sel=sel[0], out=x);
    Mux16(a=c, b=d, sel=sel[0], out=y);
    Mux16(a=x, b=y, sel=sel[1], out=out);
}
```
# Mux8Way16
```
/**
 * 8-way 16-bit multiplexor:
 * out = a if sel == 000
 *       b if sel == 001
 *       etc.
 *       h if sel == 111
 */

CHIP Mux8Way16 {
    IN a[16], b[16], c[16], d[16],
       e[16], f[16], g[16], h[16],
       sel[3];
    OUT out[16];

    PARTS:
    Mux4Way16(a=a, b=b, c=c, d=d, sel=sel[0..1], out=x);
    Mux4Way16(a=e, b=f, c=g, d=h, sel=sel[0..1], out=y);
    Mux16(a=x, b=y, sel=sel[2], out=out);
}
```
# DMux4Way
```
/**
 * 4-way demultiplexor:
 * {a, b, c, d} = {in, 0, 0, 0} if sel == 00
 *                {0, in, 0, 0} if sel == 01
 *                {0, 0, in, 0} if sel == 10
 *                {0, 0, 0, in} if sel == 11
 */

CHIP DMux4Way {
    IN in, sel[2];
    OUT a, b, c, d;

    PARTS:
    Not(in=sel[1], out=nsel1);
    And(a=nsel1,  b=in, out=inAB);
    And(a=sel[1], b=in, out=inCD);

    DMux(in=inAB, sel=sel[0], a=a, b=b);
    DMux(in=inCD, sel=sel[0], a=c, b=d);
}
```
# DMux8Way
```
/**
 * 8-way demultiplexor:
 * {a, b, c, d, e, f, g, h} = {in, 0, 0, 0, 0, 0, 0, 0} if sel == 000
 *                            {0, in, 0, 0, 0, 0, 0, 0} if sel == 001
 *                            etc.
 *                            {0, 0, 0, 0, 0, 0, 0, in} if sel == 111
 */

CHIP DMux8Way {
    IN in, sel[3];
    OUT a, b, c, d, e, f, g, h;

    PARTS:
    Not(in=sel[2], out=nsel2);
    And(a=nsel2,  b=in, out=inABCD);
    And(a=sel[2], b=in, out=inEFGH);

    DMux4Way(in=inABCD, sel=sel[0..1], a=a, b=b, c=c, d=d);
    DMux4Way(in=inEFGH, sel=sel[0..1], a=e, b=f, c=g, d=h);
}
```