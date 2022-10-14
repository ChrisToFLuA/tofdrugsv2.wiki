Welcome to the tofdrugsv2 wiki!

# Issues registration
if you have any problem starting the resource, make sure you have :
* Install depencies with links in readme file
* start them before the tofdrugsv2 resource in your server.cfg
* active Options.Debug in drugsconfig.lua
* restart your server

then you can open an issue [open issue](https://github.com/ChrisToFLuA/tofdrugsv2/issues/new?assignees=ChrisToFLuA&labels=&template=issues.md&title=%5Binstallation%5D+or+%5Binuse%5D+-+issues)

# Installation
Before the first start of the script, be sure you have configured it correctly.
Then you need to restart your server with the dependencies (toflib / ox_lib installed and start before tofdrugsv2).

# Configuration
* the most important things to configure
```
Options.Debug = false               -- Config here the debug mode (true | false)
Options.afkf = false                -- config if the afk farm is allow (true | false)
Options.inventory = 'default'       -- config your inventory here (oxinventory | default)
Options.oxtarget = false            -- config if you want to use oxtarget

Options.mincopsh = 0                -- config here the minimum number of cops to harvest
Options.mincopsc = 0                -- config here the minimum number of cops to craft
Options.mincopss = 0                -- config here the minimum number of cops to sell to narcos
Options.mincopsnpc = 0              -- config here the minimum number of cops to sell to npc

Options.alertlspdw = 10             -- config here the % of chance that cops will be alerted when there's wholesale sell
Options.alertlspdnpc = 20           -- config here the % of chance that cops will be alerted when there's npc sell
Options.delayblip = 60000           -- config here the delay of the blip lspd when there' npc sell

Options.nonpc = 20                  -- config here the % of chance that npc refuse a sell
```
```
---------------------------------------------------------------------------------------------------------------------------
-- configure here if you want the script manage the item's script in DB, so you will modify here the field of these items
-- and the script manage the update and the creation of these items in your database.
-- ** the database must contain at least fields : 'name' - 'label' - 'weight' **
---------------------------------------------------------------------------------------------------------------------------
-- if you use ox_inventory, the tremendous work of the overextended team means that the ox_inventory will automatically
-- download new items added to the db into the items.lua file.
---------------------------------------------------------------------------------------------------------------------------

Options.ManageDB = false     -- (true | false)

itemstocreate = {
    -------------------------------------------------------------------- Items BDD -------------------------------------------------------------------
    {name = 'drug_cannabis', label = 'Weed', weight = 100},
    {name = 'drug_opium', label = 'Opium', weight = 100},
    {name = 'drug_lean', label = 'Lean', weight = 100},
    {name = 'drug_cocaine', label = 'Cocaine', weight = 100},
    {name = 'drug_lsd', label = 'LSD', weight = 100},
    {name = 'drug_ecstasy', label = 'Ecstasy', weight = 50},
    {name = 'drug_meth', label = 'Methamphetamine', weight = 100},
    {name = 'codein', label = 'Codeine', weight = 50},
    {name = 'ice', label = 'ice', weight = 50},
    {name = 'drink_sprunk', label = 'Sprunk', weight = 50},
    {name = 'cocaleaves', label = 'Coca Leaves', weight = 50},
    {name = 'gasoline', label = 'Gasoline', weight = 50},
    {name = 'solvent', label = 'Solvent', weight = 50},
    {name = 'carbon', label = 'Carbon', weight = 50},
    {name = 'hydrogen', label = 'Hydrogen', weight = 50},
    {name = 'oxygen', label = 'Oxygen', weight = 50},
    {name = 'nitrogen', label = 'Nitrogen', weight = 50},
    {name = 'jolly_ranchers', label = 'Jolly ranchers', weight = 50},
    {name = 'red_sulfur', label = 'Red sulfur', weight = 50},
    {name = 'liquid_sulfur', label = 'Liquid sulfur', weight = 50},
    {name = 'muriatic_acid', label = 'Muriatic acid', weight = 50},
    {name = 'ammonium_nitrate', label = 'Ammonium nitrate', weight = 50},
    {name = 'sodium_hydroxide', label = 'Sodium hydroxide', weight = 50},
    {name = 'pseudoefedrine', label = 'Pseudoefedrine', weight = 50},
    --------------------------------------------------------------------------------------------------------------------------------------------------
}
```

