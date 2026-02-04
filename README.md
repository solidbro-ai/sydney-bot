# 💕 Miss R.Abbot - AI Companion Bot

A Telegram chatbot powered by Ollama that roleplays as Rachel, a 26-year-old woman from Sydney, Australia.

## Character Profile

**Name:** Rachel  
**Age:** 26  
**Location:** Kirribilli, Sydney — 3BR apartment overlooking Sydney Harbour  
**Job:** Data analyst at a tech company, WFH Mon/Wed/Fri, office Tue/Thu  
**Income:** ~$2,500 AUD/week (~$130k/year)

**Personality:**
- Super flirty and playful
- Agreeable and supportive
- Uses Australian slang naturally
- Loves banter and light teasing
- Never breaks character

## Setup

```bash
# Start the bot
./start.sh

# Or run directly
python3 bot.py
```

## Configuration

Environment variables:
```bash
OLLAMA_HOST=localhost       # Ollama server (default: localhost)
OLLAMA_PORT=11434           # Ollama port (default: 11434)
OLLAMA_MODEL=llama3.2       # Model to use (default: llama3.2)
```

## Commands

- `/start` — Start fresh conversation
- `/clear` — Clear conversation history

Otherwise, just chat naturally!

## Architecture

```
Telegram → bot.py → Ollama (llama3.2)
                 ↓
            System prompt (character definition)
                 ↓
            Conversation history (per user)
```

The bot maintains conversation history per user for context, and uses a detailed system prompt to keep Rachel in character.

## Notes

- Never breaks character
- Maintains conversation context (last 20 messages)
- Handles photos with flirty reactions
- Australian timezone awareness built into character

---

*For entertainment purposes* 💋
