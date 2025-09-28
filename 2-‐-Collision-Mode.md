# Highlighter Tool

## List of collisions
* Walls / Ceilings
* * Used for the walls and ceilings of your map. Spawned Items, Respawn points don’t target this collision, can also be used for secret areas where you don't want the player to teleport too if they fall out of bounds.
# ![WaC_icon](https://i.imgur.com/YrdTfQ8.png)

* Floor (Spawning Enabled)
* * Enemies and Interactables spawn on this collision. Spawned Items target this collision
# ![SE_icon](https://i.imgur.com/JG3bos0.png)

* Rope
* * This collision is used for ropes, ladders and other climbable tiles

* * NOTE: When having ropes inside terrain it is best to seal them with a Walls / Ceilings collision to prevent players going out of bounds!!!
# ![R_icon](https://i.imgur.com/hOuZWZF.png)

* Boss Spawn Region
* * This collision is used for spawning bosses like Colossus, Ancient Wisp, Lynx Totem and Ifrit. Covers 15 tiles on the X axis.
# ![BSR_icon](https://i.imgur.com/BlD2ZXc.png)

* Boss Spawn Region 2
* * A Variant of Boss Spawn Region specifically for Ifrit, If this collision is present in your map Ifrit will prioritize to spawn on it otherwise it will just spawn on Boss Spawn Region. Covers 15 tiles on the X axis.
# ![BSR2_icon](https://i.imgur.com/aFbsfuc.png)

* Special Walls (Final Stage Doors)
* * This collision is used below the UES Contact Light cargo doors
# ![SW_icon](https://i.imgur.com/p7tTdfv.png)

* Special Floor (Final Boss Arena)
* * This collision is used by Providence so he can teleport around
# ![SF_icon](https://i.imgur.com/NYAHocH.png)

* Floor (Spawning Disabled)
* * This collision is used for the ground where you want nothing to spawn, you can still spawn on this collision though if you fall out of bounds. Spawned Items target this collision
# ![FSD_icon](https://i.imgur.com/RRqQfMQ.png)

* Floor (Interactable Spawns Only)
* * Same as Floor (Spawning Disabled) but interactables can occasionally spawn on this collision. Spawned Items target this collision
# ![FISO_icon](https://i.imgur.com/AAuvZa6.png)

## Controls
* Left Mouse Button - Draw Collisions
* Right Mouse Button - Delete/Erase Collisions