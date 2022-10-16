# Release 1.1.0
* fixed the craft function to avoid the glitch
* fixed the sellnarcos function to avoid the glitch
* fixed the sellnpc function to avoid the glitch
* addition in the drugsconfig.lua of the 'zonenointeract' table in order to create zones without npc interactions (ex: lspd, ems etc.)

## how to update ?
keep the old drugsconfig.lua and replace the other script files
add in the old drugsconfig.lua line 143 :
```
------------------------------------------------------- Interaction NPC ---------------------------------------------------
-- configure here the zones without interactions with the npc
---------------------------------------------------------------------------------------------------------------------------

zonenointeract = {
    {name = 'lspd', coord = {x = 446.6769, y = -984.1450, z = 30.6783}, radius = 30},
    {name = 'hospital', coord = {x = 341.4593, y = -1397.6702, z = 32.4981}, radius = 100},
}
```