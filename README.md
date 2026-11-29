# Sync Chat

![Discord bot](https://img.shields.io/badge/Discord_bot-5865F2?style=flat-square)
![No longer maintained](https://img.shields.io/badge/No_longer_maintained-6e7781?style=flat-square)
![2023](https://img.shields.io/badge/2023-6e7781?style=flat-square)

A Discord bot that links channels across different servers. Messages written in one linked channel show up in the others, so separate communities can share a conversation.

> [!NOTE]
> This project is no longer maintained. The code stays here as a record of what it was and how it was built.

## What it does

- Lets a server create a group, with an optional password, or join an existing one.
- Links a text or forum channel to a group with the `/group addchannel` slash command.
- Copies each message to the other linked channels through webhooks, using the sender's name, avatar and attachments.
- Mirrors edits and deletions of the original message.
- Copies forum posts and replies into the matching threads on other servers.
- Shows group information, lists public groups, and lets the owner rename a group or change its password. The command text is in French.

## How it was built

| Layer | Choice |
| --- | --- |
| Runtime | Node.js, discord.js 14 |
| Storage | SQLite through `sqlite3` |
| Logging | `pino` with `pino-pretty` |
| Linting | ESLint |
| Config | `dotenv` |

The bot never posts as itself. For every synced message it finds or creates a webhook on the target channel and sends the message through it. A `messages` table stores the pair of original and copied message IDs, which is how edits and deletes reach the right copy. A `threads` table does the same for forum threads.

```
commands/groups/   the /group slash command
events/            message create, update, delete
handlers/          command and event loaders
db.js              SQLite tables and setup
utils/             logger
```

## Run it locally

Create a `.env` file with `TOKEN` and `CLIENT_ID`.

```bash
npm install
npm run update-commands
npm start
```

`update-commands` registers the slash commands with Discord. Use `npm run dev` for auto reload.
