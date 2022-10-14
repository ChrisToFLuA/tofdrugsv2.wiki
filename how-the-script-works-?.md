## script start
* When the script starts, the resource receives the different authentication keys, then loads the server-side config.
* Each time a client connects, the script will check if he is not 'police' or 'ambulance' to know if he should load the resource or not.Then the client receives its own authentication keys to authenticate the client/server relationship. Once the keys are issued and verified, the config loads on the client side and the functions run.

## afk farm
```
Options.afkf = false                -- config if the afk farm is allow (true | false)
```
this option allows you to craft or harvest without interruption until your inventory is full, you have no more resources on you or you stop the action.
### how to stop action ?
* Just push [E] if u don't use ox_target, or repeat the target action. when you do that, there's a notification like 'stop in progress' and the action will stop at the end of the timer circle.

## inventory
```
Options.inventory = 'default'       -- config your inventory here (oxinventory | default)
```
* All script functions related to inventory and items are written to be compatible with the default esx inventory, or ox_inventory, as well.

## target
```
Options.oxtarget = false            -- config if you want to use oxtarget
```
* The script is designed to work without any target as well as with the ox_target.

## minimum police for actions, delay and % of chances for alerts
```
Options.mincopsh = 0                -- config here the minimum number of cops to harvest
Options.mincopsc = 0                -- config here the minimum number of cops to craft
Options.mincopss = 0                -- config here the minimum number of cops to sell to narcos
Options.mincopsnpc = 0              -- config here the minimum number of cops to sell to npc
Options.alertlspdw = 10             -- config here the % of chance that cops will be alerted when there's wholesale sell
Options.alertlspdnpc = 20           -- config here the % of chance that cops will be alerted when there's npc sell
Options.delayblip = 60000           -- config here the delay of the blip lspd when there' npc sell
```

## Webhooks
* it is advisable to create your webhooks on a discord different from the main discord
* webhook cheat = webhook with information needed to ban offline a cheater (triggers research etc.)
* webhook stats = to let you know where is illegal on your server. When a player disconnects, global stats for manufacturing, processing, sales, etc. on your discord (can also be useful for refunds etc.).

## harvest items
* The drug system is preconfigured, but you can completely modify it if you want, as long as you respect the structure of the table.
you can add items for harvest, delete some, just make sure to keep the 'act' field intact at the end of the line, and report the items you create or delete in the 'itemstocreate' table if you have selected automatic management items by the script.