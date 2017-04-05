# Actors

## Monster
A monster is an actor (usually controlled by the DM) that serves as an antagonist for the player characters.

### Monster properties
(Properties in _italic_ are only present in the Encounter collection.)

Key               | Default | Description
------------------|---------|------------
id (int)          | auto    | Unique GUID
actor_type (str)  | monster | Tells minion how to handle this actor
name (str)        |         | The name which will appear in the library and encounter listing 
armor_class (int) | 10      | The value needed to hit the monster on a roll to hit
init_bonus (int)  | 0       | A positive or negative integer used to modify the initiative roll
challenge (float) | 1       | A monster's challenge rating, ranging from 0.25 to ?
unique (bool)     | false   | Is this a unique monster, where only one of them would appear in an encounter? 
_initiative (int)_ | _0_      | _The current initiative value for the monster, in the current encounter. This will be rolled/entered on a per-encounter basis._ 
source (str)      |         | Where did the monster come from? Most likely this would be a book + page number. Completely optional, but maybe a helpful reference for the DM at the table