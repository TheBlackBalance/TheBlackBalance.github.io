# Black Balance Telegram Content

Content hub for the Black Balance Telegram channel. (Channel not yet created — see TODO below.)

## How it works

- Add a post to `content/YYYY/MM/DD/slug/index.md` — it gets published to the channel automatically.
- Edit an existing post — the message in the channel gets updated.

## Post format

```yaml
---
title: "Post title"
date: 2026-02-06
telegram_message_id:
---

Post text in Telegram Markdown format.
```

The `telegram_message_id` field is populated automatically after publishing.

## TODO

- Create the Telegram channel and bot.
- Set the `TELEGRAM_BOT_TOKEN` repository secret.
- Replace the placeholder `TELEGRAM_CHAT_ID` in `.github/workflows/telegram-publish.yml` with the real channel username.
