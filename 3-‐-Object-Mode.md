# Chalk Tool

* This tool is responsible for placing down any object in the game vanilla and modded!

## Controls
* Left Mouse Button - Place Object
* Right Mouse Button - Open Object Properties (must right click *on* the object!)
* Hold Shift - Turn off snapping

## List of Objects in Provedit
* [TRIGGER] pot
* * A variant of [TRIGGER] target that uses a pot sprite
#
* [TRIGGER] target
* * A one use trigger that the player has to shoot in order to activate it
#
* Checkpoint
* * Used specifically by the trials, Activated once the player collides with it. Once the player dies he respawns at the activated checkpoint
#
* Environment Log
* * Used by all stages in Risk of Rain Returns to unlock the Environment Log of a variant, to use it just place it in your stage
#
* RACE HUD - End
* * ???
#
* RACE HUD - Progress marker
* * ???
#
* RACE HUD - Progress region
* * ???
#
* RACE HUD - Start
* * ???
#
* Force AI actor inputs
* * Collides with enemies, once an enemy collides with this object it will be forced to walk in a certain direction

* Fields
* * Width = number
* * Height = number
* * Walk left = boolean
* * Walk right = boolean
* * Climb up = boolean
* * Climb down = boolean
#
* Poison goop
* * Spawns a trail of poisonous goop on the floor, damages both players and enemies

* Fields
* * Width = number
#
* Moving Platform
* * Spawns a moving platform that the player sticks too. Needs the “[PATH] node” and “[PATH] root” objects present to work

* Fields
* * Width = number
* * Path ID = number
#
* [ACTION] add trials points!
* * Object used to add points to a trial via the activation of a trigger
#
* [ACTION] trigger action delay
* * Object used to delay the activation of a trigger
#
* [ACTION] spawn enemy
* * Object used to spawn enemies via the use of a trigger object
#
* [ACTION] spawn pickup
* * Object used to spawn items via the use of a trigger object
#
* [TRIGGER] enemy
* * A collision trigger specifically for enemies, once an enemy steps inside this trigger it will activate
#
* [TRIGGER] finish line
* * BLABLABLA
#
* [TRIGGER] kill volume
* * A kill trigger, kills anything that walks inside it.

* Fields
* * Kill Allies = boolean
* * Kill Enemies = boolean
* * Trigger name = string
* * Width = number
* * Height = number
#
* [TRIGGER] player
* * A collision trigger specifically for players, once a player steps inside this trigger it will activate
#
* [CONTROLLER] layer sine controller
* * Controller responsible for making layers bop up and down this is used for the floating rocks in the judgement and the floating islands in sky meadow

* Fields
* * Layer names (seperate with |) = string
* * Rate (0-100) = number
* * Scale (pixels) = number
* * Offset (0-100) = number
* * Type = number

* * NOTE: Type does nothing 
#
* OOB warp node
* * This node is used as a “set spawn” for when you fall out of bounds, normally if you fall out of bounds you spawn at the nearest collision but if this node is present in your stage it will prioritize looking for the node instead, when the nearest node is found it will teleport you to it.
#
* Acrid’s Cage
* * Acrid’s Cage interactable found in Sunken Tombs
#
* Skill Hint
* * Shows a visual hint of the selected survivors skill

* Fields
* * Skill Index = number
* * Angle = number
#
* Arrow sign
* * A visual of an arrow sign

* Fields
* * Angle = number
* * Arrow Count = number
#
* Artifact (Command)
* * Pickup version of the command artifact
#
* Artifact (Enigma)
* * Pickup version of the enigma artifact
#
* Artifact (Honor)
* * Pickup version of the Honor artifact
#
* Artifact (Spirit)
* * Pickup version of the Spirit artifact
#
* Artifact (Spite)
* * Pickup version of the Spite artifact
#
* Artifact Golem Spawn
* * Spawn location for the Cognation Artifact Golem
#
* Artifact Shard 1
* * Dissonance Artifact Shard (Sunken Tombs)
#
* Artifact Shard 2
* * Dissonance Artifact Shard (Ancient Valley)
#
* Artifact Shard 3
* * Dissonance Artifact Shard (Hive Cluster)
#
* Artifact Shard 4
* * Dissonance Artifact Shard (Magma Barracks)
#
* Artifact Sound Activator
* * Trigger. When a player walks into it, the artifact sound will play!
#
* Artifact Spawn Location
* * Spawn Location for a set artifact!

* Fields
* * Spawned Object = namespace:object
#
* Artifact Spawn Switch
* * Artifact Switch used in Dried Lake, If one or all switches present in the stage are pressed they will activate the Artifact Spawn Location object

* Fields
* * Sprite = sprite
* * Timer (Frames) = number
#
* Artifact Wall Display
* * Artifact Display used in the Risk of Rain stage, shows every artifact and highlights those that are activated
#
* SECRET ZONE
* * Trigger. Turns any entity that steps inside it black. Returns any entity to normal once it leaves the trigger

