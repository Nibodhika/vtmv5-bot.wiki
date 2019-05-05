# reroll [type or values=fail]
When using a reroll command up to three dice will be rerolled from the last roll.

# Parameters

## type or values
A list of values to reroll, e.g. `!reroll 1,2,3` would reroll all (up to three) previous dice that came out either 1,2 or 3.

You can also use some strings that represent certain values:

* fail: rerolls anything that came 1,2,3,4,5
* tens: rerolls dices that came out 10
* nontens: rerolls every value that's not a 10, i.e 1,2,3,4,5,6,7,8,9
* messy: rerolls all failures and 10, useful for when you rolled a messy critical but still need more successes

You can also combine these values using either a , or a +, so for example `!reroll fail+10` is the same as `!reroll 1,2,3,4,5,tens` or even `!reroll messy`

# Reply
The reply is the same that would have been for a [roll](roll), except that all hunger dice and (maybe) some regular dice are kept.