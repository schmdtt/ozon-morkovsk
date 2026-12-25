![Ozon Morkovsk](banner.png)

[Русский](../README.md) · **English**

A Telegram bot for Ozon’s Morkovsk game. It completes page visits, collects the daily reward and opens the free basket once a day.

Check each account’s carrot earnings for the day, week or month. The bot also sends reminders 24 hours, 6 hours and 1 hour before lottery ticket sales close.

Open **Мои аккаунты** (My accounts) to see the balance, ticket count and last update for each account.

**Cart tasks** are optional per account. Enabling them adds real products to your Ozon cart.

## Run locally

Requires Linux, Python 3.12+, Xvfb and [fingerprint-chromium](https://github.com/adryfish/fingerprint-chromium).

```bash
git clone https://github.com/schmdtt/ozon-morkovsk.git
cd ozon-morkovsk
python3 -m venv venv
venv/bin/pip install -r requirements.txt
venv/bin/playwright install-deps chromium
cp .env.example .env
```

Set `BOT_TOKEN` to your Telegram bot token, `OWNER_ID` to the owner’s numeric Telegram ID and `FP_CHROMIUM` to the browser executable path in `.env`. The [sample configuration](../.env.example) lists the optional settings.

```bash
Xvfb :99 -screen 0 1320x900x24 -nolisten tcp &
export DISPLAY=:99
set -a; . ./.env; set +a
venv/bin/python -m morkovsk
```

Send `/start` to your own bot. The owner manages access. Each account requires a separate proxy. Restrict access to `.env` and the data directory, which defaults to `data/` unless you set `DATA_DIR`.

## Code

[Scheduling and reminders](../morkovsk/farming.py) · [Bot interface](../morkovsk/bot/ui.py) · [Database](../morkovsk/storage.py) · [Utilities](../tools/)

This project is independent of Ozon. Automation may violate Ozon’s rules. Compatibility with the current game has not been verified.

[MIT license](../LICENSE)

<details>
<summary>Run with systemd</summary>

Example for `/opt/ozon-morkovsk` and a dedicated `ozon-morkovsk` user. Xvfb must already be running on display `:99`.

```ini
[Unit]
Description=Ozon Morkovsk
After=network-online.target

[Service]
User=ozon-morkovsk
WorkingDirectory=/opt/ozon-morkovsk
EnvironmentFile=/opt/ozon-morkovsk/.env
Environment=DISPLAY=:99
ExecStart=/opt/ozon-morkovsk/venv/bin/python -m morkovsk
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

</details>
