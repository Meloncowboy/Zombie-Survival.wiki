# Intro
need 7 .lua to do with

3 for weapon that u can place on  ground

3 for ent

1 for ghost?

# entity
##  cl_init

## init

##  shard
	ENT.Type = "anim"
	ENT.RenderGroup =                       --[about RenderGroup](https://wiki.facepunch.com/gmod/Enums/RENDERGROUP)

	ENT.m_NoNailUnfreeze = true             --true/false,
	ENT.NoNails =                           --true/false,no idea,most of them is true.

	ENT.CanPackUp =                         --true/false,human can pick up ent by pressing "Shift" or not.

	ENT.IsBarricadeObject = true            --true/false,
	ENT.AlwaysGhostable = true              --true/false,\

## status_ghost_xxx

	AddCSLuaFile()

	ENT.Type = "anim"
	ENT.Base = "status_ghost_base"

	ENT.GhostModel = Model("")
	ENT.GhostRotation = Angle(0, 0, 0)		--how it like in green.
	ENT.GhostNoTraceRot = Angle(0, 0, 0)		--how it like in red.
	ENT.GhostHitNormalOffset = 0

	ENT.GhostEntity = ""				--prop_xxx
	ENT.GhostWeapon = ""				--weapon_zs_xxx
	--ENT.GhostEntityWildCard = ""			--prop_xxx

	ENT.GhostScale = 0.55
	ENT.GhostDistance = 128				--how far you can place next to same deployment.
	ENT.GhostLimitedNormal = 0.75
	ENT.GhostRotateFunction = ""			--"Forward"Up"Right",how angle rotate when you hold m2.

	ENT.GhostNotBarricadeProp = true		--can it place inside either a nailed or non-nailed prop.
	ENT.GhostFlatGround = false	
	ENT.GhostArrow = true
	ENT.GhostArrowUp = true
# Weapon
##  cl_init

## init

##  shard

