### Player Commands
* /cc join <id/name> - Join a game
* /cc leave - Leave the game
* /cc arenalist - List of all arenas
* /cc vote - Add a vote to start the game in the users current arena.
* /cc spectate <id/name> - Spectate a game.
* /cc menuitem - Spawns a menu item into your inventory.

### Staff Commands
* /cc forcestart <id> <time> - Force start the specified game with the desired count down.
* /cc disable <id> - Disable the specified arena.
* /cc disable - Disables all arenas.
* /cc enable <id> - Enables the specified arena.
* /cc enable - Enables all arenas.

### Admin Commands
* /cc deletearena \<id> - Deletes an arena. Can Not Be Undone.
* /cc createarena \<id> - Creates a new arena.
* /cc setspawn \<team> - Set a new or overrides a teams spawn.
* /cc createlobby \<id> - Creates a new lobby for a specific arena.
* /cc reload - Reloads ColorCube and ends all current games.
* /cc setlobbyspawn - Set the lobby spawn point inside the current lobby.
* /cc setgloballobbyspawn - Sets the global lobby spawn for all arenas. This is the location players are returned after a game.
* /cc removespawn \<team> - Remove the teams spawn.
* /cc createsign \<id> - Creates a new arena sign for the specified arena on the sign you are looking at.
* /cc deletesign - Deletes the arena sign that you are looking at.
* /cc options \<id> \<option> \<value> - Sets the option for the given arena. Available options: "perteam", "pvp", "reward", "name", "border", "border-extension", "border-spectator-only".
* /cc goto \<id> - Teleports you to the arena's lobby.

Note: /cc can also be /colorcube or /colourcube