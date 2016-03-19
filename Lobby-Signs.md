![](http://dev.bukkit.org/media/images/79/441/NDR0HIj.png)
## Step 7: Creating Lobby Signs

Lobby Signs can be useful when setting up a lobby zone for players to join games. With lobby signs players can right click on them to join that arena. To set up a sign first place the sign where you would like it. Then look at the sign and type /cc createsign <id>. The id is the id of the game you would like it to be associated with. Now the sign is created.

## Step 8: Customizing Lobby Signs

Customizing lobby signs is super easy. In the plugin.yml under sign: you can set each line for all lobby signs. The following variables are available:

* players - The number of players in the arena
* maxplayers - The number of spots in the arena
* arenaname - The name of the arena
* status - The status of the game
* spectators - The number of spectators in-game.

sign:  
  line1: '&f[&0ColorCube&f]'  
  line2: '&f[&0{$arenaname}&f]'  
  line3: '{$players} / {$maxplayers}'  
  line4: '{$status}'

<< [Creating Arena Lobbies](https://github.com/endercrest/ColorCube/wiki/Arena-Lobbies) || Creating Lobby Signs || Additional Information >>