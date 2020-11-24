	76543210					
07	00000111	Y	Y	Zxpand	ZXpand_IO_Write	ZXpand_IO_Read
0F	00001111	Y		ZON-X (modified) / Zxpand / MrX	sound_ay_write / data	
0F	00001111	Y		MMC-IF Card Select		
17	00010111					
1F	00011111	Y		ZON-X (original) / Zxpand / MrX	sound_ay_write / data	
1F	00011111	*	Y	Kempston Joystick	*	Joystick
1F	00011111			MMC-IF PIPO		
27	00100111	Y	Y	8255 Port A		
2F	00101111	Y	Y	8255 Port B		
37	00110111	Y	Y	8255 Port C		
3F	00111111	Y		AY_TYPE_FULLER	SelectAYReg	
3F	00111111	Y		8255 Command (WO!)		
47	01000111	Y	Y	PIO2 PIO Port A		
4F	01001111	Y	Y	PIO2 PIO Port B		
57	01010111	Y		PIO2 PIO Command A		
5F	01011111	Y		AY_TYPE_FULLER	sound_ay_write	
5F	01011111		Y	HIRESMEMOTECH		MemotechMode
5F	01011111	Y		PIO2 PIO Command B		
67	01100111	Y		(Centronics-Printerport)		
6F	01101111	Y		Centronics-Printerport		
73	01110011	Y	Y	TS2050	d8251writeDATA	d8251readDATA
77	01110111	Y	Y	TS2050	d8251writeCTRL	d8251readCTRL
77	01110111	Y		RAMDISK Latch (48k)		
7F	01111111	Y		EEPROM-Latch (8k)		
7F	01111111			ULA replacement (Andy Rea)		
87	10000111	Y	Y	SIO Port A		
8F	10001111	Y	Y	SIO Port B		
97	10010111	Y		SIO Command A		
9F	10011111	Y		SIO Command B		
A7	10100111	Y	Y	CTC 0		
AF	10101111	Y	Y	CTC 2		
B7	10110111	Y	Y	CTC 1		
BF	10111111	Y	Y	CTC 3		
BF	10111111	Y	Y	Spectrum FLOPPYZX1541	ZX1541PORT=Data	ZX1541PORT
C7	11000111	Y		d8255_write	D8255PRTA	
C7	11000111	Y	Y	PIO3 PIO Port A		
CF	11001111	Y	Y	ZON-X (original) / Zxpand / MrX	SelectAYReg / Latch	sound_ay_read / data
CF	11001111	Y		d8255_write	D8255PRTB	
CF	11001111	Y	Y	PIO3 PIO Port B		
D7	11010111	Y		d8255_write	D8255PRTC	
D7	11010111	Y		PIO3 PIO Command A		
DD	11011101	Y	Y	AY_TYPE_ACE	SelectAYReg	sound_ay_read / data
DF	11011111	Y		AY_TYPE_ACE	sound_ay_write	
DF	11011111	Y	Y	ZON-X (modified) / Zxpand / MrX	SelectAYReg / Latch	sound_ay_read / data
DF	11011111	Y		PIO3 PIO Command B		
DF	11011111		Y	Mikro-Gen Joystick		
E7	11100111					
EF	11101111					
F7	11110111					
FB	11111011	Y	Y	ZX Printer	A2 low, WritePort	ReadPort
FD	11111101	Y		ULA	A1 low	
FE	11111110	Y		ULA	A0 low	
FF	11111111	Y	Y	ULA (Load & Save routines)		
