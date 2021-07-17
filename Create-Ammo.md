# sh_globals.lua

here contained

deployment need ammo too

    GM.AmmoNames[""] = ""     --ammoname,Name,Name which show in inventory.

    GM.AmmoModels[""] = ""    --ammoname,mdl.

    GM.AmmoIcons[""] = ""     --ammoname,iconname

# sh_options.lua

    GM.AmmoCache[""] =        --ammoname,Num,how many you got in resupply.(test)

    GM.AmmoResupply = table.ToAssoc({""})   --it have all ammo you can get in resupply.(test)

# shared.lua

    game.AddAmmoType({name = ""})   --"foodname",this code must be inside "function GM:AddCustomAmmo()".
