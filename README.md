# Minecraft AI Bot (Termux Edition)
### Made by Sorvexxa

A controllable Minecraft bot with a web control panel — runs entirely on
your phone via Termux. Connects to any Java Edition server (like your
Aternos server), stays alive, remembers players, replies in chat using a
free AI (Groq), and can follow/build on simple command.

## What it can do

- **Multi-bot control panel** — add and run several bots at once, each with its own server, username, and password
- **Anti-AFK** — jumps, looks around, and walks a little every 20-30 seconds
- **Wandering** — walks to random nearby spots every 15-30 seconds so it doesn't just stand still
- **Auto-eat** — eats food from its inventory automatically when hungry
- **Auto-respawn** — clicks respawn automatically on death
- **Auto-reconnect** — reconnects 10 seconds after any disconnect/kick (this also means: start your Aternos server whenever you like, and the bot will auto-join within 10 seconds once it's online)
- **Login/Register** — handles AuthMe-style `/register` and `/login` automatically, if you set a password
- **Player memory** — remembers each player's name and their last few chat messages
- **AI chat replies** — if a player types `<botname> <message>`, the bot replies using Groq's free AI, with a cheerful girl persona - extra warm toward the owner (set via `OWNER_NAME` in `bot.js`, default `Sorvexxa`)
- **Owner instant-teleport** — when the owner specifically says `<botname> come` / `<botname> aa jao` / `<botname> mere paas aao`, the bot teleports straight to them (needs the bot to have teleport permission - see note below). Anyone else saying the same thing gets a normal walk-over follow instead
- **Follow** — `<botname> follow me` makes any player be followed; `<botname> stop` stops it. If the player isn't nearby, the bot replies that they're too far instead of failing silently
- **Bring food** — `<botname> la do khana` / `<botname> bring food` walks over and gives the asker one food item, if the bot is carrying any
- **Mining on command** — `<botname> mine <block_id>` (e.g. `mine oak_log`, `mine iron_ore`) walks to and mines the nearest matching block
- **Crafting on command** — `<botname> craft <item_id>` (e.g. `craft stone_pickaxe`, `craft iron_sword`) crafts the item IF the materials are already in inventory and a crafting table is nearby - this does not auto-gather or auto-smelt missing materials
- **Basic building** — `<botname> build wall` places a line of blocks; `<botname> build house` attempts a small 3x3 shelter (both experimental)
- **Hunting for food** — `<botname> khana chahiye` hunts the nearest animal (cow/pig/chicken/sheep) for raw food (doesn't cook it)
- **Self-defense** — `<botname> bachao` / `help me` fights off nearby hostile mobs for ~15 seconds; it also fights back on its own if it takes damage
- **Farming** — `<botname> farming karo` harvests a few nearby crop blocks and replants seeds if it's carrying any
- **Tree chopping** — `<botname> chop tree` fells the nearest tree trunk
- **Survival mode** — `<botname> survival on` starts an automatic loop that checks what the bot has and does the next reasonable thing: hunt if hungry, chop wood if low, craft a table, make a wooden then stone pickaxe, look for iron ore, build a shelter, then farm. `<botname> survival off` stops it. This is a simple priority checklist, not true intelligent planning - see limitations below.
- **Bots talking to each other** — if you run two or more bots on the same server, they'll notice and reply to each other's chat messages automatically (capped at 6 exchanges per "conversation streak", resetting after a minute of silence, so they don't chatter forever or burn through AI usage)
- **Plugin/command help** — if the owner asks something like `<botname> /help tpa` or `<botname> how does sethome work`, the AI switches to a clearer, more informative explanation instead of its usual short playful reply. This comes from the AI's general knowledge of common Minecraft plugins, not by reading your server's actual plugin docs, so it may guess for unusual/custom plugins
- **Help** — `<botname> help` makes it list its own commands in chat
- **Owner Console** — each bot card has its own command box for typing any of the above directly, plus `say <message>`, `look at <player>`, `goto <x> <y> <z>`, or anything else (sent as-is)

> **Honest limitations:**
> - This is NOT a fully human-like player - it won't build real houses, fight well, or make smart survival decisions on its own.
> - "Survival mode" is a simple rule-based checklist (gather wood → tools → stone tier → shelter → farm), not real intelligent planning. It doesn't automate furnace smelting (no iron/diamond tools beyond gathering ore), doesn't avoid danger intelligently, and can get stuck if something unexpected happens - it's a starting point, not a finished "plays Minecraft perfectly" AI.
> - Crafting only works with materials already on hand; it does not automatically mine ore and smelt it into ingots for you.
> - The owner instant-teleport command needs the bot's Minecraft account to have permission to run `/tp`. Either `op` the bot once from the **server console** (not from the bot itself - that's still console-only, by design), or grant it teleport permission via a permissions plugin like LuckPerms without full OP.

## Setup in Termux

**1. Install Node.js**
```
pkg install nodejs -y
```

**2. Get this project onto your phone**
Extract the zip file into a folder, e.g. `~/mc-ai-bot`, so you have:
```
mc-ai-bot/
├── package.json
├── index.js
├── bot.js
├── ai.js
├── public/index.html
└── README.md
```

**3. Install dependencies**
```
cd mc-ai-bot
npm install
```
This downloads `express`, `mineflayer`, `mineflayer-pathfinder`, and `groq-sdk`. It may take a few minutes.

**4. (Optional) Get a free Groq API key for AI chat replies**
- Go to [console.groq.com](https://console.groq.com) in your browser
- Sign up free (no card needed)
- Go to **API Keys** → **Create API Key** → copy it (starts with `gsk_...`)

**5. Set the key as an environment variable (optional)**
```
export GROQ_API_KEY=gsk_your_key_here
```
Run this every time before starting the bot, or add it to `~/.bashrc` so it's automatic:
```
echo 'export GROQ_API_KEY=gsk_your_key_here' >> ~/.bashrc
```
If you skip this step, the bot still works — it just won't send AI chat replies.

**6. Start the server**
```
node index.js
```
You'll see:
```
Control panel running - open http://localhost:8080 in your browser
```

**7. Open the control panel**
On the **same phone**, open your normal browser app and go to:
```
http://localhost:8080
```
Fill in your server's IP, port, and a bot username, then tap **Start**.

## Keeping it running

- Keep Termux open (don't swipe it away). Run `termux-wake-lock` in another
  session so Android doesn't kill it when the screen turns off.
- If you close Termux, the bot stops — this is a phone process, not a
  cloud service, so it only runs while Termux is running.

## Notes on Aternos

Aternos may flag or disconnect automated/bot connections, and free servers
shut down automatically when there's no real activity for a while. This
bot is best thought of as an experiment/companion, not a guaranteed
always-online solution.

## Extending it

All the actual bot logic is in `bot.js`, kept separate from the web server
(`index.js`) and the AI logic (`ai.js`). Comments throughout explain what
each part does, so you (or an AI helper) can add more commands or
behaviors later.
