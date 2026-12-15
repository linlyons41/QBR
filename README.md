# QBR

QBR builds break point commands for the z390 emulator.
It reads the .PRN listing from a z390 assembly, plus a SYSIN
file of control cards naming the labels where you want break
points, and writes a file of break point cards.

## What it produces

Each card sets an address stop at a label. Along with the
break point command, it shows the label and opcode, then
ready-made L (list) commands for each storage operand, and
the object code.

When z390 hits a break, it displays the whole card. You can copy
and paste the L commands to see the fields the instruction
is working on.

Example:

    A FE000.+0062A.     GETR8TRT MVC      L 11R%+31F.   1  L 11R%+33F.   1  D200B31F

- FE000. is the load address; 0062A. is the listing address
- L 11R%+31F. means R11 + 31F, for 1 byte
- D200B31F is the object code

## Control cards (SYSIN)

    LOADLOC=FE000
    BREAK=GETR8*,Z,ZZ,ERR,GETSYSIN,GETIN,READIN,SORT-4
    BREAK=FOUND,SETF,DATA,INST
    LIST=CARD,LISTLEN,DATALEN,LABEL,IDMSG,LOADLOC,LGETMAIN

    LOADLOC=13R%
    LIST=LINE=121,ATLINE,LBLOPCOD

    LOADLOC=FE000
    OPCODE=ED,GETMAIN,BUBBLE,SAVE,PACK,UNPK

- LOADLOC=  Base address for the cards that follow: a load
            address (FE000) or a register (13R%)
- BREAK=    Labels to stop at. GETR8* matches every label
            starting with GETR8. SORT-4 stops 4 bytes
            before SORT.
- LIST=     Data fields to display with L commands.
            LINE=121 lists LINE for 121 bytes.
- OPCODE=   Stop at every instruction or macro with these
            names (PACK, GETMAIN, your own macros, etc.)

## Running it

The usual setup is a set of batch files for the program you're
testing. For a program named QPARM:

- QPARM.BAT   assembles, links and runs QPARM (ASMLG), which
              produces the .PRN listing
- QPARMB.BAT  runs QBR against that listing and the SYSIN control
              cards, and creates the break point commands
- QPARMR.BAT  just runs QPARM, without assembling and linking
- QPARMT.BAT  runs QPARM in normal z390 test mode
- QPARMTT.BAT sets the QBR break points, then runs QPARM

To tell z390 to use the break points, QPARMTT.BAT sets G to the
program's path and name (no extension), points BREAK at the file
QBR created, and runs with TEST(BREAK):

    SET G=C:\Z390CODE\QPARM
    SET BREAK=%G%.OUT.TXT
    BAT\EZ390 %G%.MLC TEST(BREAK) TIME(8888)

TEST(BREAK) is what makes z390 read the break point file.

I used QBR to test QBR, with the same kind of batch files.

## Requirements

- z390 with support for reading break points from a file

Written in z390 assembler by Lin Lyons.
