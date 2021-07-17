# sh_globals.lua

here contained



    GM.AmmoNames[""] = ""     --ammoname,Name,Name which show in inventory.

    GM.AmmoModels[""] = ""    --ammoname,mdl.

    GM.AmmoIcons[""] = ""     --ammoname,iconname

# sh_options.lua

    GM.AmmoCache[""] =        --ammoname,Num,how much you get in resupply.(other?)

    GM.AmmoResupply = table.ToAssoc({""})   --adding it you will able select ammo type for resupply in inventory.

# shared.lua

    game.AddAmmoType({name = ""})   --"foodname",this code must be inside "function GM:AddCustomAmmo()".

# Tips

* You can give yourself ammo by using ulx

    !giveammo (Ammo Amount) (Ammo Type) (players)

* Deployment need ammo too