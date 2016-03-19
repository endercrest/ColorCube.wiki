![](http://dev.bukkit.org/media/images/79/441/NDR0HIj.png)
## Explosive Blocks

Now that your arena has been created you can place in black stained clay to have explosive blocks that launch players. This just adds a little bit of random elements to your arena.

## Powerups

There are currently 3 types of powerups currently. First one is Freeze. This will freeze all other players for 5 seconds. The second powerup is splash. This powerup will splash in a radius around the player. The third is swap. This will randomly change 20 blocks in the arena to your team. Powerup will spawn every 15 seconds by default. This can be set in the main config.

## Update Checker

There is an update checker. If you would like to disable it. Go into the config and set update-checker to false.

## Configuration

The main config file has a few options. The command-whitelist option is a list. To add commands to the whitelist, add a new line after the last command whitelist and type in the command. Please note that the colorcube commands are automatically whitelisted and can not be blocked.

Blocks can now be configured to allow for other blocks to be paintable. To see the different types of block names check [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

## Arena Configuration

In version 0.5.0-BETA and above, there is an option to enable pvp damage inside an arena. To enable this for your arena you must enter your systems.yml file. Find your arena via it's id under the arenas section. There will be a pvp option and you will want to set it as true.

<< [Creating Lobby Signs](https://github.com/endercrest/ColorCube/wiki/Lobby-Signs) || Additional Information || [API](https://github.com/endercrest/ColorCube/wiki/API) >>