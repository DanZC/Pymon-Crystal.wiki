Objects are things that can interact with the game. All objects are stored in `map.obj_list` and are drawn above map tiles.
# Types
An object's type is defined in `object.type` and is always a string.
## NPC
An `NPC` is any character on a map that can move. An NPC can be given extended functionality by defining a script in `behavior` in its `properties`.
## Signpost
A `signpost` is an immobile object that can be interacted with. By default, signposts will only show the player text.
## Berry Tree
A `berry_tree` is an object that will give the player a berry when interacted with. A berry tree will only give a berry once per day.
## Tree
A `tree` is an object that can be destroyed using the move CUT.
## Step Trigger
A `step_trigger` is an object that activates when the player steps on it. The script it activates is defined in `behavior` in its `properties`.
## Auto Trigger
An `auto_trigger` is an object that activates when the player enters the map. The script it activates is defined in `behavior` in its `properties`.