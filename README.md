Nand to Tetris - I Capstone: Make the Computer Draw a Box
	
Student	Vedansh Rawat
Roll number	2501730362
K	62 (last two digits of the roll number)
Course	Nand to Tetris - I (ETCNTC301), School of Engineering & Technology, K.R. Mangalam University
Personal parameters (K = 62)
Item	Calculation	Result
Start row	K	62 (rows 62 to 81)
Height	given	20 rows
Width	16 x ((62 mod 4) + 1) = 16 x 3	48 pixels = 3 words per row
Start address	16384 + 32 x 62	18368
Assembler feature	62 mod 3 = 2	Warning when a label is defined twice
Folder contents
File	Purpose
CPU.hdl, Memory.hdl, Computer.hdl	Part A - the Hack computer (HDL)
ALU.hdl	Gate-level ALU (Project 2 style). CPU.hdl uses the built-in ALU.
assembler.py	Part B - two-pass Hack assembler in Python, with the duplicate-label warning
Box.asm, Box.hack	Part C - box program (also draws the roll number beside the box) and its binary
Box_plain.asm, Box_plain.hack	Box program without the roll-number text
index.html	Browser dashboard: roll number and K, HDL viewer, assembler playground, CPU and screen emulator
tests/	Add.asm, Max.asm, Rect.asm, DupLabel.asm and their .hack outputs, plus the duplicate-label warning output
How to run

Assembler

python assembler.py Box.asm            # writes Box.hack
python assembler.py tests/DupLabel.asm # prints: Warning: Line 5: duplicate label 'LOOP' (first defined on line 2)

Box program in the official CPU Emulator

Open the Nand to Tetris Web IDE (or desktop CPU Emulator).
Load Box.hack, set the speed to Fast, and enable the keyboard.
Hold any key: the black box appears at row 62. Release it: the box disappears.

HDL tests (official Hardware Simulator) Copy CPU.hdl, Memory.hdl and Computer.hdl into the Project 5 folder and run CPU.tst, Memory.tst and ComputerAdd.tst / ComputerMax.tst / ComputerRect.tst. The ALU, ARegister, DRegister, PC, RAM16K, Screen, Keyboard and ROM32K chips are used as built-in chips.

Dashboard Double-click index.html to open it in a browser. Use the PART B tab for the assembler playground (try the Duplicate Label Test preset) and PART C to hold a key and draw the box.

How the assembler works
Pass 1: remove comments and blank lines; record each (LABEL) with the address of the next real instruction. A repeated label prints a warning with both line numbers.
Pass 2: translate each line to 16 bits. @value becomes 0 plus 15 bits; names are looked up in the symbol table, and new variables get RAM addresses from 16. A C-instruction is 111 + comp + dest + jump.
Box program summary

Box.asm reads KBD (24576) in an endless loop. A key held sets color to -1 (black), otherwise 0 (white). It then writes color to 3 words per row for 20 rows starting at 18368, adding 32 between rows, and jumps back to check the keyboard. The same loop therefore draws and erases the box.
