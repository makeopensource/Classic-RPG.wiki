# Classic RPG

## OVERVIEW
Create an Engine and suite of tools to create RPGs. This will be expanded when we begin to make our RPG.

## GOALS
Create a modular designed RPG engine that is editable by ANYONE!
Develop a Classic RPG on said design.

## SPECIFICATIONS

### Classes
`Entity`: The bare-bones perspective of an item. Anything that needs representation on the map
`Player`: The main protagonist is the person who is controlled by an eternal being (Could be you!) Extends entity.
`NPC`: A being of sentient level that may or may not be interacted with. This will encapsulate enemies/friendlies/neutral(animals, pets.)/Party members. Extends entity.
`Traits`: Any entity can have traits. This can encapsulate health, stamina, mana, etc.
`Map`: Should contain nodes that each node contains a matrix that holds the passable land data. Overworld will be a graph. Anything smaller is a matrix. 
`Regions`: Are the Nodes on the overworld map. This will be a bi-directional graph that holds matrix data. Subsections of regions can exist.
`Matrix`: Holds tiles that actions can be performed on.
`Tiles`: Attributes each tile holds on the matrix. (ex: Doors, Rocks, Trees, Walls)
`Action`:  

## OTHER IDEAS

Add free movement
Multiplayer?
“Combat” matrix
The image displayed when a character is on tile

# DETAILED SCHEMA
 Map
Map: The map will be a bi-directional graph. Each node will be a region, and each region contains a matrix of tiles of that region. 
Regions: Regions will be a 2d Matrix that stores tile information. 
Tiles: Tiles will hold effects within them, and they can affect themselves or adjacent tiles.

![map image](insert map image here)

## Entities and their Traits

`Entities`: Is considered anything in the game that can get interacted with. They will hold their current position to a tile on the matrix or another entity if they are equipped or in inventory.
* Functions for Entities goes here!

### Hierarchy

* Entity
      * fPrint
  * Mobile
    * Player
      * inventory 
      * fMove
      * fUseItem
      * fTakeDamage
      * fTalk 
    * NPC 
      * inventory 
      * fTalk 
    * Enemy
      * Inventory 
      * fDie
      * fAttack
      * fMove
  * Item
    * fUse
  * Weapon
    * Durability
    * Damage
    * fUse (attack) 
  * Armor
    * protection
  * Tile
    * GrassLand
    * Mountain
    * Water 

`Player`: Self-explanatory. This class will extend Entities.
`NPC`: Interactable entity by the player.
`Traits`: Traits will be their class. This will be any piece of data that an entity/tile stores.