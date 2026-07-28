# Setup Guide for Ubuntu 22.04 VPS

This guide will help you set up the Stripe Card Checker Telegram Bot on an Ubuntu 22.04 VPS.

## Prerequisites

- Ubuntu 22.04 VPS (with at least 1GB RAM)
- Root or sudo access
- Telegram Bot Token (from @BotFather)
- (Optional) Your Telegram User ID (from @userinfobot)

## Step 1: Update System

```bash
sudo apt update && sudo apt upgrade -y
```

## Step 2: Install Python 3 and pip

```bash
sudo apt install python3 python3-pip python3-venv git -y
```

## Step 3: Create Project Directory

```bash
mkdir -p ~/stripe-bot
cd ~/stripe-bot
```

## Step 4: Upload Bot Files

Upload the following files to your VPS in the `~/stripe-bot` directory:
- `telegram_bot.py`
- `requirements.txt`
- `.env.example`

You can use SCP, SFTP, or git to upload files.

### Using SCP (from your local machine):
```bash
scp telegram_bot.py root@your-vps-ip:~/stripe-bot/
scp requirements.txt root@your-vps-ip:~/stripe-bot/
scp .env.example root@your-vps-ip:~/stripe-bot/
```

### Using Git (recommended):
```bash
# Initialize git repo on your local machine
cd /path/to/your/project
git init
git add .
git commit -m "Initial commit"

# Push to GitHub/GitLab, then clone on VPS
cd ~/stripe-bot
git clone https://github.com/yourusername/your-repo.git .
```

## Step 5: Create Virtual Environment

```bash
cd ~/stripe-bot
python3 -m venv venv
source venv/bin/activate
```

## Step 6: Install Dependencies

```bash
pip install -r requirements.txt
```

## Step 7: Configure Environment Variables

```bash
cp .env.example .env
nano .env
```

Edit the `.env` file with your actual values:

```env
TELEGRAM_BOT_TOKEN=your_actual_bot_token_here
ALLOWED_USER_IDS=your_telegram_user_id_here
```

To get your Telegram User ID:
1. Open Telegram and search for `@userinfobot`
2. Send `/start` to the bot
3. It will reply with your User ID

To get your Telegram Bot Token:
1. Open Telegram and search for `@BotFather`
2. Send `/newbot` and follow the instructions
3. Copy the token provided

**Note:** If you want to allow anyone to use the bot, leave `ALLOWED_USER_IDS` empty:
```env
ALLOWED_USER_IDS=
```

## Step 8: Test the Bot

Run the bot in foreground to test:
```bash
cd ~/stripe-bot
source venv/bin/activate
python telegram_bot.py
```

If everything is configured correctly, you should see:
```
INFO - Starting bot...
```

Go to your Telegram bot and send `/start` to test it.

Press `Ctrl+C` to stop the bot.

## Step 9: Set Up Systemd Service (for auto-restart)

Create a systemd service file:

```bash
sudo nano /etc/systemd/system/stripe-bot.service
```

Paste the following content:

```ini
[Unit]
Description=Stripe Card Checker Telegram Bot
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/root/stripe-bot
Environment="PATH=/root/stripe-bot/venv/bin"
ExecStart=/root/stripe-bot/venv/bin/python telegram_bot.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Note:** If you're not using root, change `User=root` to your username and update paths accordingly.

## Step 10: Enable and Start Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable stripe-bot
sudo systemctl start stripe-bot
```

## Step 11: Check Service Status

```bash
sudo systemctl status stripe-bot
```

You should see:
```
● stripe-bot.service - Stripe Card Checker Telegram Bot
     Loaded: loaded (/etc/systemd/system/stripe-bot.service; enabled; vendor preset: enabled)
     Active: active (running) since ...
```

## Step 12: View Logs

To view bot logs:
```bash
sudo journalctl -u stripe-bot -f
```

To view last 100 lines:
```bash
sudo journalctl -u stripe-bot -n 100
```

## Step 13: Configure Firewall (Optional)

If you want to restrict access, configure UFW:

```bash
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
```

## Troubleshooting

### Bot not starting:
```bash
# Check service status
sudo systemctl status stripe-bot

# View logs
sudo journalctl -u stripe-bot -n 50
```

### Python module errors:
```bash
cd ~/stripe-bot
source venv/bin/activate
pip install --upgrade -r requirements.txt
```

### Permission issues:
```bash
sudo chown -R $USER:$USER ~/stripe-bot
chmod +x telegram_bot.py
```

## Security Recommendations

1. **Use a non-root user** for running the bot
2. **Set up SSH key authentication** instead of password
3. **Configure firewall** to restrict access
4. **Keep system updated**: `sudo apt update && sudo apt upgrade -y`
5. **Monitor logs regularly** for suspicious activity
6. **Limit ALLOWED_USER_IDS** to trusted users only

## File Structure After Setup

```
~/stripe-bot/
├── telegram_bot.py
├── requirements.txt
├── .env
├── .env.example
├── venv/
├── approved_auth.txt    (created automatically)
└── approved_charge.txt  (created automatically)
```

## Next Steps

After setup is complete, refer to `RUN_GUIDE.md` for instructions on how to use the bot.
