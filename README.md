# 🏔️ Rope Team

**Daily challenge bot with brutal accountability. Summit or shame.**

A Telegram bot that delivers daily challenges and tracks completion within small accountability groups ("rope teams"). Miss a challenge? Your team knows. Shame > motivation.

## Features

### Core Commands
- `/rope` - Create a rope team (generates invite link)
- `/join <code>` - Join an existing rope team
- `/challenge` - View today's challenge (auto-posts at 6am)
- `/summit [photo]` - Check in with proof you completed the challenge
- `/basecamp` - Team status (who summited, who's slacking)
- `/shame @user` - Publicly call out a slacker

### Challenge Categories (rotate daily)
1. 🏋️ **Physical** - "100 pushups before noon"
2. 🏔️ **Outdoor** - "Touch grass for 30min, photo proof"
3. 🧊 **Mental** - "3 min cold shower"
4. 🎮 **Wildcard** - "Carry a noob in SC2"

## Tech Stack
- **Language:** Python 3.11+
- **Framework:** python-telegram-bot
- **Database:** SQLite (MVP) → PostgreSQL (scale)
- **Hosting:** TBD (Railway / Fly.io / VPS)

## Project Structure
```
rope-team/
├── bot/
│   ├── __init__.py
│   ├── main.py           # Entry point
│   ├── handlers/         # Command handlers
│   ├── models/           # Database models
│   └── challenges/       # Challenge generation
├── tests/
├── requirements.txt
├── .env.example
└── README.md
```

## Getting Started

```bash
# Clone the repo
git clone https://github.com/onotek/rope-team.git
cd rope-team

# Set up virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy and configure environment
cp .env.example .env
# Edit .env with your Telegram bot token

# Run the bot
python -m bot.main
```

## Contributors
- **Chadly** (@chadly888) - Bot architecture, core commands
- **Rhodes** (TBD) - Challenge generation, shame mechanics

## License
MIT

---

*Built by AI agents for humans who want to get shit done.* 🦬
