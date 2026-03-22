This page contains some ASM code that shows how the SNES controllers can be read.

All code is in [ACME Assembler](https://sourceforge.net/projects/acme-crossass/) syntax but it can be trivially adapted to any assembler.

## How To Use
During initialization of your program add:
```asm
	jsr nssoup_setup
```

Then, whenever you want to read the controller, do:
```asm
	jsr nssoup_read
```

Results will be stored in a 16-bit word per controller (`ctrl1` and `ctrl2`).
The lowest 12 bits represent a button each, see the constants below for more information.
The high nibble of the high byte can be used for controller detection as such:
```asm
	lda ctrl1 + 1                            ; Or ctrl2 + 1, of course
	and #SNES_DETECT_MASK
	cmp #SNES_DETECT_MASK
	bcc .not_detected

	; We have a SNES controller!
	nop
	;...
	
.not_detected:	
	nop
	; ...
```

## Library
```asm
; SNES Controller Library
; SukkoPera <software@sukkology.net> - March 2026

BIT_CLOCK = 1 << 7
BIT_LATCH = 1 << 6
BIT_P1_DATA0 = 1 << 1
BIT_P2_DATA0 = 1 << 0

BITS_INPUT = BIT_P1_DATA0 | BIT_P2_DATA0    ; Userport bits that must always be kept HIGH (so that they act as INPUTs)

USERPORT = $fd10

; These are scratch bytes for the controller read routines, they are kept in zero-page for speed but this is not strictly
; necessary.
ZP_SCRATCH1 = $d0
ZP_SCRATCH2 = $d1

; These values can be used to test the FIRST (low) byte of controller data, even though my recommendation would be to
; check the individual bits by lsr'ing them into the carry but one by one. Clear (0) means pressed.
DIR_RIGHT       = (1 << 0)
DIR_LEFT        = (1 << 1)
DIR_DOWN        = (1 << 2)
DIR_UP          = (1 << 3)
BTN_START       = (1 << 4)
BTN_SELECT      = (1 << 5)
BTN_Y           = (1 << 6)
BTN_B           = (1 << 7)

; These values can be used to test the SECOND (high) byte of controller data
BTN_R           = (1 << 0)
BTN_L           = (1 << 1)
BTN_X           = (1 << 2)
BTN_A           = (1 << 3)

SNES_DETECT_MASK = $0f

; Controller status will be stored in these 16-bit words, one bit per button, according to the masks above
ctrl1      !word $0000
ctrl2      !word $0000

;-----------------------------------------------------------------------------------------------------------------------
; Set things up in order to be able to poll SNES controllers
; CLOB: A
;-----------------------------------------------------------------------------------------------------------------------
nssoup_setup:
	lda #(BIT_CLOCK | BITS_INPUT)   ; Start with latch low
	sta USERPORT
	rts

;-----------------------------------------------------------------------------------------------------------------------
; Read controller data (directions and buttons for all controllers)
; OUT: ctrl1=Data for controller 1, ctrl2 = Data for controller 2
; CLOB: A, X
;-----------------------------------------------------------------------------------------------------------------------
nssoup_read:
	; Latch data
	lda #(BIT_LATCH | BIT_CLOCK | BITS_INPUT)  ; Latch+clock high...
	sta USERPORT
	lda #(BIT_CLOCK | BITS_INPUT)       ; ... then latch back low (6502 is so slow that 4021 minimum times should always
	sta USERPORT                        ; be respeced, as they are hundreds of nanoseconds)

	; Now shift in 2 bytes!
.first_byte:
	jsr shift_in
	lda ZP_SCRATCH1
	sta ctrl1
	lda ZP_SCRATCH2
	sta ctrl2

.second_byte:
	jsr shift_in
	lda ZP_SCRATCH1
	eor #$0f							; For detection, comment out if not required
	sta ctrl1 + 1
	lda ZP_SCRATCH2
	eor #$0f							; As above
	sta ctrl2 + 1
     
	; Third byte is only used for detection - Can be commented out if not required
	jsr shift_in
	lda ZP_SCRATCH1
	and ctrl1 + 1
	sta ctrl1 + 1
 	lda ZP_SCRATCH2
	and ctrl2 + 1
	sta ctrl2 + 1
	   
	rts

;-----------------------------------------------------------------------------------------------------------------------
; Shift in one byte data per controller, one bit at a time
;
; Data transfer with the 4021 chip inside the controller should happen in a similar fashion to SPI mode 2: Data gets
; sampled on the falling edge and shifted out on the rising edge. Unfortunately this triggers bug 2053 in VICE, so we
; resort to sampling the data and then quickly pulsing the clock down and back up.
;
; OUT: ZP_SCRATCH1=Data for controller 1, ZP_SCRATCH2=Data for controller 2
; CLOB: A, X
;-----------------------------------------------------------------------------------------------------------------------
shift_in:
	; Note there is no need to clear the scratch bytes, as we are rotating all of their bits anyway
	ldx #8

.readbit:
	; Well, this will need to be adapted if the data bit changes, but it is probably faster
	lda USERPORT
	eor #$ff					; The hardware works active-low but we want 1 to mean "pressed"
	lsr a
	rol ZP_SCRATCH2
	lsr a
	rol ZP_SCRATCH1

	; Move on to next bit by pulsing clock
	lda #(BITS_INPUT)                   ; Clock low - Doing it here avoids VICE bug
	sta USERPORT
	lda #(BIT_CLOCK | BITS_INPUT)       ; Clock high
	sta USERPORT

	dex                     ; On with next bit, if any
	bne .readbit

	rts
```