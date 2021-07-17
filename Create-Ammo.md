# sh_globals.lua

here contained



    GM.AmmoNames[""] = ""     --ammoname,Name,Name which show in inventory.

    GM.AmmoModels[""] = ""    --ammoname,mdl.

    GM.AmmoIcons[""] = ""     --ammoname,iconname

# sh_options.lua

    GM.AmmoCache[""] =        --ammoname,Num,how many you got in resupply.(test)

    GM.AmmoResupply = table.ToAssoc({""})   --it have all ammo you can get in resupply.(test)

# shared.lua

    game.AddAmmoType({name = ""})   --"foodname",this code must be inside "function GM:AddCustomAmmo()".

# Tips

* You can give yourself ammo by using ulx

    !giveammo (Ammo Amount) (Ammo Type) (players)

* Deployment need ammo too