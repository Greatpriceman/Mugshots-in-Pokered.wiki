Mugshots are nothing if they're not attached to an NPC, so let's do that before we wind up breaking our game as a joke.

included in this file is a version of [RedsHouse2F.asm](https://github.com/Greatpriceman/Mugshots-in-Pokered/blob/master/scripts/RedsHouse2F.asm), we have two new routines loaded onto this (Which will be relevant in step 4 should you want to implement a new NPC for the map. This requires TX_ASM if it originally pointed to text only. If TX_ASM in the routine, plug in the code BEFORE the `ld hl, (Insert Text TX_FAR Here)` code and you're good to go.

The code

``	farcall QMMugshot
	ld c, 30
	call DelayFrames``

The reason it's doing a `farcall` is because it has to go to another bank to see the code, which is Bank 30 from step 1. the 30 will be the number of frame to wait until calling another command.


The next & Final step will be to make a little test NPC.
