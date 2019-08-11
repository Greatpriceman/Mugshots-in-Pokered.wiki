For a particular NPC, you have that NPC's mug all thought out, and now you want to make sure it's on the screen by yesterday, take a look at [mugshotcalling.asm](https://github.com/Greatpriceman/Mugshots-in-Pokered/blob/master/mugshotcalling.asm) and look at the bottom snippet of code.


``QMMugshot::
	call MugshotLOAD_1
	call LoadQMMugshot
	call MugshotLOAD_2
	ret``

This routine will first call on the routine at the top of the document, which is `MugshotLOAD_1`, This routine ends in `call DisableLCD`, followed by `ret`, Now `QMMugshot` will call on `LoadQMMugshot`, which will be in main.asm if you've done it correctly, I recommend that you do the Mugshot first, then the code after that mugshot, keeping up this pattern for subsequent mugshots. In case you missed it in Step 1, here is the code for `LoadQMMugshot`

``LoadQMMugshot::
	ld hl, QMMug
	ld de, vChars1 + $400
	ld bc, $100
	ld a, BANK(QMMug)
	call FarCopyData2
	ret``

It looks like an ordinary 2bpp load routine that ends in `call FarCopyData2`, but I have `ret` there so it can return to the `QMMugshot` routine, which now has one more to call on... `MugshotLOAD_2`, which is actually part 3, but who am I kidding. This routine is straight ripped up from the code that puts down the Pokémon logo in the title screen, with a few differences. 

``MugshotLOAD_2::
	call EnableLCD
	coord hl, 1, 7 ; where the Mugshot itself will be placed
	ld a, $C0
	ld de, SCREEN_WIDTH
	ld c, 4 ; how many tiles until it needs to loop``
It'll be $C0 for a vanilla Pokered disassembly due to it being the first empty tile in VTiles1, which is the 5th row, there is room for 2 32x32 (4tilex4tile) mugshots. 

as for why EnableLCD is there, well, we still have to enable it, it's still disabled at this point, we need it disabled so it could load the mugshot properly with no corruption.

In the next step, we'll try to pin it on an NPC, and probably make one ourselves.
