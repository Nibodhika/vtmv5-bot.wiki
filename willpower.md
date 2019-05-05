# willpower [who=author] {option} {amount} {type=superficial}
Willpower allows to check and (if you're the GM) change the willpower of a given player

# Parameters

## who

Regular who parameter

## option

One of the following:

### damage
You can also use "d". e.g. `!willpower @player d 2`

Damages the player's willpower by the given amount and type

### heal
You can also use "h". e.g. `!willpower @player h 3`

Heals a given amount of the willpower damage type

### set
You can also use "s". e.g. `!willpower @player s 4`

Sets the amount of willpower damage of the given type

## amount
The amount of willpower damage to give, heal or set

## type
Either superficial (or s) or aggravated (or a), default if superficial if no given. e.g. `!willpower @player h 2 a` Heals 2 aggravated wounds from willpower while `!willpower @player d 3` causes 3 points of superficial damage to willpower.

# Reply

The reply mentions the player and how many willpower points he has left and the total, and prints a willpower bar similar to the one on the character sheet below. e.g.

```
@Player is at 2/5 Willpower
[X][/][/][ ][ ]
```
For a player with 5 total willpower points that currently has one aggravated damage and 2 superficial ones