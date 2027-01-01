# Split — Telegram Bill-Splitting Bot

A Telegram bot that splits restaurant bills fairly. Snap a photo of a receipt and it reads the items automatically, or enter everything by hand — either way it handles shared items, GST, and service charge for you.

## Features

- **Receipt scanning** — send a photo and the bot extracts line items, prices, and tax/service charge info using Gemini 3.5 Flash-Lite (via OpenRouter). Detected items can be edited, added to, or removed before splitting.
- **Manual entry** — two modes:
  - **Equal split** — total bill ÷ number of people.
  - **Individual split** — each person's items and prices entered separately, with support for items shared between specific people.
- **Tax handling** — Singapore GST (9%) and service charge (10%) presets, custom percentages for other countries, and automatic detection of whether a receipt's prices are already tax-inclusive.
- **Review & edit flow** — every step (items, assignments, taxes) can be revisited before the final split is generated.
- **Inline keyboards throughout** — no need to type commands mid-flow; buttons drive the conversation.

## Commands

| Command    | Description                    |
|------------|---------------------------------|
| `/split`   | Start splitting a bill (choose scan or manual) |
| `/scan`    | Jump straight to receipt photo upload |
| `/manual`  | Jump straight to manual entry |
| `/restart` | Clear the current session |
| `/cancel`  | Cancel the current session |
| `/help`    | Explain how the bot works |

## Tech stack

- [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) — bot framework, conversation handlers
- [OpenRouter](https://openrouter.ai/) (`google/gemini-3.5-flash-lite`) — receipt image parsing
- [FastAPI](https://fastapi.tiangolo.com/) — webhook endpoint for serverless deployment
- [Pillow](https://python-pillow.org/) — image compression before sending to the AI
- [Vercel](https://vercel.com/) — serverless hosting (webhook mode)

## Project structure

```
bot.py           # All bot logic: conversation states, handlers, receipt parsing, split math
bot_app.py        # Local entry point — runs the bot with long polling
api/index.py      # Vercel serverless entry point — runs the bot via webhook (FastAPI)
vercel.json       # Routes all requests to api/index.py
requirements.txt  # Python dependencies
```

## Setup

1. **Clone and install dependencies**

   ```bash
   git clone https://github.com/Keonnnnn/Keikie_TelegramBot.git
   cd Keikie_TelegramBot
   python -m venv venv
   venv\Scripts\activate   # Windows
   pip install -r requirements.txt
   ```

2. **Configure environment variables**

   Create a `.env` file in the project root:

   ```
   BOT_TOKEN=your-telegram-bot-token
   OPENROUTER_API_KEY=your-openrouter-api-key
   ```

   - `BOT_TOKEN` — from [@BotFather](https://t.me/BotFather) on Telegram.
   - `OPENROUTER_API_KEY` — from [openrouter.ai](https://openrouter.ai/), used for receipt image parsing.

## Running locally

Runs the bot with long polling — no public URL needed:

```bash
python bot_app.py
```

## Deployment (Vercel)

The bot can also run as a webhook via a FastAPI app on Vercel:

1. Push the repo to GitHub and import it into Vercel.
2. Set `BOT_TOKEN` and `OPENROUTER_API_KEY` as environment variables in the Vercel project settings.
3. Once deployed, register the webhook with Telegram:

   ```bash
   curl "https://api.telegram.org/bot<BOT_TOKEN>/setWebhook?url=https://<your-vercel-domain>/api/telegram"
   ```

`vercel.json` rewrites all incoming requests to `api/index.py`, which lazily initializes the bot application and processes each update.
