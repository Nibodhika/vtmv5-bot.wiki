Welcome to the vtmv5-bot wiki!

# Parameters

A word about parameters before listing the commands, A parameter can be either \<required\>, [optional=default value] or {GM only}
A slash indicates this parameter can be interpreted in multiple ways, e.g. `[who=author/humanity level]` means an optional parameter that's either a player and if not passed will default to the author of the message or a number representing the level of humanity.

A parameter "who" means the name of the player. If you use discord mentions as names (which is the recommended way), e.g "!hunger @Nibodhika", do notice that the message does not receive "@Nibodhika" as you would expect, but instead "<@123456789>" which is the id of the user, so if you want to send messages in private to the bot about someone first you got to discover his id which you can do by enabling developer mode as explained [here](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-). If this parameter is not passed it will use the author of the message (which is why it's ideal to use mentions as name), so players can use the command without having to specify for which player they're asking the information, e.g. if player @A sends the command "!hunger" it will be the same output as if other player sends "!hunger @A"

Whenever a parameter ends with ... it means that it joins all of the remaining parameters into that one

# Commands

Below you can see a list of commands each with it's own page with a more thorough documentation

* [help [topic] [specification]](help)
* [roll [amount=1] [difficulty=1] {hunger}](roll)
* [reroll [type or values=fail]](reroll)
* [hunger [who=author] {option} {amount=1}](hunger)
* [health [who=author] {option} {amount} {type=superficial}](health)
* [willpower [who=author] {option} {amount} {type=superficial}](willpower)
* [character [who=author] {option} {what} {value} {specification}](character)
* [create](create)
* [convictions [who=author] {option} {what ...}](convictions)
* [specialities [who=author] {option} {what ...}](specialities)
* [rouse [amount=1]](rouse)
* [frenzy [difficulty=1]](frenzy)
* [status [who=author]](status)
* [humanity [who=author/humanity level] [option] [value]](humanity)