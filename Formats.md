
# Writers

## Mandated
* Dst: Fully implemented with all headers and and metadata.
* Exp: Fully implemented
* Pes: Fully implemented doesn't save out graphics other than the ones it makes.
* Vp3: Fully implemented for single-design files.
* Jef: Fully implemented. May need future advancements for Jef+

## Others
* PEC: Fully implemented. Some parts are still kind of unknown.

## Non-Embroidery
* Svg: Debug vector viewing is fully functional. It might be possible to expand it to mock up sequins.
* Cvs: Debug export of relevant data.

## Weakly implemented.
(nothing else)

# Readers
## Mandated
* Dst Fully Implemented. Loads all relevant metadata and expanded headers.
* Exp Fully Implemented. Loads all stitches.
* Pes Fully Implemented, for stitch data within the pec block, and Pes threads.
* Jef Fully Implemented, might hit issues reading JEF+ needs testing.
* Vp3 Fully Implemented, does not read the multi-design files but has hooks for doing so.

## Others
* Pec Fully Implemented. Loads graphics in addition to thread chart and stitches.

## Moderately Implemented
* Sew - Loads with colors.
* Shv - Loads with error. COLOR CHANGE FAIL
* XXX - Loads with colors.

## Weakly Implemented
* Inb - Stitches load.
* U01 - Stitches load.
* Emd - Stitches load.
* Ksm - Stitches load.
* Dsb - Stitches load.
* Dsz - Stitches load.
* Tbf - Stitches with colors.
* 10o - Stitches load.
* Tap - Stitches load.
* 100 - Stitches load.
* Bro - Stitches load.
* Stx - Stitches load.

### Disabled because testing was impossible.
* E??, Exy - Just dst with no header?
* Dat - Untested (no files available)
* Fxy - Untested (no files available)
* Gt - Untested (no files available)

# Unimplemented Formats

## Formats with unimplemented libembroidery writers
* Ksm
* Max
* Pcd

## Easyish, but without test files.
* Max is an embroidery format. REader + Writer.
* Mit is an embroidery format, also, literally just signed 8 bit dx, dy values.
* New is an embroidery format. Akin to Fxy apparently.
* Sst is similar to all flip bit command header formats.
* T01 is DST encoding with no header. (Just rename a .tap file)
* T09 is commandbite flip, x,y, formatting with 0x0C of header.
* U00 is very similar to to U01, Apparently has thread data which isn't something U01 knew about, but likely has.

## Moderate with Files.
* Pcd is an embroidery format. Reader + Writer.
* Pcm similar to Pcd.
* Pcq similar to Pdc.
* Pcs is a bit hinky.
* Zsk

## Moderate without files
* Phb is has colors and calls REad Pec Stitches.
* Phc is same as calls for ReadPecStitches (apparently it has a PEC block)
* Ofm is an embroidery format, apparently read from one of those compound binary things.

## Harder implementations
* Thr is Thredworks file. For embroidery software not embroidery machines. Bunch of floats and fills data.
* Csd has a weird byte replacement cypher, but doable.
* Hus has that tiny arc table compression format thing that seems excessively annoying.

## Uncracked
* Art libembroidery has a stub. Also, within the compound binary structure the various elements are replacement ciphered and the relevant data has 4 bytes of file size and zlib content the rest of the file.
* Emb much like Art with a different cypher.
* .pen, it's also so rare I've only run into one copy and I'm sure Disney and Brother encrypted that stuff, and nobody has it.

## Weakly understood.
For some of these. No known embroidery files exist for them. And libembroidery has only a stub. They basically equate to being a rumor.

* Bmc libembroidery has a stub. Files exist.
* Cnd libembroidery has a stub.
* Dem  libembroidery has a stub.
* Pel libembroidery has a stub.
* Pem libembroidery has a stub.

## Color only formats
* Rgb is color only format.
* Inf is a color-only file.
* Col is a color-only file.
* Edr is a color-only file.
* 00o is a color-only file for .10o format.

## Non-Embroidery Formats
* Plt is HPGP plotter formatting.
* Dxf is that interchange format for cad stuff.
