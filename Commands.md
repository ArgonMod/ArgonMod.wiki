
[AutoMod](https://github.com/anishanne/Argon/wiki/Commands#auto-mod) - Automatically prevent's things like swear words, links, invites and spam from being posted in server.
<br><br>
[Moderation](https://github.com/anishanne/Argon/wiki/Commands#moderation) - Issue adminstrative actions against users within seconds. 
<br><br>
[ModLog](https://github.com/anishanne/Argon/wiki/Commands#mod-log) - Records every action ever taken against a user.
<br><br>
[Verification](https://github.com/anishanne/Argon/wiki/Commands#verification) - Prevents self bots by requiring users to solve simple math problem before entering your server.
<br><br>
[Warnings](https://github.com/anishanne/Argon/wiki/Commands#moderation) - Warn users when they do something bad and automatically take action when they reach a certain amount of warnings.
<br><br>

## __Mod Log__ 
Logging of every action done by moderators.<br><br>
`-modlog` - Shows up all of modlog configuration commands.<br>
`-modlog channel [#channel]` - Change the channel where we log all <br>
`-modlog toggle` - Doesn't send messages in modlog channel, but logs them in database.<br>
`-modlog from [@user]` - Shows all of the actions given to a certain user.<br>
`-modlog settings` - Shows overview of current server configurations.<br>
<br>
<br>
## __Auto Mod__ 
Automatically remove things like links, invites, spam and more.<br><br>
`-automod` - Shows the current automod configurations.<br>
`-automod modlog [#channel]`  - This will set a channel for all the automod logs to be sent to.<br>
`-automod anti-link [on/off]` - Prevents links from being posted in the server.<br>
`-automod anti-invite [on/off]` - Prevents server invites from being posted in the server.<br>
`-automod anti-spam [on/off]` - Prevents spam from being posted in the server. <br>
`-automod ignore [@role]` - This role is the role which doesn't get the filters applied to it.
<br>
### __Anti Swear__
Prevent's swear words from being posted in server. The swear word list is fully configurable.<br><br>
`-antiswear` - Shows the current anti-swear configurations.<br>
`-antiswear badwords`  - View the bad words list.<br>
`-antiswear badwords add [word]`  - Add a word to the bad words list.<br>
`-antiswear badwords remove [word]`  - Remove a word from the bad words list.<br>
`-antiswear goodwords`  - View the good words list.<br>
`-antiswear goodwords add [word]`  - Add a word to the good words list.<br>
`-antiswear goodwords remove [word]`  - Remove a word from the good words list.<br>
<br>
### __Anti Spam__
Prevent's spam from being posted in server. The limits are fully configurable.<br><br>
`-antispam toggle` - Toggle the anti spam. If it's on turn it off and vice versa.
`-antispam set [time] [message]` - Sets how many messages can be send in a certain amount of time before it's declared spam.
`-antispam punishment add [punishment] (time)` - Add a punishment to the list of punishments that will be executed when a user spams.
`-antispam punishment remove [punishment]` - Remove a punishment from the list of punishments that will get executed when a user spams.
`-antispam settings` - View the current antispam settings.
<br>
<br>
## __Moderation__
Quickly remove users from your server.<br><br>
`-kick [@user] (reason)` - Kick the user specified with the reason specified.<br>
`-softban [@user] (reason)` - Softban the user specified with the reason specified.<br>
`-tempban [@user] [time] (reason)` - Ban the user specified for the time specified with the reason specified.<br>
`-ban[@user] (reason)` - Ban the user specified with the reason specified.<br>
<br>
### __Mute__
Prevent users from talking for a set amount of time.<br><br>
`-mute [@user] (reason)` - Mute the user specified with the reason specified.<br>
`-unmute [@user]` - Unmute the user specified.<br>
`-muterole create` - Creates the mute role.<br>
`-muterole set [@role]` -  Sets the mute role to the role specified.<br>
`-mutedlist` - See all of the muted users in the server.<br>
`-mutedinfo [@user]` - Get the information on why the user was muted.<br>
<br>
### __Warning__
Warn users and automatically execute punishments on them when they reach a certain amount of warnings.<br><br>
`-warn [@user] (reason)` - Warn the user specified with the reason specified.<br>
`-warnings [@user]` - View all the warnings a user has had.<br>
`-autorule` - Configure the autorule system (Automatically take an action when a user gets a certain amount of warnings.<br>
`-autorule` - Get list of current rules.
`-addrule` - Add a rule to the autorule system.<br>
`-removerule[number]` - Remove a certain rule, you can get the rule number from the `-autorule` command.<br>
