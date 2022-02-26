Most all of the specific aspects of this resource can be adjusted in the config.lua file.

# CONFIGURATION OPTIONS:

`Config.Framework = true/false` The Framework and Currency System use different database table names so you must specify if you are using the ND Framework or not. If you are using the ND Framework, set this to `true`. If using the standalone currency system, set this to `false`.

`Config.ShouldWaitBetweenRobbing = true/false` (default true) By default, there is a cooldown period before a player can commit another robbery. If you wish to remove this cooldown, set this to `false`

`ConfigMinWaitSeconds = 60` and `ConfigMaxWaitSeconds = 180` These are minimum and maximum times for the cooldown. The script will perform a math.random action using these 2 config settings as range each time a robbery is committed. If you want a longer cooldown between robberies, raise these numbers. If you want less cooldown, lower them. These numbers are in seconds. Default is 60 and 180 (meaning it will be a random time between 1 and 3 minutes for the cooldown). If `Config.ShouldWaitBetweenRobbing` is set to `false` then these numbers do not matter as they will not be used.

`Config.RobDistance = 3` Default is 3 and from testing, this is a good range. If you want to be able to rob from a longer range, raise this number. 

`Config.RobAnimationSeconds = 30` This is the time required to perform a robbery in seconds. If you want robberies to take longer, raise this number. If you want robberies to be faster, lower it. I recommend setting this to be a balance between fair to the players committing the robberies and fair to any LEO that may respond to the robbery if a robbery alert is sent.

`Config.MinMoney = 10` and `ConfigMaxMoney = 200` This is the range determining how much the player will receive when committing a robbery. As with the cooldown, the script will do a math.random action using these 2 config settings to determine the amount received. Defaults being 10 and 200 mean a player will receive a random amount between $10 and $200 per robbery. Adjust these numbers as you see fit based on your server's economy but remember, these robberies are relatively low risk so if your cooldown time is low or disabled and your min/max money is high, it can be easy for a player to make money quickly. 

`Config.Notify = true` This determines if there is a chance of an automatic alert being sent when a robbery is committed. If you do not want alerts to be sent, set this to `false`.

`Config.AlertChance = 60` This determines what percentage of a chance there is for a robbery alert to be sent. The script does a math.random action between 1 and 100 and if that random number is at or below the value set here, an alert will be sent. The higher the number you set, the more likely chance an alert will be sent. If you want an alert sent every time, set this to `100`. If `Config.Notify` is set to `false` then this number is irrelevant as it will not be used. 



# LANGUAGE CONFIGURATION:

### Currently, the language config options, while in the config.lua, does not work as this is a coming feature. At the moment, all the language is set manually in the server and client lua files. The server and client files should be updated to use the config language settings very soon.
The below config options are where you can edit the text for the notifications and chat messages related to the robbery functions so you can customize it to your desire or translate the messages to other languages. You MUST retain the format shown in regards to beginning and ending with `"s` and the `.. cooldowntimer ..` and `..amount..` being outside the quotes. The config.lua has commented text that explains this in detail. 

The ~r~, ~y~ etc will set colors in the messages. A list of the available colors is in the commented text in the config.lua for your convenience.

`Config.TooSoon` If using the cooldown, this is the message players will see if they attempt to commit another robbery before their cooldown has completed.

`Config.VictimDead` If a player attempts to rob a dead NPC, this is the message they will get.

`Config.ActualPlayer` If a player attempts to rob another player instead of an NPC, this is the message they will get.

`Config.TooFar` This is the message players see if they attempt a robbery while too far away from their intended victim.

`Config.Started` Message shown when a robbery is successfully started.

`Config.Cooldown` This message will display when a robbery is completed and will show the player how long they must wait before attempting another robbery. (You must retain the `.. cooldowntimer ..` as shown OUTSIDE the quotes for the cooldown time to be displayed in the message.

`Config.Completed` Message received when a robbery is completed.

`Config.Reset` This is the message shown after the cooldown time is completed. 

`Config.StealAmountTitle` and `Config.StealAmountMessage` This a 2 part message that that shows in chat telling the player how much they stole. The Title is who the message is from. (As with the cooldown, you must retain the `..amount..` outside the quotes in order for the message to display how much they stole in the message.

`Config.AlertTitle` and `Config.AlertMessage` Again, 2 part message with Title being who it is from. This is the message that will be sent if the random chance for the alert is triggered. The street name(2) are handled automatically at the end of this message.



