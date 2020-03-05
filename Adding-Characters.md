## General Structure

To create a new character create a new inherited scene (Click Scene, top left, and New Inherited Scene) and inherit from the Player Scene (Scenes/Characters/Player.tscn) and you will see that the node tree is incredibly messy and doesn't make much sense, this is partly because

1. It doesn't
2. It doesn't
3. I can't be bothered to clean it up

The root node (Player - KinematicBody2D) contains all the values needed to make simple characters, they're all pretty self explanatory, the weapon path it just the nodepath to the weapon (Gun or Melee used by the player)

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/PlayerTree.png]]

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/PlayerVariables.png]]

The player scene contains a Sprite whose texture can be changed and a CollisionShape2D whose shape can be changed to change the character's hitbox.

You can extend the player script if you wish to add further functionality but it's not recommended (Don't come crying to me if you break the networking)

## Weapons

There are 2 weapons in Bad Stars, Guns and Melee. To add a weapon to a character (and you must do this if you want them to work) just instance the weapon scene as a child of the Player root node.

To make weapons you must create a new inherited scene from the weapon type

### Guns

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/GunTree.png]]

The Gun Scene contains a Position2D called Muzzle, the bullets being shot will be created here. Bare in mind the gun rotates around the central Gun Node2D root node. A Sprite can be added and given a gun image. Bare in mind that 0 degrees is straight to the right and that is where the gun should point.

Th Cooldown Timer is how much time passes before the player can shoot again, the Reload is timer is the time it takes for them to reload 1 ammo. Don't touch the AimLin2D. Srsly. Don't touch it. Don't even click it, it WILL break.

The Gun root Node2D has some editable values which kind of explain themselves, MaxAmmo is the max ammo and Distance is how far the bullets will travel (in pixels) before being destroyed.

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/GunVariables.png]]

Like the player scene the script of the Gun can be extended for more functionality but unless you know what your are doing don't mess with it.

### Melee

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/MeleeTree.png]]

First of all, yes I know that calling Melee weapons just "Melee" is grammatically incorrect. Second of all, Melee weapons are basically the same as Guns. Create a inherited scene from Melee.tscn to make a new one. They have a Cooldown and Reload just like Guns and have a MaxAmmo value. But they also have a Range Area2D node which is the are in which damage is done. The CollisionShape2D of these ares can be edited. Melee weapons have a Damage variable and a Distance Variable. The Distance variable is the length of the Aim line when aiming.

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/MeleeVariables.png]]

### Bullets

Guns require bullets to be fired (Duh) and to create new bullets you will have to, you guessed it inherit the Bullet scene.

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/BulletTree.png]]

The bullet scene is pretty simple. Sprite - image, collisonshape - hitbox, speed and damage values. You also have Poison and Slowdown values. Poison Damage is the amount of damage done by poison and the Poison Length is the amount of times the poison is triggered, **not the amount of time the poison lasts**. Slowdown amount is the speed players are set to when hit by the bullet and Slowdown length is the amount of time the slowdown lasts for. Lots of extra can be added by extending the script but that's not covered here.

[[https://github.com/Iddmeister/BadStarsWiki/blob/master/BulletVariables.png]]

### Supers

Every character requires a super to work (otherwise everything will break) Super require custom code so you can just instance the default super from "Scenes/Supers/Super.tscn" in the Player scene. To add functionality to the super you must create a new inherited scene from "Super.tscn" and instance that in the player scene rather than the default one. You can then edit the new super scene however you want but if you don't know how then just leave the super blank and create an issue and I can do it for you.

Supers also have a few default values:

* Max Charge - the amount of damage needed to be done for the super to be charged
* Damage Multiplier - Multiplied by the amount of damage done, eg 50 damage * 0.5 damage multiplier becomes 25 damage making super charge slower. This and Max Charge are used to control how fast supers charge.
* Self Charge and Self Charge Amount - These control whether the super self charges and by how much, there is also a SelfCharge timer which controls how much time passes in between self charging
* Emit message and Super message control whether a message appears in the log when the super is used and what the message is.


## Putting it all together

So you've got a player, a weapon and maybe bullets. What now? Well now a bunch of complicated stuff that does some weird backend stuff to make the character work. First of all, Find Globals.gd in Scripts. You will see some values at the top:
`enum characters {CLOT, SHMELLY, YEETA, SALMON}`

You need to add your character to this

e.g Your character is called Epic Man, add it as EPICMAN:

`enum characters {CLOT, SHMELLY, YEETA, SALMON, EPICMAN}`

after you've done this you need to add the character to the characterInfo dictionary in Globals

The entry should look like this:

`characters.EPICMAN: {"name":"Epic Man", "poolSize":30, "bulletPath":"Scenes/Bullets/EpicBullet.tscn", "playerPath":"res://Scenes/Characters/EpicMan.tscn"}`

There's a few things to unpack here

Firstly the name which is the name of the character (duh), the poolsize value is the amount of bullets needed by the characters. Bullets are loaded into memory before the game starts so this value is needed unless your character is melee. The bulletPath is the path the players bullet scene, can be left blank if melee. The playerPath is the path to the character scene

Almost done!

Some information will have to be added to the MainMenu.gd script to make the character show up in selection. In the main menu script add a new entry to the characters dictionary:

`Globals.characters.EPICMAN:{"icon":"res://Graphics/Characters/EpicManSprite.png", "info":"Epic Man: Very Epic"}`

The name of the entry (Globals.characters.EPICMAN) should be the same as the enum you added into globals with EPICMAN replaced by your name. icon is the path to the image to be displayed in selection and info is just a description of the character.

## All Done!

You should now have a brand spanking new character added to Bad Stars. If it's not working then look back at this wiki and try and find something u missed, if it still doesn't work or if you have any questions or want me to elaborate or explain anything then you can contact me and I'll try and help.



