# specialties [who=author] {option} {what ...}

Specialties allows to check and (if you're the GM) edit the specialties of a player

# Parameters

## who
Regular who parameter

## option
One of the following:

### add
You can also use "a", e.g. `!specialties @player a athletics:parkour`

Adds a specialty for the given skill for the player

### remove
You can also use "r", e.g. `!specialties @player r athletics`

Removes the specialty from a player

## what

A string of the type `<skill>:<specialty>`, e.g. `athletics:parkour`.

# Reply
The reply lists the skills and the specialties in fields of an embed message, if there are several specialties for a given skill several fields are created  
[[/img/specialties.png]]