This plugin uses goals rather than ranks, because this doesn't *have* to be used for ranking.

You will find a `goals.txt` file in the `/plugins/BurkAR/` folder after running your server at least once.  The file will contain a basic example.

It looks like this: `NAME;TIME_IN_TICKS;"command one" "command two" "etc";SERVER_MSG;PLAYER_MSG`

The first parameter is the name of the goal, this is currently not shown anywhere, so it can be as dumb as you want.

The next parameter is the time in ticks it takes to reach this goal, for example, 20 ticks is one second.

The next parameter is weird, because it is actually multiple, and those are commands that the server will run when the goal is reached. Each command is surrounded by quotation marks, and separated by **SPACES**.

The final two parameters are messages, the first is sent to each player on the server, the next is sent to the player only.  If you leave one as a space, it will not be sent:

```name;ticks;"cmd"; ;No message sent to whole server.``` (Make sure to include space)

or

```name;ticks;"cmd";No message sent to client.; ``` (Make sure to include space after semi-colon)

You may also use `%p%` in the Commands and Messages parameters in replacement of the player's name.

## Examples:

* `Admin;72000;"op %p%" "eco give %p% 500";%p% is now an admin!;You are now an admin!`
  * Turns the player into an op, gives them $500, but only after they spend 72,000 ticks on the server, or 3,600 seconds, or 60 minutes.