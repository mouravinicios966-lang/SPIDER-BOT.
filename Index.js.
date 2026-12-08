
const { Client, GatewayIntentBits } = require('discord.js');

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent
  ]
});

client.once('ready', () => {
  console.log('🕷️ SPIDER BOT está online!');
});

client.on('messageCreate', message => {
  if (message.author.bot) return;

  if (message.content === '!ping') {
    message.reply('🕷️ SPIDER BOT está funcionando!');
  }

  if (message.content === '!oi') {
    message.reply('Olá! Seja bem-vindo à nossa ORG! 🕷️');
  }
});

client.login(process.env.TOKEN);
