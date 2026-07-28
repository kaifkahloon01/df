# Run Guide - Stripe Card Checker Telegram Bot

This guide explains how to use the Stripe Card Checker Telegram Bot after it has been set up.

## Bot Commands

### Start the Bot
Send `/start` to begin:
```
/start
```

This will display the main menu with available options:
- 🔐 Auth Check - Check card using Auth method
- 💳 Charge Check - Check card using $1 Charge method
- 📊 Stats - View statistics

### Help
Send `/help` to see detailed instructions:
```
/help
```

## Card Format

All card checks require the following format:
```
number|mm|yy|cvc
```

**Example:**
```
4242424242424242|12|25|123
```

Where:
- `number` - 16-digit card number
- `mm` - 2-digit expiration month (01-12)
- `yy` - 2-digit expiration year
- `cvc` - 3 or 4-digit security code

## Single Card Check

### Auth Check
Check a single card using the Auth method:
```
/auth 4242424242424242|12|25|123
```

### Charge Check
Check a single card using the $1 Charge method:
```
/charge 4242424242424242|12|25|123
```

**Response Examples:**
- ✅ APPROVED - Card is valid
- ❌ DECLINED - Card was declined
- 🔐 3D Secure - Card requires 3D authentication
- 💸 Insufficient funds - Card valid but no funds

## Bulk Card Check

### Bulk Auth Check
Check multiple cards using Auth method (space-separated):
```
/bulk_auth 4242424242424242|12|25|123 4111111111111111|01|26|456
```

### Bulk Charge Check
Check multiple cards using $1 Charge method (space-separated):
```
/bulk_charge 4242424242424242|12|25|123 4111111111111111|01|26|456
```

**Note:** Bulk checks have rate limiting (2 second delay between checks) to avoid detection.

## Statistics

View your check statistics:
```
/stats
```

This will show:
- Total approved cards (Auth method)
- Total approved cards (Charge method)
- File locations for saved results

## Saved Results

Approved cards are automatically saved to files:
- `approved_auth.txt` - Cards approved via Auth method
- `approved_charge.txt` - Cards approved via Charge method

**File Format:**
```
card|result|timestamp
```

**Example:**
```
4242424242424242|12|25|123|APPROVED|2026-07-28 11:54:00
```

## Managing the Bot Service

### Check Service Status
```bash
sudo systemctl status stripe-bot
```

### Start the Bot
```bash
sudo systemctl start stripe-bot
```

### Stop the Bot
```bash
sudo systemctl stop stripe-bot
```

### Restart the Bot
```bash
sudo systemctl restart stripe-bot
```

### View Live Logs
```bash
sudo journalctl -u stripe-bot -f
```

Press `Ctrl+C` to exit log viewing.

### View Recent Logs
```bash
sudo journalctl -u stripe-bot -n 50
```

## Updating the Bot

### 1. Stop the Service
```bash
sudo systemctl stop stripe-bot
```

### 2. Update Files
Upload new versions of `telegram_bot.py` and `requirements.txt` to your VPS.

### 3. Update Dependencies (if needed)
```bash
cd ~/stripe-bot
source venv/bin/activate
pip install -r requirements.txt --upgrade
```

### 4. Restart the Service
```bash
sudo systemctl start stripe-bot
```

### 5. Verify Status
```bash
sudo systemctl status stripe-bot
```

## Troubleshooting

### Bot Not Responding

1. Check service status:
```bash
sudo systemctl status stripe-bot
```

2. If service is not running, start it:
```bash
sudo systemctl start stripe-bot
```

3. Check logs for errors:
```bash
sudo journalctl -u stripe-bot -n 50
```

### "Not Authorized" Error

If you receive "You are not authorized to use this bot":

1. Check your `.env` file:
```bash
cat ~/stripe-bot/.env
```

2. Get your Telegram User ID from @userinfobot
3. Update `ALLOWED_USER_IDS` in `.env`:
```bash
nano ~/stripe-bot/.env
```

4. Restart the service:
```bash
sudo systemctl restart stripe-bot
```

### Invalid Card Format

Ensure you're using the correct format:
```
number|mm|yy|cvc
```

Common mistakes:
- Using commas instead of pipes
- Missing fields
- Wrong date format

Example of correct format:
```
4242424242424242|12|25|123
```

### Rate Limiting Issues

If you're getting rate limiting errors:
- Reduce the number of concurrent checks
- Increase delay between bulk checks (edit `time.sleep(2)` in `telegram_bot.py`)
- Wait before retrying

## Security Best Practices

1. **Never share your bot token** with anyone
2. **Use ALLOWED_USER_IDS** to restrict access
3. **Monitor logs regularly** for suspicious activity
4. **Keep the bot updated** with the latest dependencies
5. **Use strong VPS credentials** and SSH keys
6. **Regularly backup** your approved cards files

## Advanced Usage

### Running Manually (for testing)

If you need to run the bot manually (not as a service):

```bash
cd ~/stripe-bot
source venv/bin/activate
python telegram_bot.py
```

Press `Ctrl+C` to stop.

### Custom Configuration

You can modify the bot behavior by editing `telegram_bot.py`:

- **Rate limiting**: Change `time.sleep(2)` to adjust delay
- **File paths**: Modify `APPROVED_AUTH_FILE` and `APPROVED_CHARGE_FILE`
- **User restrictions**: Edit `check_user_allowed()` function

### Backup Approved Cards

Regularly backup your approved cards:

```bash
cd ~/stripe-bot
tar -czf approved_cards_backup_$(date +%Y%m%d).tar.gz approved_auth.txt approved_charge.txt
```

## Support

If you encounter issues:
1. Check the logs: `sudo journalctl -u stripe-bot -n 100`
2. Verify your configuration in `.env`
3. Ensure all dependencies are installed
4. Check that your Telegram Bot Token is valid

## File Locations

- **Bot script**: `~/stripe-bot/telegram_bot.py`
- **Configuration**: `~/stripe-bot/.env`
- **Dependencies**: `~/stripe-bot/requirements.txt`
- **Virtual environment**: `~/stripe-bot/venv/`
- **Auth results**: `~/stripe-bot/approved_auth.txt`
- **Charge results**: `~/stripe-bot/approved_charge.txt`
- **Service file**: `/etc/systemd/system/stripe-bot.service`
- **Logs**: `journalctl -u stripe-bot`
