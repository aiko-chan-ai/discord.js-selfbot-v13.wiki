# Welcome to the discord.js-selfbot-v13 wiki!

I think there will be a lot of things here for you to use, by the way I also rewrote the document to make it easier to see .-.

But I'm lazy to update, so I need a contributor to add to the wiki :(

You should go to [Official Document](https://discordjs-self-v13.netlify.app/) for complete information

![ANIME-PICTURES NET_-_746376-8000x5000-virtual+youtuber-nijisanji-virtuareal-hanser+(virtuareal)-bai+yemeng-single](https://user-images.githubusercontent.com/71698422/165089548-c233e716-a9d9-4d36-922f-deed3fd65926.jpg)

Credits for artwork: https://anime-pictures.net/pictures/view_post/746376?lang=en

# Example Usage
`Discord.js v12 Document but working :))`
```js
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('ready', () => {
  console.log(`Logged in as ${client.user.tag}!`);
});

client.on('messageCreate', msg => {
  if (msg.content === 'ping') {
    msg.reply('pong');
  }
});

client.login('token');
```