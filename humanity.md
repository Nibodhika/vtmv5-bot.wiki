# humanity [who=author] [option] [value=1]

Gives information about a player's humanity and stains, and allows GMs to give players stains, do remorse checks and allow players to rationalize a humanity lost.

# Parameters

## who
Regular who parameter

## Option
One of the followings:

### stains
Gives the player a number of stains, if no number is given 1 is assumed. If those stains exceed what the player can have it causes the adequate amount of willpower damage and gives a message about the player being impaired.

## remorse
Makes a remorse check (if needed) for the player, clearing the stains and possibly losing humanity. If humanity is lost also lists the characteristics of the new humanity level.

## rationalize
Performs the rationalization of the humanity loss, removes a point of humanity, clears the stains and prints information about the new humanity level.

# Reply
If no option is given information about the current humanity level of the player is printed, similar to:
```
@Nibodhika is at Humanity 6/3/1
[X][X][X][X][X][X][ ][ ][ ][/]
```
Meaning the player has Humanity level 6, has 3 free boxes and 1 stain.

## stains
When stains parameter is given the reply is similar to the reply without options, except it shows the new level after applying stains, and might print extra information if the stains exceed what the player can have

## remorse
Either prints that the character doesn't need a remorse check, or that he succeeded and stayed at his current humanity level, or that he lost a humanity level in which case it prints the characteristics of that new level

## rationalize
Prints the information about the characteristics of the new humanity level