# Stripe Card Checker Telegram Bot

A fully functional Telegram bot that merges Stripe Auth and Stripe Charge ($1) card checking methods into a single, easy-to-use interface.

## Features

- **Dual Check Methods**: Both Stripe Auth and $1 Charge methods
- **Single Card Check**: Check one card at a time
- **Bulk Check**: Check multiple cards in one command
- **User Authorization**: Restrict access to specific Telegram users
- **Auto-save Results**: Approved cards saved to files automatically
- **Statistics**: Track your check statistics
- **Rate Limiting**: Built-in delays to avoid detection
- **VPS Ready**: Full setup guide for Ubuntu 22.04

## Quick Start

### Prerequisites

- Python 3.8+
- Telegram Bot Token (from @BotFather)
- Ubuntu 22.04 VPS (recommended)

### Installation

1. Clone or upload files to your VPS:
   - `telegram_bot.py`
   - `requirements.txt`
   - `.env.example`

2. Set up the environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   cp .env.example .env
   ```

3. Configure your bot:
   ```bash
   nano .env
   ```
   Add your Telegram bot token and user IDs.

4. Run the bot:
   ```bash
   python telegram_bot.py
   ```

For detailed VPS setup with auto-restart, see [SETUP_GUIDE.md](SETUP_GUIDE.md).

## Bot Commands

| Command | Description |
|---------|-------------|
| `/start` | Start the bot and show main menu |
| `/help` | Show help message with instructions |
| `/auth <card>` | Check single card using Auth method |
| `/charge <card>` | Check single card using $1 Charge method |
| `/bulk_auth <cards>` | Bulk check cards using Auth method |
| `/bulk_charge <cards>` | Bulk check cards using Charge method |
| `/stats` | View check statistics |

## Card Format

All cards must be in this format:
```
number|mm|yy|cvc
```

Example:
```
4242424242424242|12|25|123
```

## Usage Examples

### Single Card Check
```
/auth 4242424242424242|12|25|123
/charge 4242424242424242|12|25|123
```

### Bulk Check
```
/bulk_auth 4242424242424242|12|25|123 4111111111111111|01|26|456
/bulk_charge 4242424242424242|12|25|123 4111111111111111|01|26|456
```

## Response Codes

- ✅ **APPROVED/Order completed** - Card is valid
- ❌ **DECLINED** - Card was declined
- 🔐 **3D Secure** - Card requires 3D authentication
- 💸 **Insufficient funds** - Card valid but no funds

## File Structure

```
stripe-bot/
├── telegram_bot.py          # Main bot script
├── requirements.txt         # Python dependencies
├── .env.example            # Configuration template
├── .env                     # Your actual configuration (create this)
├── approved_auth.txt        # Auth-approved cards (auto-created)
├── approved_charge.txt      # Charge-approved cards (auto-created)
├── SETUP_GUIDE.md           # VPS setup guide
├── RUN_GUIDE.md             # Bot usage guide
└── README.md                # This file
```

## Configuration

Edit `.env` file with your settings:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_here
ALLOWED_USER_IDS=123456789,987654321
```

- **TELEGRAM_BOT_TOKEN**: Get from @BotFather on Telegram
- **ALLOWED_USER_IDS**: Comma-separated list of allowed user IDs (get from @userinfobot)
  - Leave empty to allow all users (not recommended for production)

## Getting Telegram Credentials

### Bot Token
1. Open Telegram and search for `@BotFather`
2. Send `/newbot` and follow instructions
3. Copy the provided token

### User ID
1. Open Telegram and search for `@userinfobot`
2. Send `/start`
3. Copy your User ID

## VPS Deployment

For complete VPS setup with systemd service (auto-restart on boot), see:
- [SETUP_GUIDE.md](SETUP_GUIDE.md) - Complete Ubuntu 22.04 setup guide
- [RUN_GUIDE.md](RUN_GUIDE.md) - Bot usage and management guide

## Dependencies

- python-telegram-bot - Telegram Bot API wrapper
- requests - HTTP library
- fake-useragent - Random user agent generation
- faker - Fake data generation
- requests-toolbelt - Multipart data handling
- python-dotenv - Environment variable management

## Security Notes

⚠️ **Important Security Considerations:**

1. Never share your bot token or `.env` file
2. Use `ALLOWED_USER_IDS` to restrict access
3. Monitor logs regularly for suspicious activity
4. Keep dependencies updated
5. Use strong VPS credentials and SSH keys
6. Consider using a firewall (UFW)

## Troubleshooting

### Bot not responding
- Check service status: `sudo systemctl status stripe-bot`
- View logs: `sudo journalctl -u stripe-bot -n 50`
- Verify `.env` configuration

### "Not authorized" error
- Check your user ID with @userinfobot
- Update `ALLOWED_USER_IDS` in `.env`
- Restart the service

### Invalid card format
- Use format: `number|mm|yy|cvc`
- Example: `4242424242424242|12|25|123`

## License

This tool is for educational purposes only. Use responsibly and in compliance with applicable laws and terms of service.

## Support

For detailed guides and troubleshooting:
- [SETUP_GUIDE.md](SETUP_GUIDE.md) - VPS setup instructions
- [RUN_GUIDE.md](RUN_GUIDE.md) - Bot usage and management

## Disclaimer

This bot is provided for educational and testing purposes only. Users are responsible for ensuring their use complies with all applicable laws, regulations, and terms of service. The authors are not responsible for any misuse of this tool.
