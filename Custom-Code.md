# General

I made the basis of Bad Stars in 3 days so the code is not the prettiest in the world, but it works, sort of. Some general stuff to keep in mind:

* Bullets and collisions are handled on the server

* Melee attacks are handled by whoever does the attack

* The position of your player is sent out to all other players on the server

* Supers all use custom code

## Supers

When programming supers you're gonna have to keep in mind whether the server should handle it or the player should. For projectiles, it's best to have the server handle it but otherwise you should probably leave it to the player. When a super is used the function

`remotesync func super(id:int)`

is called. All code for super should be put in here. Extend the script in the Super scene and just type this in. The id parameter is just the unique ID of the player who is using the super.