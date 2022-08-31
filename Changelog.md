# Changes in v2.2
* New exclusive port of the original map “Slough of Despair” (MAP18) by Wavy.
* Ported the “skinface” intermission background from the original game.
* Added support for playback of uncompressed 8-bit and IMA ADPCM-compressed 4-bit WAV files.
* The ZGM music file format has been upgraded to support PCM samples (reserved for future use) and is now part of SGDK’s XGM toolset.
* Fixed bug in the sound mixer which resulted in stereo channels being swapped around occasionally.
* Added CD/32X+ volume slider to the audio menu.
* Tweaked MegaSD detection timeout - fixes compatibility issues with MD+ on the MegaEverdrive Pro.
* The status bar now displays the “mowdown” face upon taking damage from environmental hazards.
* The 252 pixels-wide screen mode has been widened to 256 pixels.
* Fixed spectre’s position being off on the finale screen.
* The punch impact sound has been re-added to the game.
* A different tile is now used for the final text briefing background.
* Improved framerate in the menus.
* Added 100% completion color indication to the kills/items/secret counters on the automap.

# Changes in v2.1
Fixed regressions:
* * SegaCD audio support didn’t work
* * Random ‘R_FlatNumForName: not found’ error in 320px mode
* * Glowing lights were broken
* * Gradient lighting on floors and ceilings was broken
* Sprites would sometimes partially or completely disappear in 320px mode
* Fixed an old Jaguar Doom bug related to item collection, where if the player was touching multiple items simultaneously, neither item would be picked up if at least one of them was maxed out in inventory
* Fixed bug where sprites would sometimes become visible through walls depending on the sector’s relative floor height
* Fixed bug where the game would freeze if player’s ammo count was greater than 999
* Fixed the attack speed of shotgun guys not being consistently doubled in nightmare mode
* PWM frequency increased from 30Hz to 70Hz, reducing the maximum latency for in-game sounds from 33ms to 14ms
* Some of the game’s assets received color restoration treatment
* Improved rendering performance in high resolution modes
* The 320px mode screen size reduced from 184 to 180 pixels
* Optimized maps loading time
* Added support for custom finale text and background to the DMAPINFO lump
