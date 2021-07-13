# cl_init
    INC_CLIENT()

    SWEP.Slot =                                        --Num,left to right.
    SWEP.SlotPos =                                     --Num,up to down.

    SWEP.ViewModelFlip =                               --true/false,used to css weapon.
    SWEP.ViewModelFOV =                                --Num,First person view's FOV.

    --SWEP.HUD3DBone = "Bone"
    --SWEP.HUD3DPos = Vector(,,)                              --Num,Num,Num
    --SWEP.HUD3DAng = Angle(,,)                               --Num,Num,Num
    --SWEP.HUD3DScale =                                       --Num,HUD'size.

    SWEP.VElements = {}
    SWEP.WElements = {}
    SWEP.ViewModelBoneMods = {}
# init
    INC_SERVER()
# shared
    AddCSLuaFile()

    SWEP.PrintName = ""                              --Name
    SWEP.Description = ""                            --Name

    SWEP.Base = "weapon_zs_basemelee"

    SWEP.DamageType = DMG_CLUB,DMGSLASH              --

    SWEP.HoldType = ""                               --Name,see #1

    SWEP.ViewModel = ""                              --mdl
    SWEP.WorldModel = ""                             --mdl
    SWEP.ShowViewModel =                             --true/false
    SWEP.ShowWorldModel =                            --true/false
    SWEP.UseHands =                                  --true/false

    SWEP.MeleeDamage =                               --Num
    SWEP.MeleeRange =                                --Num
    SWEP.MeleeSize =                                 --Num,?
    SWEP.MeleeKnockBack =                            --Num
    SWEP.Primary.Delay =                             --Num

    SWEP.WalkSpeed =                                 --

    SWEP.UseMelee1 =                                 --true/false,?

    SWEP.SwingTime =                                 --Num,
    SWEP.SwingRotation = Angle(,,)                   --Num,Num,Num
    SWEP.SwingOffset = Vector(,,)                    --Num,Num,Num
    SWEP.SwingHoldType = ""                          --melee,?

    SWEP.Tier =                                      --Num
    SWEP.MaxStock =                                  --Num

    SWEP.HitDecal = ""                               --Name,see #2
    SWEP.HitAnim = ACT_VM_MISSCENTER                 --Name

    SWEP.Unarmed =                                   --true/false,
    SWEP.Undroppable =                               --true/false,
    SWEP.NoPickupNotification =                      --true/false
    SWEP.NoDismantle =                               --true/false

    SWEP.AllowQualityWeapons =                       --true/false,
    SWEP.Culinary =                                  --true/false,
    SWEP.NoGlassWeapons =                            --true/false,
    
    --SWEP.HitGesture = ACT_HL2MP_GESTURE_RANGE_ATTACK_MELEE --Name
    --SWEP.MissGesture = SWEP.HitGesture                     --Name

    --SWEP.NoHolsterOnCarry =                        --true/false
    --SWEP.HealStrength = 1                          --Num
    --SWEP.NoPropThrowing =                          --true/false

## resources

1.[More hold type](https://wiki.facepunch.com/gmod/Hold_Types).

2.[More decal](https://wiki.facepunch.com/gmod/util.Decal).