* Tip: This trigger is used for when you walk inside tiles! USE IT!

* Fields
* * Width = number
* * Height = number
#
* [PATH] node
* * NEEDS [PATH] ROOT TO WORK! 

* * Works by taking the coordinates of [PATH] root and every [PATH] node in the map and then travels an object from point A’s coordinates (root) to Point B’s coordinates (node)
#
* [PATH] root
#

* Small Barrel
* * Small Barrel found on stages
#
* Large Barrel
* * Large Barrel found on stages
#
* Golden Barrel
* * Golden Barrel found on the final stage. Drops keycard
#
* Pot
* * Secret Pot that drops the broken battery for the Robomando Achievement
#
* Blastdoor (foreground)
* * Blastdoor object present in the final level of the game (renders above tiles)

* Fields
* * Subimage (from 0) = number
#
* Blastdoor Activator
* * Blastdoor activator object present in the final level of the game

* Fields
* * Elapsed Time (Frames) = number
#
* Blastdoor
* * Blastdoor object present in the final level of the game (renders below tiles)

* Fields
* * Subimage (from 0) = number
#
* Bloated Survivor
* * Bloated Survivor object present in Hive Cluster (unlocks Dead Man’s Foot item)
#
* COLLISION - Half Tile
* * Half of a collision tile (No Spawning Enabled)
#
* Boar Beach Entrance
* * Boar Beach Entrance present in Ancient Valley Variant 1

* Fields
* * Allow Teleporting = boolean
* * Visible = boolean
#
* Boarlit
* * Boarlit enemy object
#
* Blastdoor (Broken)
* * Purely cosmetic Blastdoor object
#
* Small Chest
* * A small chest object, openable by players and has a lower price when present in a level past stage 1
#
* Large Chest
* * A large chest object, openable by players and has a lower price when present in a level past stage 1
#
* Item Shop
* * An Item shop object, openable by players and has a lower price when present in a level past stage 1
#
* Item Roulette
* * An Item Roulette object, openable by players and has a lower price when present in a level past stage 1
#
* Golden Chest
* * A golden chest object, openable by players and has a lower price when present in a level past stage 1
#
* Rift Chest
* * Rift Chest present at the prism spot on the final stage of the game (Risk of Rain) carries a use item into a next playthrough
#
* Sand Crab
* * Sand Crab enemy object
#
* Cutscene - HD Bars
* * object carried over from Risk of Rain 1, responsible for the black bars in the games intro (completely unused in Risk of Rain Returns and has no function aka DOES NOT WORK!)
#
* Cutscene - Controller
* * object carried over from Risk of Rain 1, responsible for controlling the games intro (completely unused in Risk of Rain Returns and has no function aka DOES NOT WORK!)
#
* Cutscene - Typewriter
* * object carried over from Risk of Rain 1, responsible for the text in the games intro (completely unused in Risk of Rain Returns and has no function aka DOES NOT WORK!)
#
* Dancing Golem
* * Dancing Golems found at the bottom of the final stage of the game

* Fields
* * Sprite = sprite
* * XScale = number
#
* Destroyable Floor
* * Destroyable Floor present in Sky Meadow
#
* Destroyable Wall
* * Destroyable Wall present in Dried Lake
#
* Direseeker
* * Direseeker enemy object present in Magma Barracks
#
* Distortion Artifact Switch
* * Distortion Artifact Switch present in Damp Caverns
#
* Basic Drone
* * Purchasable Broken Basic Drone Interactable found through out the game 
#
* Attack Drone
* * Purchasable Broken Attack Drone Interactable found through out the game 
#
* Missile Drone
* * Purchasable Broken Missile Drone Interactable found through out the game 
#
* Healing Drone
* * Purchasable Broken Healing Drone Interactable found through out the game 
#
* Laser Drone
* * Purchasable Broken Laser Drone Interactable found through out the game 
#
* Flame Drone
* * Purchasable Broken Flame Drone Interactable found through out the game 
#
* Medical Drone
* * Purchasable Broken Medical Drone Interactable found through out the game 
#
* Dust Particle Spawner (Cone, Down)
* * Dust particle, sends circular transparent particles down in a cone
#
* Dust Particle Spawner (Wide)
* * Dust particle, spawns circular transparent particles on the floor
#
* Elder Lemurian
* * Elder Lemurian enemy object
#
* Equipment Chest (Inactive)
* * Equipment Chest used in the final stage of the game
#
* Escape Pod (Stage Entrance)
* * Escape Pod used when starting a playthrough, when placed it will act as a set spawn point for the players
#
* Fade In
* * Unknown function but going by RoR1 objects it makes a black fade out effect essencially mimicking what happens when you enter a new stage
#
* Fake Chest
* * A
#
* Gauss Cannon (Inactive)
* * A
#
* General Object
* * Object used for decoration can be set to any sprite and is able to be animated

