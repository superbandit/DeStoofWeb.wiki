Welcome to the DeStoofWeb wiki!

InviteLink for this bot: 
https://discordapp.com/oauth2/authorize?client_id=416698597921521675&permissions=8&scope=bot  
**V 3.0.0**  
\+ Refactored everything again! Why do i keep doing this?  
\+ Added some sweet new bot owner commands, You wouldnt care about the details as you cant use them.  

**V 2.0.0**  
\+ Added setchannel back for less confusements  

\+ Refactored lots of code and migrated to ravendb!  

**V 1.5.0**  
\+ Added custom commands! try them out with !createcommand, !customcommands and !deletecommand.  
\- Removed the !sendmessagesto commands as they were too confusing for what they did.  

\- Fixed some spellingmistakes.  

**V 1.4.0**  
\+ Various internal improvements for future updates.  
\+ Bot now knows what to do with DM's.  
\+ Log on guild joining/leaving.  

\+ Faster overall response time.  
\- Bot now only logs messages that are sent to or from twitch for my db is filling up too fast.  
\- Fixed not being able to connect to twitch channels with uppercase channel names.

**V 1.3.0**  
\+ Added !twitch webhook command - Send a message whenever your twitch channel goes live.  
\+ Added !settings command - see your servers current settings.  
\+ You can now optionally specify the channel with !twitch connectchat [channel].  
\- Removed !resetsettings, !leaveserver and !twitch setchannel - Unnecessary commands.  

\+ Changed command routing again!  
\+ Added logs for myself :)  
\+ Added admin command to make bot leave a channel.  
\+ Started with twitter integration so when you tweet, channel posts tweet.  
\- Tried to upgrade to .net core 2.1 but failed miserably.  

**V 1.2.0**  
\+ Added !stats command for your information. Its the old messages command + more!  
\+ Added experimental message that gets sent when your specified twitch channel goes live. It defaults to the channel set with !twitch setchannel [channel].  
\+ Added couple of admin commands only i can access!  
\+ Added a standard message that gets sent when you private message the bot.  
\- Removed !messages command.

\+ Improved the way messages are routed internally.

**V 1.1.2**  
\+ Improved Help command to take permissions into account.  
\- Fixed Discord messages being sent to twitch from channels not set in settings.

**V 1.1.1:**  
\- Fixed setting a new channel and not leaving the old one.

**V 1.1.0:**  
\+ Added two way messaging with twitch.

**V 1.0.0:**  
\+ Bot can now have unlimited guilds and twitch chats.  
\+ Added test environment.  
\- Removed commands nothing to do with what the bot should do.

\+ New help command with embed.  
\+ New prefix change command.  
\+ New leave guild/twitch chat command.

\- Null in db on no nickname fixed.  
\- Fixed couple spelling mistakes.