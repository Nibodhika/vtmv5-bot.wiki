The help command can have two optional parameters, one for the topic and one for the specification. You can use `!help topics` for a list of topics, each topic has some aliases, for example attributes can also be referred as attribute or attr.

If no parameter is given it will show a help message for the available commands that a user can give (so it won't list the GM commands).

If the topic is given (and the topic can have specification) it will list the available specifications, e.g. `!help attributes` will list all the attributes while `!help attributes strength` will print the description of the strength attribute, notice that because of the alias you can also say `!help attr str` to get the same results.