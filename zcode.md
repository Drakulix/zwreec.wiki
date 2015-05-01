für mehr informationen bezüglich zcode

http://inform-fiction.org/zmachine/standards/z1point1/index.html  
http://ifarchive.giga.or.at/if-archive/infocom/interpreters/specification/zspec02/zmach06e.pdf


# aufbau

                                    bytes
    header                          0-63
    alphabet                        64-141
    header extension table          142-149 (kann selbst definiert werden)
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


# strings:

    B2 72 97 45 25 F4 05 BA (print world)
    B2 72 91 45 25 F4 05 BA (print wolld)

B2 ist opcode 178, entspricht also "print __literal-string__"
3 buchstaben entsprechen 2 byte, wobei das 1. bit das "ist zu ende" bit ist.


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

die speicheradresse für die zeichen steht im header im 52.byte. falls die 0 ist, liegt bei z8 die tabelle ab dem 64.byte.
von der dezimalzahl zur speicheradresse geht es in indem die zahl mit 6 subtrahiert und mit 64 addiert wird. z.b.: w entspricht 28, 28-6+64.

# jumps
es gibt mehrere arten an jumps und benutzen unterschiedliche modelle für die adresse wohin gesprungen werden soll (vgl write_jumps)
* routine (sprint z.b mit op_call_n zu einer routine); eine routine muss bei einer durch 8 teilbaren speicheradresse liegen, am 0. byte dieser adresse befindet sich die anzahl der lokalen variablen in der routine, gefolgt von den initialwerten
* jumps (z.b. mit op_jump) sind sprünge zu einem label. am "ort" der labels befindet sich der befehl für die 1. anweisung nach einem label.
* branch (z.b. bei op_je) sind sprünge mit einer bedingung.

# wichtige befehle
diese liste ist unvollständig und kann ich in zukunft noch ändern
* **call_1n** ruft eine routine auf (und wirft das result weg). im vgl zu labels bieten routinen 16 lokale variablen.
* **jump** springt zu einem label
* **vergleichs** springt zu einem label, wenn eine bedingung erfüllt ist
 * **je** a==b
 * **jl** a < b
 * **jg** a > b
 * **jz** a==0
* **quit** beendet das programm
* **print** gibt einen z-encdodierten string aus
* **new_line** gibt einen zeilenumbruch aus
* **read_char** liest _eine_ tastatureingabe aus und speichert diese in einer variable
* operatoren
 * add
 * div
 * sub
 * mul
* ...

# arbeiten im hexeditor
* das wichtigste steht aktuell ab position 2048
* hex-zahlen um auf op-codes zu schließen (geht praktisch nur bei den 0OP-codes "einfach", weil diese keine kodierunk für die kommenden argumente / parameter enthalten)
 * 0x8f: call_1n
 * 0xb2: print
 * ...

# variablen
* lokale variablen nutzen (0x00-0x15), rede routine kann also 16 variablen nutzen. diese werden nach der routine initalisiert (siehe "routine" in jumps)
* globale variablen gibt es insgesamt 240 (0x10-0xff), die initialisierungstabelle geht bei der speicheradresse los, die unter 0x0c angegeben wurde
* haben als wert 2 bytes zur verfügung