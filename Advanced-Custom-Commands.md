###Nitro's Advanced Custom Commands allow you to create commands that interface with the d.js library and the js environment.

####Variables:

These variables can be placed anywhere in your message and will be converted into their corresponding values when the command is run. 
<br>These are generally information about your server or the message, for example: member count, mentions in a message, etc.
<br>All variables must be surrounded by `{}`

####Guild: The guild this command was run in.
* `{guild}` - The name of this guild
* `{guild.id}` - The id of this guild
* `{guild.region}` - The location of this guild
* `{guild.channels}` - A list of every channel (text+voice) in the guild separated by `, `
* `{guild.channels.size}` - The total number of channels (text+voice) in the guild
* `{guild.channels.text}` - A list of every textChannel in the guild separated by `, `
* `{guild.channels.text.size}` - The total number of textChannels in the guild
* `{guild.channels.voice}` - A list of every voiceChannel in the guild separated by `, `
* `{guild.channels.voice.size}` - The total number of voiceChannels in the guild
* `{guild.roles}` - A list of every role in the guild separated by `, ` (May make message extremely long)
* `{guild.roles.size}` - The total number of roles in the guild
* `{guild.members}` - A list of every member in the guild separated by `, ` (May make message extremely long)
* `{guild.members.size}` - The total number of members in the guild
* `{guild.bots}` - A list of every bot in the guild separated by ```, ``` (May make message extremely long)
* `{guild.bots.size}` - The total number of bots in the guild
* `{guild.users}` - A list of every non-bot user in the guild separated by `, ` (May make message extremely long)
* `{guild.users.size}` - The total number of non-bot users in the guild

####Author: The one who initialized this command
* `{author}` - The name of the author in Mention Form
* `{author.name}` - The name of the author in Plain Text
* `{author.nickname}` - The nickname of the author on this server
* `{author.id}` - The id of the author
* `{author.roles}` - A list of roles the author has separated by `, `
* `{author.roles.size}` - The total number of roles the author has

####Bot: Nitro
* `{bot}` - The name of the bot (Nitro)
* `{bot.id}` - The ID of the bot
* `{bot.roles}` - A list of roles the bot has separated by `, `
* `{bot.roles.size}` - The total number of roles the bot has
* `{bot.guilds}` - The total number of guilds the bot is connected to
* `{bot.channels}` - The total number of channels the bot is connected to
* `{bot.users}` - The total number of users the bot is connected to

