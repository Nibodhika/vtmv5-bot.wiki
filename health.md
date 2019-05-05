# health [who=author] {option} {amount} {type=superficial}
Health allows to check and (if you're the GM) change the health of a given player

# Parameters

## who

Regular who parameter

## option

One of the following:

### damage
You can also use "d". e.g. `!health @player d 2`

Damages the player by the given amount and type

### heal
You can also use "h". e.g. `!health @player h 3`

Heals a given amount of the damage type

### set
You can also use "s". e.g. `!health @player s 4`

Sets the amount of damage of the given type

## amount
The amount of damage to give, heal or set

## type
Either superficial (or s) or aggravated (or a), default if superficial if no given. e.g. `!health @player h 2 a` Heals 2 aggravated wounds while `!health @player d 3` causes 3 points of superficial damage.

# Reply

The reply mentions the player and how many health points he has left and the total, and prints a health bar similar to the one on the character sheet below. e.g.

```
@Player is at 2/5 Health
[X][/][/][ ][ ]
```
For a player with 5 total health points that currently has one aggravated damage and 2 superficial ones