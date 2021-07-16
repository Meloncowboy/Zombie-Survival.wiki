# cl_init
    INC_CLIENT()
    
    SWEP.Slot =                                             --Num,left to right.
    SWEP.SlotPos =                                          --Num,up to down.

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
# shared
    AddCSLuaFile()

    SWEP.PrintName = ""                       --Name
    SWEP.Description = ""                     --Name

    SWEP.Base = "weapon_zs_base"              --better to use "weapon_zs_base" or other "base",if u making new gun.

    SWEP.HoldType = ""                        --Name,see #1

    SWEP.ViewModel = ""                       --mdl
    SWEP.WorldModel = ""                      --mdl
    SWEP.ShowViewModel =                      --true/false
    SWEP.ShowWorldModel =                     --true/false
    SWEP.UseHands =                           --true/false
    SWEP.CSMuzzleFlashes =                    --true/false

    SWEP.Primary.Damage =                     --Num
    SWEP.Primary.NumShots =                   --Num,how many bullet in one shot.
    SWEP.Primary.Delay =                      --Num
    SWEP.HeadshotMulti =                      --Num
    SWEP.Primary.KnockbackScale =             --Num,unknown,
    --SWEP.ReloadDelay =                      --Num,mostly used in baseshotgun,only affect delay between shot and next shot.

    SWEP.Primary.Sound = Sound("")                    --sound
    SWEP.ReloadSound = Sound("")                      --sound
    --SWEP.ReloadFinishSound = Sound("")              --sound,only 2 weapon used
    --SWEP.DryFireSound = Sound("")                   --sound,only 4 weapon used,default is Sound("Weapon_Pistol.Empty")

    SWEP.Primary.ClipSize =                         --Num
    SWEP.RequiredClip =                             --Num,how many bullet "need" per shot,affect ClipSize and HUD.
    --SWEP.Primary.ClipMultiplier =                 --Num/Num,unknown.useless,used in owens.peashooter and slinger.
    SWEP.Primary.Automatic =                        --true/false
    SWEP.Primary.Ammo = ""                          --Name,pulse.smg1.ar2.357.buctshot and more.
    GAMEMODE:SetupDefaultClip(SWEP.Primary)         --未知

    SWEP.ConeMax =                                --Num
    SWEP.ConeMin =                                --Num

    SWEP.FireAnimSpeed =                          --Num(-1 ~ 5)in sck,affect fire animation speed.
    SWEP.ReloadSpeed =                            --Num(-1 ~ 5),affect reload animation speed.

    SWEP.WalkSpeed = _                            --走路速度:SPEED_SLOWER    SPEED_SLOW        SPEED_NORMAL    SPEED_FAST        SPEEDFASTEST

    SWEP.Recoil =                                 --Num ,only affect first person view.
    SWEP.TracerName = ""                          --Name ,see 2# ,u can make new tracer.
    SWEP.LegDamage =                              --Num,腳傷害(跟緩速有關?)

    SWEP.Tier =                                   --Num
    SWEP.MaxStock =                               --Num

    SWEP.IronSightsPos = Vector(,,)               --Num,Num,Num
    SWEP.IronSightsAng = Vector(,,)               --Num,Num,Num
## resources

1.[More hold type](https://wiki.facepunch.com/gmod/Hold_Types).

2.[More tracer](https://wiki.facepunch.com/gmod/Effects)

3.[gun](https://docs.google.com/spreadsheets/d/1CtJmITS3JGhSyW9Khin8IRXKogptNY--ShcuHnE08oo/edit#gid=0)

# Specialized
It need other code in order to work
## shared 
###  Pierces from weapon_zs_seditionist.lua / weapon_zs_colossus.lua
Num must be 2 or above,Num = 2 you can hit 1 zombie,Num = 3 you can hit 2 zombie and so on.

    SWEP.Pierces =                                --Num

    function SWEP:ShootBullets(dmg, numbul, cone)
        local owner = self:GetOwner()
        self:SendWeaponAnimation()
        owner:DoAttackEvent()

        local dir = owner:GetAimVector()
        local dirang = dir:Angle()
        local start = owner:GetShootPos()

        dirang:RotateAroundAxis(dirang:Forward(), util.SharedRandom("bulletrotate1", 0, 360))
        dirang:RotateAroundAxis(dirang:Up(), util.SharedRandom("bulletangle1", -cone, cone))

        dir = dirang:Forward()
        local tr = owner:CompensatedPenetratingMeleeTrace(4092, 0.01, start, dir)
        local ent

        local dmgf = function(i) return dmg * (1 - 0.1 * i) end

        owner:LagCompensation(true)
        for i, trace in ipairs(tr) do
            if not trace.Hit then continue end
            if i > self.Pierces - 1 then break end

            ent = trace.Entity

            if ent and ent:IsValid() then
                owner:FireBulletsLua(trace.HitPos, dir, 0, numbul, dmgf(i-1), nil, self.Primary.KnockbackScale, "", self.BulletCallback, self.Primary.HullSize, nil, self.Primary.MaxDistance, nil, self)
            end
        end
        owner:FireBulletsLua(start, dir, cone, numbul, 0, nil, self.Primary.KnockbackScale, self.TracerName, self.BulletCallback, self.Primary.HullSize, nil, self.Primary.MaxDistance, nil, self)
        owner:LagCompensation(false)
    end
### BounceMulti from weapon_zs_magnum.lua
only one bounce after hit wall ,dmg = dmg x Num ,broken with SWEP.Pierces.

    SWEP.BounceMulti =                            --Num

    function SWEP.BulletCallback(attacker, tr, dmginfo)
        local ent = tr.Entity
        if SERVER and tr.HitWorld and not tr.HitSky then
            local hitpos, hitnormal, normal, dmg = tr.HitPos, tr.HitNormal, tr.Normal, dmginfo:GetDamage() * attacker:GetActiveWeapon().BounceMulti
            timer.Simple(0, function() DoRicochet(attacker, hitpos, hitnormal, normal, dmg) end)
        end

        if SERVER then
            local wep = attacker:GetActiveWeapon()
            if wep.Branch == 1 and ent:IsValidZombie() then
                wep:SetDTInt(9, wep:GetDTInt(9) + 1)
            end
        end
    end
    
### WallDivide from weapon_zs_longarm.lua
bounce like above,shoot 6 bullet after bounce,but dmg = dmg / Num ,u can adjuct how many bullet bounce.

    SWEP.WallDivide =                             --Num

    local function DoRicochet(attacker, hitpos, hitnormal, normal, damage)
        attacker.RicochetBullet = true
        if attacker:IsValid() then
            local aw = attacker:GetActiveWeapon()
            attacker:FireBulletsLua(hitpos, 2 * hitnormal * hitnormal:Dot(normal * -1) + normal, 5, 6, damage / aw.WallDivide, nil, nil, "tracer_rico", nil, nil, nil, nil, nil, aw)
        end
        attacker.RicochetBullet = nil
    end
    function SWEP.BulletCallback(attacker, tr, dmginfo)
        if SERVER and tr.HitWorld and not tr.HitSky then
            local hitpos, hitnormal, normal, dmg = tr.HitPos, tr.HitNormal, tr.Normal, dmginfo:GetDamage()
            timer.Simple(0, function() DoRicochet(attacker, hitpos, hitnormal, normal, dmg) end)
        end
    end