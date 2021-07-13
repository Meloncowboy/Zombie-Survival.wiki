# weapon_zs_f_.lua
    AddCSLuaFile()

    SWEP.Base = "weapon_zs_basefood"

    SWEP.PrintName = ""           --Name

    if CLIENT then
        SWEP.VElements = {}
        SWEP.WElements = {}
        SWEP.ViewModelBoneMods = {}
    end

    SWEP.ViewModel = ""          --mdl
    SWEP.WorldModel = ""         --mdl

    SWEP.Primary.Ammo = ""       --"foodname",evey food need they own ammo to work.

    SWEP.FoodHealth =            --Num
    SWEP.FoodEatTime =           --Num
    SWEP.FoodIsLiquid =          --true/false,
# food's Ammo
Adding food need to complete below too.

in gamemode/sh_globals.lua , add

    GM.AmmoNames[""] = ""           --"foodname" and name display to player.

in gamemode/shared.lua , add

    game.AddAmmoType({name = ""})   --"foodname",this code must be inside "function GM:AddCustomAmmo()".