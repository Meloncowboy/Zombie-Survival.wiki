# cl_init

# init

# shard
    AddCSLuaFile()

    SWEP.PrintName = "NAME"                不是你的名子
    SWEP.Description = "NAME"                註解

    SWEP.Slot = Num                                    --武器左右順位
    SWEP.SlotPos = Num                                 --武器上下順位

    if CLIENT then

        SWEP.ViewModelFlip =                                    --true/false,是否翻轉(CS運用)
    SWEP.ViewModelFOV =                                     --Nun,First person FOV

        SWEP.HUD3DBone = "Bone"                                 --HUD bone
        SWEP.HUD3DPos = Vector(Num,Num,Num)    HUD位子
        SWEP.HUD3DAng = Angle(Num,Num,Num)    HUD角度
        SWEP.HUD3DScale =                                       --Num,HUD size
        SWEP.VElements = {}                                     --SCK第一人稱數據
        SWEP.WElements = {}                                     --SCK第三人稱數據

    end

    SWEP.Base = "weapon_zs_base"            基本 或 借用別的武器基礎

    SWEP.ViewModel = "Model"                   第一人稱model
    SWEP.WorldModel = "Model"                 第三人稱model
    SWEP.UseHands = True or False              顯示手
    SWEP.CSMuzzleFlashes = True or False CS火光?

    SWEP.Primary.Damage = Num                傷害
    SWEP.Primary.NumShots = Num            一發射多少
    SWEP.Primary.Delay = Num                    發與發的間隔
    SWEP.HeadshotMulti = Num                  暴頭倍率
    SWEP.Primary.KnockbackScale = Num 擊退尺度 Seditionist only ???
    SWEP.ReloadDelay = Num    換彈延遲

    SWEP.Primary.Sound = Sound                    射擊音效
    SWEP.ReloadSound = Sound(sound)        換彈音效
    SWEP.ReloadFinishSound = Sound("weapons/zs_sawnoff/barreldown.ogg") sawedoff shotgun    Only
    SWEP.ReloadPlugSound = Sound("Weapon_Shotgun.Reload")   sawedoff shotgun            Only
    SWEP.DryFireSound = Sound("WeaponShotgun.Empty")     sawedoff shotgun            Only

    SWEP.Primary.ClipSize = Num                          彈夾容量
    SWEP.RequiredClip = N                                      每一發所需要的子彈
    SWEP.Primary.ClipMultiplier = Num/Num    未知?
    SWEP.Primary.Automatic = True or False      是否自動
    SWEP.Primary.Ammo = ""                               子彈種類:pulse        smg1    ar2    357    buctshot        more
    GAMEMODE:SetupDefaultClip(SWEP.Primary)    未知

    SWEP.ConeMax = Num        最大準新
    SWEP.ConeMin = Num         最小準新

    SWEP.WalkSpeed = _         走路速度:SPEED_SLOWER    SPEED_SLOW        SPEED_NORMAL    SPEED_FAST        SPEEDFASTEST
    SWEP.ReloadSpeed = Num換彈所需秒數

    SWEP.Recoil = Num              後座力
    SWEP.Pierces =     Num        穿透力
    SWEP.TracerName = ""      撇光材質:AR2Tracer    tracer_colossus    none?
    SWEP.WallDivide = Num    未知?
    SWEP.BounceMulti = Num   跳彈倍率
    SWEP.LegDamage = Num    腳傷害(跟緩速有關?)


    SWEP.Tier = Num                   階級
    SWEP.MaxStock = Num        購買上限

    SWEP.IronSightsPos = Vector(Num,Num,Num)        鐵瞄位子    SCK鐵瞄數據
    SWEP.IronSightsAng = Vector(Num,Num,Num)        鐵瞄角度    SCK鐵瞄數據