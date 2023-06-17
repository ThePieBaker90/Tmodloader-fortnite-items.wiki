# Exotic Heisted Accelerant Shotgun
![](https://github.com/ThePieBaker90/Tmodloader-fortnite-items/blob/master/Assets/Textures/ExoticHeistedAccelerantShotgun.png)
#
* Type: Weapon  
* Damage: 120 (Ranged)  
* Knockback: 2  
* Critical Chance: 9%  
* Use Time: 30  
* Velocity: 7  
* Tooltip:   
_"The more enemies that are nearby, the faster the gun shoots_    
_"Goldie's Weapon of Choice"_  
* Rarity: Exotic  
* Sell: 7 Gold
* Research: 1 Required  
* Uses Ammo: Bullets   

## Calamity Exclusive Recipe
### Crafting Station:   
![](https://terraria.wiki.gg/images/e/e2/Ancient_Manipulator.png)[Ancient Manipulator](https://terraria.wiki.gg/wiki/Ancient_Manipulator) 
### Ingredients:  
![](https://github.com/ThePieBaker90/Tmodloader-fortnite-items/raw/master/Assets/Textures/MavenAutoShotgun.png) [Maven Auto Shotgun](https://github.com/ThePieBaker90/Tmodloader-fortnite-items/wiki/Maven-Auto-Shotgun) (1)     
![](https://github.com/ThePieBaker90/Tmodloader-fortnite-items/blob/master/Assets/Textures/ExoticEssence.png) [Exotic Essence](https://github.com/ThePieBaker90/Tmodloader-fortnite-items/wiki/Exotic-Essence) (1)   
![](https://calamitymod.wiki.gg/images/0/01/Phantoplasm.gif) [Phantoplasm](https://calamitymod.wiki.gg/wiki/Phantoplasm) (10)  
![](https://calamitymod.wiki.gg/images/f/f4/Ruinous_Soul.gif) [Ruinous Soul](https://calamitymod.wiki.gg/wiki/Ruinous_Soul) (4)

## Notes
* This is intended to be a post polterghast shotgun with consistent close range damage that speeds up when more non-town NPCs are nearby
* Has 10 Armor Penetration  
* Has up to 7 Degrees of spread
* Each pellet has up to 0.5 deviation in its velocity
* Fires 5 Pellets
* The equation used to find the fire rate is (30 - (30 * (0.16 * x) / ((0.16 * x) + 1))) where x is the number of non-town NPCs, the output will be rounded to the nearest 32 bit integer