* Fields
* * Sprite = sprite
* * Subimage (from 0) = number
* * Animate = boolean
#
* Geyser (Weak)
* * A weaker version of the geyser
#
* Geyser
* * A normal geyser object used through out the entire game
#
* Glowing Rope
* * Glowing Ropes present in Hive Cluster
#
* Greater Wisp
#
* GROUND_NO_SPAWN_2
* * An unused no spawn collision (has wacky collision)
#
* GROUND_NO_SPAWN_3
* * A different unused no spawn collision (has wacky collision)
#
* Gun Chest
* * A
#
* Hidden HAN-D
* * Hidden HAN-D door used in the final stage of the game, unlocks HAN-D
#
* Iron Boarlit
* * An Iron Boarlit enemy object. Drops the White Undershirt (M)
#
* Keycard Door
* * Keycard door object present in the final stage of the game, needs a keycard to be opened
#
* Keycard Room Sign
* * Unused Keycard Room Sign object carried over from Risk of Rain 1 (it was unused in favour of using actual tiles for the signs)

* Fields
* * Subimage (from 0) = number
#
* Lava Collision
* * Lava Collision object present in Magma Barracks, hurts the player (ouch)
* * Is used by Cremator for navigation 

* Fields
* * Width (in tiles) = number
* * Round Visual Glow = boolean
* * Allow Cremator Spawn = boolean
#
* Lava VFX Only
* * Lava VFX present in Magma Barracks, has a wavy distortion effect and a glow

* Fields
* * Width (in tiles) = number
* * Round Visual Glow = boolean
#
* Lemurian
* * A
#
* Lesser Wisp
* * A
#
* Light Ray (Foreground)
* * A light ray object, renders above tiles
#
* Light Ray
* * A light ray object, renders below tiles
#
* Medical Cabinet
* * A
#
* Medical Thing (Inactive)
* * A
#
* Miner’s Escape Pod
* Miners Escape Pod present in Magma Barracks’s Direseeker spot, has no use and is purely cosmetic
#
* Monitor
* * Monitor Object present in the final stage of the game, used as a decoration

* Fields
* * Sprite = sprite
#
* Mu Construct Spawn Location
* * Mu Contruct Spawn location present in Desolate Forest, does not appear if Mu Construct is already unlocked
#
* Mushrum
* * A
#
* NO NAV HERE
* * Prevents enemies from walking past this object
#
* Prism Spawn Location
* * Prism spawn location object item, appears when the player walks into the Prism Spawn Region object

* Fields
* * Achievement Name = achievement
#
* Prism Spawn Region
* * Prism spawn region collision object, when the player collides with it, it reveals the Prism Spawn Location object item

* Fields
* * Width = number
* * Height = number
#
* Providence Fight Activator
* * Object responsible for initiating the providence fight, present in the final stage of the game
#
* Random Enemy Corpse
* * Chooses from any corpse in the game except bosses, present in the unused outro of the game (the RoR1 outro)
#
* Robomando Spawn Point
* * Won’t show up unless the steps for the robomando achievement have been done.
#
* Secret Decoration
* * A
#
* Cutscene Ship Cargo Head
* * A
#
* Cutscene Ship Cargo
* * A
#
* Fire Particle Emitter
* * A
#
* Ship Hologram Projector
* * UES Contact Light hologram, shows a part of the ship the player is currently in when the player stands on top of it

* Fields
* * Pointer X (in pixels) = number
* * Pointer Y (in pixels) = number
* * Sprite = sprite
* * Hologram Sprite = sprite
* * Projection Sprite = sprite
#
* Golem Shrine
* * A
#
* Health Shrine
* * A
#
* Imp Shrine
* * A
#
* Rock Shrine
* * A
#
* Providence Shrine
* * A
#
* Slowing Tile
* * Slowing Tiles present in Hive Cluster
#
* GameEnd Escaping Ship
* * Unused outro object
#
* Spinning Chest
* * A
#
* Teleporter (Stage Entrance)
* * Teleporter used when entering a stage, when placed it will act as a set spawn point for the players (used very commonly in Providence Trials)

* Fields
* * Subimage (from 0) = number
#
* Exit Teleporter
* * Activatable Teleporter, Spawns a Boss

* Fields
* * Max Time (Frames) = number
#
* Tempus Artifact Spawn
* * Tempus artifact spawn present in Temple of the Elders, closes after 20 minutes
#
* Toxin Unlock Chest
* * Hidden Toxin unlock chest on the final stage of the game
#
* Water
* * Water object used in Sunken Tombs
#
* Waterfall
* * Waterfall object used as decoration

* Fields
* * Height (Pixels, multiple of 16) = number
* * Extra width (Pixels, multiple of 10) = number