`This wiki page is out of date for v3.0.0 and up.`  
  
# Creating and mastering rewards
Rewards are the most complex and important part of LitePlaytimeRewards.  
Mastering the rewards might overwhelm you at first but once you understand the basic configurations it is very straight forward.  
We'll help you through this process by explaining each reward configuration and giving you a few examples.

**Table of Contents**  
[rewards.yml](#rewardsyml)  
[configuration options](#configuration-options)  
[examples](#examples)
# Rewards.yml
Rewards.yml is the file which will contain all your rewards. This file was added to the plugin since version 2.4.0. Earlier versions had to configure their rewards in the config.yml. If any rewards are still present in this file they will be automatically added to the rewards.yml file.  
  
**Keep in mind that reward ID's should always be unique.**
### Layout
```YAML
Rewards:
    reward1:
        ...
    reward2:
        ...
    reward3:
        ...
    ...
```
# Configuration Options
The reward configuration options follow a simple routine.  
* Most of the options are optional, if you remove any optional option from the reward or leave it blank, the **default value** will be used. Leaving a required option out or blank will give an error and the reward won't be loaded.
* DisplayName, DisplayDescription, Notification and BroadcastNotification may use the Essentials color codes to mark up the text. These codes can be found at  https://wiki.ess3.net/mc/ and do not require Essentials to be installed on your server.
### **DisplayName** (optional)
```YAML
DisplayName: "&6Test &eReward"
```
* **Description**  
The name that will be displayed for this reward in the rewards GUI. This name does not need to be unique.
* **Default Value**  
The reward ID.
***
### **DisplayItem** (optional)
```YAML
DisplayItem: "ender_chest"
```
* **Description**  
The item that will represent this reward in the rewards GUI.
* **Options**  
Any possible material that has an inventory item in game may be used.
Exact material names can be found at https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
* **Default Value**  
Chest
***
### **DisplayDescription** (optional)
```YAML
DisplayDescription:
    - "This will go on the first line."
    - "This will go on the second line."
    - "This will go on the third line."
```
* **Description**  
The lore that the reward display item will have in the rewards GUI.
* **Default Value**  
*No Description*
***
### **PlaytimeNeeded**
```YAML
PlaytimeNeeded: 60
```
* **Description**  
The time in minutes a player has to play on your server in order to be eligble for this reward.
* **Options**  
Times are configured in minutes and have a minimum amount of 1.  
There are 2 possible ways of configuring the playtime option:
  * Multiple times:
    * **description:** seperating multiple times with a comma will give the reward after every time in order of configuration.
    * **example:** `60,80,100` The reward will be given after 60 minutes of playtime, then after 80 minutes, then after 100 minutes.
  * Single time: 
    * **description:** The reward will be given after the player has played for this amount of time.
    * **example:** `60` The reward will be given after 60 minutes of playtime.
***
### **CountAfkTime** (optional)
```YAML
CountAfkTime: false
```
* **Description**  
Should AFK time be counted towards the PlaytimeNeeded of this reward?  
**This option requires EssentialsX to be installed on your server.**
* **Default Value**  
true
***
### **CountAllPlaytime** (optional)
```YAML
CountAllPlaytime: false
```
* **Description**  
Should this reward be given to the player for the playtime gained before this plugin was installed?  
The plugin will look at how much playtime this player already has on your server and calculate how many times it has to give this reward accordingly.
* **Default Value**  
false
***
### **SlotsNeeded** (optional)
```YAML
SlotsNeeded: 2
```
* **Description**  
The amount of free inventory spaces the player will need to claim this reward. If the player doesn't meet this criteria, the reward will go into pending state until all claiming criteria are met.
* **Default Value**  
0
***
### **Loop** (optional)
```YAML
Loop: true
```
* **Description**  
Should this reward loop and reset its PlaytimeNeeded each time it has been claimed by the player?  
If multiple times are configured, it will reset the time to its initial state accordingly.
* **Default Value**  
false
***
### **DisabledWorlds** (optional)
```YAML
DisabledWorlds:
    - "world_nether"
    - "world_the_end"
```
* **Description**  
The playtime received in these worlds won't be counted towards the playtime for this reward.
* **Default Value**  
*No disabled worlds*
***
### **UsePermission** (optional)
```YAML
UsePermission: true
```
* **Description**  
Should a permission based system be used for this reward?  
Only the players with the permission `liteplaytimerewards.reward.<id>` will be able to claim this reward. This permission is **always** fully lowercase.
* **Default Value**  
false
***
### **NotificationType** (optional)
```YAML
NotificationType: "bossbar"
```
* **Description**  
The notifications and broadcast notifications will be displayed to the player by this media.
* **Options**  
  * **Bossbar:** A bossbar will appear at the top of the screen.
  * **Actionbar:** An action bar will appear on top of the health/food/hotbar section.
  * **Chat:** A chat message will appear in the chatbox.
* **Default Value**  
Bossbar
***
### **Notification** (optional)
```YAML
Notification: "You have received the Test Reward! Congratulations!"
```
* **Description**  
The message that will be send to the player upon claiming the reward.
* **Placeholders**  
  * `%player%`: The player name.
* **Default Value**  
*No notification*
***
### **BroadcastNotification** (optional)
```YAML
BroadcastNotification: "%player% has been awarded with the test reward!"
```
* **Description**  
The message that will be broadcasted to all players upon claiming the reward.
* **Placeholders**  
  * `%player%`: The player name.
* **Default Value**  
*No broadcast notification*
***
### **Commands** (optional)
```YAML
Commands:
    - "give %player% dirt 1"
    - "give %player% grass_block 1"
```
* **Description**  
The commands which will be executed through the console upon claiming this reward.
* **Placeholders**  
  * `%player%`: The player name.
* **Default Value**  
*No commands*
# Examples
The following examples will hopefully give you a better understanding on how reward should be configured and what they will do.
## The most basic reward configuration
### Layout
```YAML
testrewardid:
    PlaytimeNeeded: 60
```
### Description
A pretty useless reward which will be given once after 60 minutes.  
The reward does not have any commands linked to it and won't do anything upon claiming.
## A basic reward configuration with commands
### Layout
```YAML
testrewardid2:
    PlaytimeNeeded: 30
    Notification: "You have received the Test Reward 2! Congratulations!"
    Commands:
        - "give %player% dirt 1"
        - "give %player% grass_block 1"
```
### Description
A basic reward that will be given once after 30 minutes of playtime.  
The reward will send a notification to the player upon claiming as well as 1 dirt block and a grass block.
## A more advanced reward configuration
### Layout
```YAML
testrewardid3:
    DisplayName: "&6Test &eReward 3"
    DisplayItem: "ender_chest"
    DisplayDescription:
        - "This will go on the first line."
        - "This will go on the second line."
        - "This will go on the third line."
    PlaytimeNeeded: 10,30,60
    CountAfkTime: false
    CountAllPlaytime: true
    SlotsNeeded: 2
    Loop: true
    DisabledWorlds:
        - "world_nether"
        - "world_the_end"
    UsePermission: true
    NotificationType: "bossbar"
    Notification: "You have received the Test Reward! Congratulations!"
    BroadcastNotification: "%player% has been awarded with the test reward!"
    Commands:
        - "give %player% diamond 1"
        - "effect give %player% minecraft:absorption 20 5"
```
### Description
A more advanced reward setup that will be given after 10 minutes of playtime, then after 30 minutes, then after 60 minutes and repeat afterwards.  
This reward will be displayed as an enderchest in the rewards GUI and have the name "&6Test &eReward 3". The description of this item will be "This will go on the first line.", "This will go on the second line.", "This will go on the third line.".  
AFK time won't be counted towards this reward so players won't be able to AFK to get this reward.  
The reward will also be given for all playtime gained by this player upon next join.  
The player will need 2 open inventory slots to claim this reward, otherwise the reward will go in pending state.  
Playtime received in the nether or the end won't count towards this reward.  
Only players with the permission `liteplaytimerewards.reward.testrewardid3` will be able to work towards this reward and claim it.  
The notification and broadcast notification will be displayed to the player through a bossbar.  
The player will receive a diamond and get the absorption effect for 20 seconds upon claiming the reward.