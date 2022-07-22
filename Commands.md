`This wiki page is out of date for v3.0.0 and up.`  
  
Command usage is printed to the console/chat whenever invalid arguments are provided.  
**Simply typing** `/rewardslite` will list all commands a user has permission to use.
# Overview
## Arguments:
* \<required\> - These parameters are required by the command and won't work without.
* *[optional]* - As the name implies, these parameters are optional. If left out a default value will be used.
## Time Commands
#### `/afktime [player]`
**Permission:** `liteplaytimerewards.afktime` | `liteplaytimerewards.afktime.other`  
**Arguments:**
* `[player]` - The player you want to know the AFK time of.

Look up your current AFK time on the server, or that of another player.
***
#### `/playtime [player]`
**Permission:** `liteplaytimerewards.playtime` | `liteplaytimerewards.playtime.other`  
**Arguments:**
* `[player]` - The player you want to know the playtime of.

Look up your current playtime on the server, or that of another player.
## Reward Commands
#### `/givereward`
**Permission:** `liteplaytimerewards.givereward` 

Open up the give reward GUI for an easy way of giving rewards to players.  
The GUI consists of all available rewards on your server. With easy to use controls you can select how you want the reward to be given to the player.  
**Rewards given through this GUI will not reset the players time for that reward, nor will it look at permissions if one was setup.**
***
#### `/givereward <reward> <player> [amount] [broadcast]`
**Permission:** `liteplaytimerewards.givereward`  
**Arguments:**
* `<reward>` - The ID of the reward you want to give to the player.
* `<player>` - The player you want to give the reward to.
* `[amount]` - The amount of times you want to give this reward to the player.
* `[broadcast]` - Wether or not the reward should broadcast to the whole server that it was claimed (if a broadcast message is setup).

Give a specific reward to a player.  
**Rewards given through this command will not reset the players time for that reward, nor will it look at permissions if one was setup.**
***
#### `/rewards`
**Permission:** `liteplaytimerewards.rewards`  

Open up the rewards GUI.  
The rewards GUI will show the player all rewards they are eligible to claim. With info like name, description, amount redeemed, amount pending and time left till next claim this is a very useful GUI to give to players.
## Admin Command
#### `/lpr help`
**Permission:** `liteplaytimerewards.help`  
**Alias:** `/lpr`

Show all available commands from the LPR plugin.
***
#### `/lpr reload`
**Permission:** `liteplaytimerewards.reload`  

Reload the config, messages and rewards files from the plugin and use them in game.
***
#### `/lpr reset <reward> <player>`
**Permission:** `liteplaytimerewards.reset`  
**Arguments:**
* `<reward>` - The ID of the reward you want to reset.
* `<player>` - The player you want to reset the reward for.

Reset the reward time for that player to its configured state.