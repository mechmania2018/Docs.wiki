Many nodes on the board have monsters on them.  These monsters can be dangerous, dealing damage to the player, but they can also provide rewards if they are defeated.

# Fighting Monsters
Each monster has an `attack` stat that determines how much damage they deal.  On any turn that a player and a monster are on the same node, the monster will deal damage to the player equal to the monster's attack.

Each monster also has a `stance`, like players do.  Monsters, however, cannot change their stance.  When a player and a monster are on the same node, the player deals damage to the monster in the same way they would another player (see [Player vs. Player Combat](Player-vs.-Player-Combat) for more info).  However, monsters will deal damage regardless of what stance the player  chooses.

# Killing Monsters
When a monster's health goes below 0, it dies.  It will then stay dead for some set amount of time.  After this time, the monster will come back to life with the health it had at the start of the game (called its `base health`).

# Death Effects
When a monster dies, any player currently on the same node as the monster receive stat boosts based on that monster's `death effects`.  These death effects specify which of the player's stats will get a boost, and by how much.  Monsters give the same death effects regardless of if/how many times they have respawned.