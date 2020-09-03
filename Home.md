**_This documentation is incomplete!_**

To learn how to set up the bot, please view [README.md](https://github.com/2JJ1/Private-Discord-Bot/blob/master/README.md).

_If you wish to use a feature, make sure it is turned on in settings.js. Most are turned off by default_

## Commands
_The command prefix is defined in settings.js. By default, it is "!", so this commands list will show commands using "!"._
The commands follow mostly the same convention as a typical Linux or Windows CLI. Options are defined with a double dash and option values should be enclosed by quotes if the value has spaces.

### Moderator commands
_Members with the moderator role, admin role, or ADMINISTRATOR permission are able to use these commands.

**Mute**  
Members with the mute role will not be able to send messages or talk in voice channels.
To add the mute role to a member, say, ```!mute @mention```.

You can set a temporary mute using the ```--hours``` option. You can specify between 1-336 hours(2 weeks max). Example: ```!mute @mention --hours 1```.  

Temporary mutes can also be set using the ```--days``` option with a number between 1-14. Example: ```!mute @mntion --days 1```.  

To attach a reason, append the ```--reason``` option and specify your text in between quotes. Example ```!mute @mention --reason "Broke rule #1"```.

**Unmute**  
By removing the mute role from a member, they will be able to send messages and talk in voice channels again. To remove the mute role from a member, say, ```!unmute @mention```.  

**Add mini-moderators**  
Mini-moderators are able to delete messages, use the mute command, unmute command, and purge command. To add the mini-moderator role to a member, say, ```!addminimoderator @mention```. The role will be created if it does not already exist.

**Remove mini-moderators**  
To remove the mini-moderator role from a member, say, "!removeminimoderator @mention".

**Ban**  
To ban a member from the guild, say, ```!ban @mention```. To attach a reason for the guild audit logs, append the "--reason" option. For example, ```!ban @mention --reason "Repetitively broke rule #1"```.

**Unban**  
To unban a member from the guild, say, ```!unban @mention```.

**Kick**  
To kick a member from the guild, say, ```!kick @mention```. To attach a reason for the guild audit logs, append the ```--reason``` option. For example, ```!ban @mention --reason "Spamming"```.

**Purge**  
This command will delete the messages from the text-channel this command was used in. Plainly saying, ```!purge``` will delete the latest 100 messages.  
To delete a more specific amount of messages, use the ```--count``` option. For example, ```!purge --count 50```. Choosing to not specify the count option will by default, use 100.  

The only delete messages containing a certain piece of text, use the ```--search``` option. For example, ```!purge --search "porn"``` will delete from the most recent 100 messages containing the text, "porn". You can use the ```--count``` option in combination.  

To filter using regex rather than using the string search filter, use the ```--regex``` option. For example, ```!purge --regex "/.orn/gi"``` will delete messages containing "PoRN-hub.com", "corn", and "BORN" from the latest 100 messages. You can use the ```--count``` option in combination.  

**Warn**  
To add the warn role to a member, say, ```!warn @mention```. If the role does not exist, it will be created. The role serves no purpose other than to apply a gray color to a member. It is a note for other moderators so they can judge to mute/kick/ban if they've been warned already.

To attach a reason for the guild audit logs, use the ```--reason``` option. For example, ```!warn @mention --reason "Broke rule #1"```.

**Slowmode**  
Using this command will enable Discord's built-in rate limit for the text-channel's message sending. The command would look like ```!slowmode 10``` to set a rate limit of 1 message per 10 seconds. The max seconds in time can be adjusted in {settings.moderator.maxSlowMode}

**Unwarn**  
To remove the warn role from a member, say, ```!unwarn @mention```.

**Add role**  
To add a role to a member, say, ```!addrole @mention @<!-- -->role|roleName```. Roles that can be added must be whitelisted in {settings.modCommands.addRoleWhitelist}. The array is expected to be a list of role IDs.

## Non-cli-features

{settings.prefix} : To initiate a command, the message must start with this string.

{settings.status} : The string value will be shown as the bot's Discord status while online.

{settings.logMessages} : If set to true, this will enable message logging. Logged messages will be logged to #logs. If the text-channel does not exist, it will be created. When a message is deleted, information on the deleted message will be logged(Who deleted it, who made the message, and the text content). When a message is edited, information on the edited message will be logged(Who made the message, the old text content, the new text content, and a link to the message).

{settings.antispam} : If set to true, this will enable the spam filter. This anti-spam is far from bulletproof. Repeat messages sent in bulk will be deleted. Messages sent too fast by the same user will be deleted.

{settings.antiinvite} : If set to true, messages containing a Discord guild invite link will be deleted. Note that this was more done to stop honest users. This can still be bypassed by masking a link with a redirect service, but at least that means the embed is gone.

{settings.antiIPLog} : If set to true, messages containing a known IP logger link will be deleted. This can still be bypassed by masking a link with a redirect service, but at least it adds some sort of wall.

{settings.chatbot} : If set to true, sent messages that start with a mention of this bot will trigger the bot to respond using AI. However, the AI is horrible right now. In the future, there will be an option to add an API key to use a premium chatbot API.

{settings.antiMuteBypass} : If set to true, this will cache users who are muted into the database. When a guild member leaves, their roles are removed by Discord. This feature will make the bot re-add the mute role.

{settings.autoResponder} : If enabled, this will enable the bot to respond using the pattern and instructions as found in {settings.autoResponders}

{settings.autoResponders} : The pattern and instructions to be used with {settings.autoResponder}. Please view the default {settings.autoResponders} options to figure out how to define your instructions and patterns.

{settings.welcomeMessage} : If a string is defined with a length greater than 0, the bot will send this string to members who join the guild.

{settings.bannedNameContainment} : An array of strings. Each element in the array is expected to be a string. If a member joins the guild and their username contains anything in the array, they will be banned. 

{settings.throttleMessages} : If set to true, this will enable the bot's message handling throttle based on {settings.throttleMessagesOptions}. Useful to set a more specific or lenient rate-limit compared to Discord's built-in "SLOWMODE" feature.

{settings.trackInvites} : If set to true, this will log new member join information to #logs. If the text-channel does not exist, it will be created. The logged information will include the member who joined, what invite they used, who made the invite, and how many uses the invite has.

{settings.moderator.rateLimitKicks} : If set to true, this will limit the number of kicks and bans to 25 per 24 hours. This will help prevent server nuking.

{settings.moderator.maxSlowMode} : The max rate limit time to be used with the ```!slowmode``` command.