in order to have mugshots, we must first make them, as they will be in the final game.

The first step is to make a 32x32 (or 4 tile x 4 tile) mugshot. For the sake of convienence, use this Question mark mugshot, which can represent just about anything.

![](https://github.com/Greatpriceman/Mugshots-in-Pokered/blob/master/mugshot/QuestionMark.png)


You'll need to have this in a folder marked "mugshots" you can place this folder anywhere, as long as you make sure your disassembly can find it.


Next, we have to make a bank $30, since this would be in main.asm, it's not shown here. however, you can place it at the end of the file as such.


INCLUDE "engine/overworld/elevator.asm"

INCLUDE "engine/items/tm_prices.asm"

+ SECTION "mugshots",ROMX,BANK[$30]
+ INCLUDE "mugshotcalling.asm"
+ QMMug:		INCBIN "mugshot/QuestionMark.2bpp"
+ LoadQMMugshot::
+	ld hl, QMMug
+	ld de, vChars1 + $400
+	ld bc, $100
+	ld a, BANK(QMMug)
+	call FarCopyData2
+	ret

FarCopyData2 will work, but not without disabling the LCD, as for mugshotcalling.asm, you can use it to call up those new fancy mugshots.