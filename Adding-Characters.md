## General Structure

Open up the Player Scene (Scenes/Characters/Player.tscn) in Godot and you will see that the node tree is incredibly messy and doesn't make much sense, this is partly because
1. It doesn't
2. It doesn't
3. I can't be bothered to clean it up

The root node (Player - KinematicBody2D) contains all the values needed to make simple characters, they're all pretty self explanatory, the weapon path it just the nodepath to the weapon (Gun or Melee used bu the player)

The player scene contains a Sprite whose texture can be changed and a CollisionShape2D whose shape can be changed to change the character's hitbox.

You can extend the player script if you wish to add further functionality but it's not recommended (Don't come crying to me if you break the networking)