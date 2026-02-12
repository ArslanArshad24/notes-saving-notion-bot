# 📒 Telegram → SQLite → Notion Notes Bot

A simple Telegram bot that saves notes locally in SQLite and optionally syncs them to Notion.

## 🚀 Features
- Save notes using `/note`
- Store notes locally in SQLite
- Sync notes to Notion database
- Environment-based configuration

## ⚙️ Setup

### 1. Install dependencies
```
pip install -r requirements.txt
```

### 2. Create .env file
 create `.env` variables with the following:
 BOT_TOKEN=<your_bot_token>
 NOTION_TOKEN=<your_notion_token>
 NOTION_DATABASE_ID=<your_notion_database_id>


### 3. Run
```
python bot.py
```

## 🏗 Architecture

User (Telegram)
        ↓
Telegram Bot
        ↓
SQLite (local storage)
        ↓
Notion API (optional sync)
