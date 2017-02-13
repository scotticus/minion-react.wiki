This is an attempt to outline the data structure for Minion.

There are two main "buckets" of data: **Encounter** and **Library**.

##Encounter
An encounter is a collection of all the actors in the encounter, plus any accompanying information that may be useful (overall challenge rating, specific location, XP awarded, etc.).

##Library
The library contains a collection of all the actors available for any given encounter. These are intended to be the "master" version of actors, which are then instantiated/copied into encounters.

