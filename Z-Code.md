For more informations visit:
http://inform-fiction.org/zmachine/standards/z1point1/index.html  
http://ifarchive.giga.or.at/if-archive/infocom/interpreters/specification/zspec02/zmach06e.pdf


# Interpreters
Known Interpreters include [frotz](http://frotz.sourceforge.net), [Zoom](http://www.logicalshift.co.uk/unix/zoom/) and [Gargoyle](https://github.com/garglk/garglk)

# Structure

                                    bytes
    header                          0-63
    alphabet                        64-141
    header extension table          142-149 (may be defined to your needs)
    global                          150-629
    Object tabelle                  630- ... (dependes on how many objects)
        property defaults table     126 bytes
        attributes                  6 bytes
        parent,sibling,child        6 bytes
        properties                  2 bytes
        text-length                 1 byte
        object name                 even bytes
                                    1 byte
    static/high memory/dict         danach

    Program Counter                 2048-... (kann auch weiter vorne sein)


# Strings

    B2 72 97 45 25 F4 05 BA (print world)
    B2 72 91 45 25 F4 05 BA (print wolld)

B2 is equal to opcode 178, which is "print __literal-string__".
3 chars are mapped to 2 bytes. The first bit of every two-byte packs is the end marker of the string.

Example:

    wor:
    72       97      
    01110010 10010111 
     11100      10111
          10 100
     28   20    23
     w    o     r
     -fst-      -3rd-
          -2nd--
    
    wol:
    72       91
    01110010 10010001 
     11100      10001
          10 100
     28   20    17
     w    o     l
     -fst-      -3rd-
          -2nd--

The memory address for the alphabet is the 52. byte of the header. By convention the alphabet itself starts at the address or, if the byte is 0, at the 64. byte of the file.
To convert the decimal position of each char to the correct address you add 64 and subtract 6.
e.g.: w is 28, 28-6+64.

# Jumps
There are several kinds of jumps with different ways to handle the destination address:
* routine (jumps e.g with op_call_n to a routine); The address of this jump must be dividable by 8. 
At the address itself are the number of the lokal variables followed by some initial values. 
* jumps (e.g. with op_jump) are classic unconditional jumps to a label. The label itself points to the 
first instruction after the position.
* branch (e.g. with op_je) are simple conditional jumps.

# Notable commands
Note: This list is not completed. It will be expanded in the near future.
* **call_1n** calls a routine and ignores the result. the main difference between routines and jumps is that a routine call binds 16 local variables to the call.
* **jump** simple unconditional jump
* **conditional jumps** jumps depending on a condition
 * **je** a==b
 * **jl** a < b
 * **jg** a > b
 * **jz** a==0
* **quit** quits the programm
* **print** prints a z-encoded string
* **new_line** prints a linefeed
* **read_char** reads _one_ keystroke and saves the result
* arithmetic operators
 * add
 * div
 * sub
 * mul
* ...

# Editing files with a Hexeditor
* Actual Programmcode starts at byte 2048
* It is possible to read hex-numbers as opcodes, but you need to do some calculations if the opcode is not an 0-op (due to Parameter encoding)
 * 0x8f: call_1n
 * 0xb2: print
 * ...

# Variables
* Local variables are in the range 0x00 to 0x15, which offers the programmer 16 variables for each routine. 
* The rest of the space (0x10-0xff) is populated by global variables. The initial values are stored in a table which starts at the address given at byte 0x0c. 
* Each variable has 16 bit width.

#Unicode
There a two possibilities to print unicode:
* print_unicode
* unicode-table with 97 differents characters (155-251)