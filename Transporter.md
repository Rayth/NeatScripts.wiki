`TRP = "c:10k" //Specify troops to transport`
`RES = "w" //Res type ONLY.`
`DEST = "87,279"`
`//---- STOP EDITING ----//`

`bean = GetTroops(TRP)`
`execute "transport " + DEST + " " + TRP + " " + RES + ":" + city.getCarryingLoad(bean)`

This script is very simple. TRP is the troop you wish to use to transport, RES is resource type (w, i, f, s, g) and DEST is destination. This will only carry 1 resource type at a time, and the maximum amount the troops you specified can carry.