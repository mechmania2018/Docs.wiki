# Stances

In this game, there are three stances, which players may select from for each turn.  These stances are "Rock", "Paper", and "Scissors".  Players also have three stats, one for each of the stances, which determine their potential attack using these stats.  These stats begin at 1 at the start of the game.

Each stance beats one of the other stances, as follows:

* Rock beats Scissors

* Paper beats Rock

* Scissors beats Paper


# PvP Combat

Whenever both players (A and B) are on the same node, they will deal damage to each other in the following way:
    * If A's stance beats B's, A will deal damage to B equal to A's stat for their chosen stance.
    * If A and B chose the same stance, they will each deal 1 damage to each other.
    * If A's stance loses to B's, A will deal no damage to B.