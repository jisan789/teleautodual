# Telegram Multi-Account Broadcast Service

This service runs several Telegram accounts concurrently using Telethon. It is designed for deployment as a Render Python web service.

## Configuration

All credentials and broadcast settings are stored in `config.json`.

The JSON structure is:

- `telegram.api_id`: one shared Telegram API ID.
- `telegram.api_hash`: one shared Telegram API hash.
- `accounts`: a list of Telegram accounts.
- Each account contains `id`, `name`, `session`, `messages`, `interval_minutes`, `message_limit_per_group`, `rounds`, `target_groups`, and cleanup settings.

Example:

```json
{
  "telegram": {
    "api_id": 35126153,
    "api_hash": "YOUR_API_HASH"
  },
  "accounts": [
    {
      "id": "account_1",
      "name": "Account 1",
      "session": "YOUR_STRING_SESSION",
      "messages": ["Your broadcast message"],
      "message_limit_per_group": 2,
      "interval_minutes": "3-5",
      "rounds": 0,
      "target_groups": "all",
      "clear_previous_messages": true,
      "clear_messages_scan_limit": 100
    }
  ]
}
```

`config.json` is intentionally excluded from Git by `.gitignore`. Do not commit session strings or API credentials.

The program reloads `config.json` every 30 minutes. It does not contact an external website for credentials or broadcast configuration.

When two or more accounts are configured, startup performs a cross-account group synchronization:

- Every account is checked for public usernames and exportable invite links.
- Missing groups are joined by the other accounts when Telegram permits it.
- Synchronization repeats every 30 minutes by default.
- New-group membership checks repeat every 30 minutes by default.
- Set `NEW_GROUP_MEMBERSHIP_CHECK_SECONDS=1800` to keep the 30-minute interval explicitly.
- Set `CROSS_ACCOUNT_SYNC_INTERVAL_SECONDS` to change the repeat interval.
- Set `AUTO_JOIN_CROSS_ACCOUNT_GROUPS=false` to disable automatic joining.

Private groups without an accessible exportable invite link cannot be joined automatically.

## Running

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the web service:

```bash
python app.py
```

Run the worker directly:

```bash
python show_writable_groups.py
```

## Endpoints

- `/` - Live dashboard
- `/healthz` - Render health check
- `/json` - Current status JSON

## Render Deployment

- Build command: `pip install -r requirements.txt`
- Start command: `python app.py`
- Set `PYTHONUNBUFFERED=1`
- Make `config.json` available in the deployed service, without committing it to a public repository
