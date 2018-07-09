
# Writers

## Mandated
* Dst
* Exp
* Pes
* Vp3
* Jef

## Others
* PEC

## Non-Embroidery
* Svg
* Cvs

# Weakly implemented.

# Readers
## Mandated
* Dst
* Exp
* Pes
* Jef
* Vp3

# Others
* Pec

# Moderately Implemented
* Sew
* Shv
* XXX

Weakly Implemented
* 10o
* 100
* Bro
* Dat
* Dsb
* Dsz
* Emd
* Exy
* Fxy
* Gt
* Inb
* U01

# Other Formats
* Art is a stub. Also, within the compound binary structure the various elements are replacement cyphered and filesize(4 bytes)+zlib(rest of file)
* Emb much like art, different cypher though.
* Bmc libembroidery has a stub.
* Cnd is a stub
* Col is a color-only file.
* Csd has a weird byte replacement cypher, but doable.
* Dem was a stub.
* Dxf is that interchange format for cad stuff.
* Edr is a color-only file.
* Hus has that tiny arc table compression format thing that seems excessively annoying.
* Inf is a color-only file.

* Ksm I was getting too sleepy, but it's a lot like EXP, and had the first writer of the bunch.
* Max is an embroidery format. REader + Writer.
* Mit is an embroidery format, also, literally just signed 8 bit dx, dy values.
* New is an embroidery format. Akin to Fxy apparently.
* Ofm is an embroidery format, apparently read from one of those compound binary things.
* Pcd is an embroidery format. Reader + Writer.
* Pcm similar to Pcd.
* Pcq similar to Pdc.
* Pcs is a bit hinky.
* Pel is a stub.
* Pem is a stub.
* Phb is has colors and calls REad Pec Stitches.
* Phc is same as calls for ReadPecStitches (apparently it has a PEC block)
* Plt is HPGP plotter formatting.
* Rgb is color only format.
* Sst is similar to all flip bit command header formats.
* Stx is apparently an embroidery format, with some mapping.
* T01 is DST encoding with no header.
* T09 is commandbite flip, x,y, formatting with 0x0C of header.
* Tap is dst encoded with no header.
* Thr is Thredworks file. For embroidery software not embroidery machines. Bunch of floats and fills data.
* Txt is an info file.
* U00 is very similar to to U01, Apparently has thread data which isn't something U01 knew about, but likely has.
* Zsk poorly mapped triplet code.