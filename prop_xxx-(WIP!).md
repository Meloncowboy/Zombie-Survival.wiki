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
	ENT.AlwaysGhostable = true              --true/false,

## status_ghost_xxx

	AddCSLuaFile()

	ENT.Type = "anim"
	ENT.Base = "status_ghost_base"

	ENT.GhostModel = Model("")			--mdl.
	ENT.GhostRotation = Angle(0, 0, 0)		--How it like in green.
	ENT.GhostNoTraceRot = Angle(0, 0, 0)		--How it like in red.
	ENT.GhostHitNormalOffset = 			--Num,how tall it place.

	ENT.GhostEntity = ""				--prop_xxx
	ENT.GhostWeapon = ""				--weapon_zs_xxx
	--ENT.GhostEntityWildCard = ""			--prop_xxx

	ENT.GhostScale = 				--Num,how big it is ,only affect first person view.
	ENT.GhostDistance = 				--Num,How far you can place next to same deployment.
	ENT.GhostLimitedNormal = 			--Num,between -1 to 1 ,how angle you can place on ,Num = -1 you can place on ceiling.
	ENT.GhostRotateFunction = ""			--"Forward"Up"Right",how angle rotate when you hold m2.

	ENT.GhostNotBarricadeProp = 			--true/false,can it place inside a deployment . nailed or non-nailed prop.
	ENT.GhostFlatGround = 				--true/false,no idea for now
	ENT.GhostArrow = 				--true/false,does it show arrow.
	ENT.GhostArrowUp = 				--true/false,change arrow's angle.
# Weapon
##  cl_init

## init

##  shard

