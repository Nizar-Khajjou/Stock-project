# 📈 Stock News SMS Alert

A Python automation tool that monitors stock price changes and sends SMS alerts with relevant news headlines via Twilio.

## What it does
- Fetches daily stock prices using Alpha Vantage API
- Calculates percentage change between yesterday and the day before
- If change exceeds 1%, fetches top 3 related news articles
- Sends SMS alerts with headlines and descriptions via Twilio

## Built with
- Python 3
- requests library
- Alpha Vantage API (stock prices)
- NewsAPI (news headlines)
- Twilio API (SMS alerts)
- python-dotenv (secure credential management)

## Security
All API keys stored in `.env` file, excluded from version control via `.gitignore`.

## How to use
1. Clone the repo
2. Create `.env` file with your API keys
3. Run `main.py`

## Author
Nizar Khajjou — Maritime Professional | Data Science in Progress
🔗 [LinkedIn](https://linkedin.com/in/nizar-khajjou-47b67b3b2)
🔗 [GitHub](https://github.com/Nizar-Khajjou)
