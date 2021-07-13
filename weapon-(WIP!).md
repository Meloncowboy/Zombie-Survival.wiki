# cl_init
    INC_CLIENT()
    
    SWEP.Slot =                                             --Num,武器左右順位
    SWEP.SlotPos =                                          --Num,武器上下順位

    SWEP.ViewModelFlip =                                    --true/false,used to css weapon.
    SWEP.ViewModelFOV =                                     --Num,First person view's FOV.

    SWEP.HUD3DBone = "Bone"
    SWEP.HUD3DPos = Vector(,,)                              --Num,Num,Num
    SWEP.HUD3DAng = Angle(,,)                               --Num,Num,Num
    SWEP.HUD3DScale =                                       --Num,HUD'size.

    SWEP.VElements = {}
    SWEP.WElements = {}
    SWEP.ViewModelBoneMods = {}
# init
    INC_SERVER()
# shard
    AddCSLuaFile()

    SWEP.PrintName = ""                       --Name
    SWEP.Description = ""                     --Name

    SWEP.Base = "weapon_zs_base"              --better to use "weapon_zs_base" or other "base",if u making new gun.

    SWEP.HoldType = ""                        --Name,see [more hold type](https://wiki.facepunch.com/gmod/Hold_Types)

    SWEP.ViewModel = ""                       --mdl
    SWEP.WorldModel = ""                      --mdl
    SWEP.ShowViewModel =                      --true/false
    SWEP.ShowWorldModel =                     --true/false
    SWEP.UseHands =                           --true/false
    SWEP.CSMuzzleFlashes =                    --true/false,CS火光?.

    SWEP.Primary.Damage =                     --Num
    SWEP.Primary.NumShots =                   --Num,how many bullet in one shot.
    SWEP.Primary.Delay =                      --Num
    SWEP.HeadshotMulti =                      --Num
    SWEP.Primary.KnockbackScale =             --Num,擊退尺度 Seditionist only ???
    SWEP.ReloadDelay =                        --Num,換彈延遲

    SWEP.Primary.Sound = Sound                  
    SWEP.ReloadSound = Sound(sound)        
    SWEP.ReloadFinishSound = Sound("weapons/zs_sawnoff/barreldown.ogg") sawedoff shotgun    Only
    SWEP.ReloadPlugSound = Sound("Weapon_Shotgun.Reload")   sawedoff shotgun            Only
    SWEP.DryFireSound = Sound("WeaponShotgun.Empty")     sawedoff shotgun            Only

    SWEP.Primary.ClipSize =                         --Num
    SWEP.RequiredClip =                             --Num,how many bullet need per shot.
    SWEP.Primary.ClipMultiplier =                   --Num/Num,未知?
    SWEP.Primary.Automatic =                        --true/false
    SWEP.Primary.Ammo = ""                          --子彈種類:pulse.smg1.ar2.357.buctshot and more
    GAMEMODE:SetupDefaultClip(SWEP.Primary)         --未知

    SWEP.ConeMax =                                --Num
    SWEP.ConeMin =                                --Num

    SWEP.FireAnimSpeed =                          --Num(-1 ~ 5)in sck

    SWEP.WalkSpeed = _                            --走路速度:SPEED_SLOWER    SPEED_SLOW        SPEED_NORMAL    SPEED_FAST        SPEEDFASTEST
    SWEP.ReloadSpeed =                            --Num

    SWEP.Recoil =                                 --Num,only affect first person view.
    SWEP.Pierces =                                --Num
    SWEP.TracerName = ""                          --Name,see [more tracer](https://wiki.facepunch.com/gmod/Effects) in game,u can make new tracer.
    SWEP.WallDivide =                             --Num,未知?
    SWEP.BounceMulti =                            --Num,跳彈倍率
    SWEP.LegDamage =                              --Num,腳傷害(跟緩速有關?)

    SWEP.Tier =                                   --Num
    SWEP.MaxStock =                               --Num

    SWEP.IronSightsPos = Vector(,,)               --Num,Num,Num
    SWEP.IronSightsAng = Vector(,,)               --Num,Num,Num