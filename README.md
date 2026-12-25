![Ozon Morkovsk](docs/banner.png)

**Русский** · [English](docs/en.md)

Бот для игры «Морковск» на Ozon. Выполняет задания на посещение разделов, забирает ежедневный бонус и раз в день открывает бесплатное лукошко.

В Telegram можно посмотреть, сколько морковок заработал каждый аккаунт за день, неделю или месяц. Перед закрытием продажи лотерейных билетов бот присылает напоминания за 24 часа, 6 часов и час.

В разделе **Мои аккаунты** видны баланс, количество билетов и время последнего обновления.

**Задания с корзиной** включаются отдельно для каждого аккаунта. При выполнении бот добавляет реальный товар в корзину Ozon.

## Запуск

Для Linux с Python 3.12+, Xvfb и [fingerprint-chromium](https://github.com/adryfish/fingerprint-chromium).

```bash
git clone https://github.com/schmdtt/ozon-morkovsk.git
cd ozon-morkovsk
python3 -m venv venv
venv/bin/pip install -r requirements.txt
venv/bin/playwright install-deps chromium
cp .env.example .env
```

В `.env` укажите токен Telegram-бота в `BOT_TOKEN`, числовой Telegram ID владельца в `OWNER_ID` и путь к исполняемому файлу браузера в `FP_CHROMIUM`. Остальные параметры есть в [примере настроек](./.env.example).

```bash
Xvfb :99 -screen 0 1320x900x24 -nolisten tcp &
export DISPLAY=:99
set -a; . ./.env; set +a
venv/bin/python -m morkovsk
```

Откройте `/start` в своём боте. Владелец управляет доступом. Для каждого аккаунта нужен отдельный прокси. Данные хранятся в `data/` или в каталоге из `DATA_DIR`. Ограничьте доступ к этой папке и файлу `.env`.

## Код

[Расписание и напоминания](./morkovsk/farming.py) · [Интерфейс бота](./morkovsk/bot/ui.py) · [База данных](./morkovsk/storage.py) · [Служебные команды](./tools/)

Неофициальный проект. Автоматизация может нарушать правила Ozon. Совместимость с текущей версией игры не проверена.

[Лицензия MIT](./LICENSE)

<details>
<summary>Запуск через systemd</summary>

Пример для каталога `/opt/ozon-morkovsk` и отдельного пользователя `ozon-morkovsk`. Xvfb должен быть запущен на дисплее `:99`.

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
