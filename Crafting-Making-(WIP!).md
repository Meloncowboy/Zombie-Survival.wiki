# Intro
To add recipe , all thing can be done in sh_inventory.lua.






## Adding Component
It making component exist but no way to get.

    GM:AddInventoryItemData("" , "" , "" , "" , "" , "")     --code name , Name , description , Worldmodel , tier , stocks

* code name   ,can be named everything , mostly comp_xxx.

* Name        ,same as above , most like Xxx.

* description ,same as above.

* worldmodel  ,you can just type in mdl ,or something like "hpweles"(need to test)

* tier ,it seem like only affect image and screp when you disamtle it

* stocks,seem like set limit you can buy on shop ,but none of one used.(need to test)

## Breakdown
adding it and then you can get something by breaking weapon or trinket

    GM:AddWeaponBreakdownRecipe("" , "") 
 
* Left : Insert Weapon or trinkets you want to break down

* Right : Insert trinkets or component you want to get.

## Assemblile

    GM.Assemblies[""]={"" , ""}  --Weapon.component or trinket ,component or trinket ,weapon.component or trinkets

* Left : Insert Weapon.component or trinket you want to get.

* Mid : Insert component or trinket that you will see recipe in inventory by pressing alt. same code name can only use 3 (important).

* right : Insert weapon.component or trinkets.