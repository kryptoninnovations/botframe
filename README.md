<img width="800" height="100" alt="botframe - by krypton" src="https://github.com/user-attachments/assets/ed8dd94d-ba4a-48d0-a84e-b4423d55f633" />
<hr>

A lightweight Discord.js framework for private bots (bots that are only used in one server).  
No need to hand-write slash command registration or event routing, so you can focus on the core design of your bot.  
It just works, and it's what we use in our own bots here at krypton!

## Install
```bash
npm install github:kryptoninnovations/botframe#main
```
Requires `discord.js` ^14.26.4 in your project.

## Quick start
```js
const path = require('path');
const { FrameworkClient } = require('botframe');

const client = new FrameworkClient({
  commandsPath: path.join(__dirname, 'commands'),
  eventsPath: path.join(__dirname, 'events'),
  devUserIds: ['123456789012345678'],
  builtInCommands: {
    status: true,
    botframe: false,
  },
});

client.start(process.env.TOKEN);
```
    
## Config options
These get passed into `new FrameworkClient({ ... })`:

- `commandsPath` - folder containing your command category subfolders
- `eventsPath` - folder containing your event name subfolders
- `devUserIds` - user IDs allowed to run `devOnly` commands
- `builtInCommands` - enables or disables built-in commands (`status` and `botframe`, both enabled by default)
- `intents` - defaults to Guilds, GuildMembers, GuildMessages, MessageContent, DirectMessages
- `partials` - defaults to Message, Channel, Reaction
- anything else - passed straight through as normal discord.js `ClientOptions`

## Commands
Put one file per command in `commandsPath/<category>/<commandFile>.js`.

```js
// commandsPath/tools/ping.js
module.exports = {
  name: 'ping',
  description: 'Replies with pong',
  options: [], // optional, standard discord.js slash command options
  devOnly: false, // optional, restrict to devUserIds
  permissionsRequired: [], // optional, array of role IDs (not Discord permissions) allowed to use this command
  deleted: false, // optional, set true to remove this command from Discord

  callback: async (client, interaction) => {
    await interaction.reply('pong');
  },
};
```

Everything gets registered automatically when `client.start()` runs. New commands are created, existing ones are only edited if their description or options actually changed, and anything marked `deleted: true` gets removed from Discord (or just skipped if it was never registered).

### Command runtime
Before a command's `callback` runs, botframe checks:
1. It's not being used in DMs (guild only, not removable).
2. If `devOnly` is set, the user is in `devUserIds`.
3. If `permissionsRequired` (role IDs, not Discord permissions) is set, the user has at least one of those role IDs.

If `callback` throws, the error gets logged and the user just sees a generic "something went wrong" reply.

### Built-in commands
botframe comes with two commands by default: `/status`, which shows the framework version, your bot's version (pulled from your project's `package.json`), uptime, and client/WebSocket ping, and `/botframe`, which shows info about botframe. These commands can be disabled in your config options.

## Events
Put handler files in `eventsPath/<eventName>/<handlerFile>.js`, one folder per Discord.js event name. You can have as many handler files in a folder as you want.

```js
// eventsPath/messageCreate/logMessages.js
module.exports = async (client, message) => {
  console.log(`${message.author.tag}: ${message.content}`);
};
```

Handlers within a folder run in alphabetical file order, one after another.

## Attributions and AI disclosure
Built by krypton Innovations (more specifically, [@sys-leo](https://github.com/sys-leo), [@infinabit](https://github.com/infinabit) & [@Suitedupcat](https://github.com/Suitedupcat))  
Originally based on [@notunderctrl](https://github.com/notunderctrl)'s Discord.js v14 tutorial bot  
Generative AI was used for parts of the codebase, with AI-generated code reviewed and tested beforehand