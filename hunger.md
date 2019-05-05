# hunger [who=author] {option} {amount=1}
Hunger allows to check and (if you're the GM) change the hunger of a given player

# Parameters

## who

Regular who parameter

## option

One of the following:

### increase
You can also use "inc", or "i". e.g. `!hunger @player i 2`

Increases the hunger of the player by the amount passed as the next parameter, or 1 not passed

### decrease
You can also use "dec", or "d". e.g. `!hunger @player d 3`

Decreases the hunger of the player by the amount passed as the next parameter, or 1 not passed

### set
You can also use "s". e.g. `!hunger @player s 4`

Sets the hunger of the player to the amount passed as the next parameter, or 1 not passed

# Reply

The reply is a message stating the current or new hunger of the player depending on the options