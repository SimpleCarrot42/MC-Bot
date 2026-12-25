<div align="center">

# 🤖 MC-Bot

**A lightweight Mineflayer Minecraft bot controlled from in-game chat.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Mineflayer](https://img.shields.io/badge/Mineflayer-bot-4B9CD3?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

</div>

MC-Bot connects to a Minecraft server and listens for chat commands, so you can drive it while playing. It can find ores, follow players, drop loot, guard coordinates, and fight nearby mobs.

## 💬 Commands

Send these in chat (any player can trigger them):

| Command | What it does |
| --- | --- |
| `find <ore> [ore...]` | Finds the nearest matching ore within 64 blocks and walks to it |
| `follow <player>` | Follows the named player |
| `follow me` | Follows the player who sent the message |
| `drop <item>` | Drops matching items from the inventory, unless water or lava is directly below |
| `guard <x> <y> <z>` | Walks to the coordinates and attacks nearby mobs every 2 seconds |
| `raid all` | Follows you and attacks nearby mobs |
| `destroy all` | Attacks nearby mobs and digs the block below on a loop |

## 🚀 Setup

1. Install [Node.js](https://nodejs.org/) 18 or newer.
2. Install the dependencies:

```sh
npm install mineflayer mineflayer-pathfinder minecraft-data
```

3. Set the server address, port, and bot username at the top of `Bot-3.2.1.js`:

```js
const bot = mineflayer.createBot({
    host: 'Serevr IP',   // replace with your server address
    port: 25565,
    username: 'Bot name'
});
```

4. Start the bot:

```sh
node Bot-3.2.1.js
```

## 📝 Notes

- The script does not handle Microsoft account authentication, so use a server that accepts the bot's username (for example offline mode or a proxy).
- `guard`, `raid all`, and `destroy all` start repeating loops that keep running until the bot disconnects.
- Pathfinding uses `mineflayer-pathfinder`; scaffolding placement is disabled in the default movements.

## 📄 License

MIT — see [LICENSE](LICENSE).
