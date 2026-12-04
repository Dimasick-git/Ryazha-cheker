# Ryazha-cheker

GitHub repository monitor. Опрашивает GitHub API по cron'у, отправляет diff (commits / releases / PRs / workflow runs) в Telegram.

## Stack

- `main.py` — single-file monitor (~1100 LOC). GitHub API + Telegram Bot API через `requests`.
- `repo_states_<user>.json` — persistent state (last seen sha по каждому репо). Кешируется между запусками GitHub Actions.
- `.github/workflows/monitor.yml` — cron `*/30 * * * *`, Python 3.11, ubuntu-latest.

## Env

```
G_TOKEN=<github_pat>
G_USERNAME=<owner>
TELEGRAM_BOT_TOKEN=<bot_token>
TELEGRAM_CHAT_ID=<chat_id>
TELEGRAM_TOPIC_ID=<thread_id>     # optional, для супергрупп
SKIP_REPOS=repo1,repo2            # optional, исключения
```

GitHub PAT: scopes `repo` (read), `read:user`. Без `repo` приватные не видны.
Telegram chat_id: `@userinfobot`. Bot token: `@BotFather`.

## Deploy

В репозитории `Settings -> Secrets and variables -> Actions` создать все env как secrets с такими же именами. Workflow стартует автоматически по cron'у каждые 30 минут + по `workflow_dispatch`.

## Run locally

```sh
pip install -r requirements.txt
cp .env.example .env       # заполнить env
python main.py             # один tick
python main.py --dry-run   # без отправки в Telegram
```

## Test

```sh
python -m pytest test_message_formatting.py
python -m pytest test_telegram.py   # требует живые TELEGRAM_* env
```

## Output format

Telegram сообщение собирается из секций:

```
GITHUB MONITOR [username] · 2026-05-25 14:30

repos=3 commits=12 prs=4 issues=7

▸ [repo-name] python · stars=42 · forks=3 · issues=1
  abcd123 fix bug in IPC dispatcher
  by author @ 2026-05-25 14:12
  ├─ Source/ryazha-clk/sysmodule/src/main.cpp (+12/-3)
  ├─ common/include/rclk/ipc.h (+1/-1)
  └─ .github/workflows/build.yml (+8/-0)
  CI: [OK] Build
  RELEASE: v2.4.0 — short title
  PR: #123 title
────────────────────
```

Workflow run теги: `[OK]` / `[FAIL]` / `[RUN]` / `[QUEUE]` / `[WAIT]` / `[CANCEL]` / `[SKIP]` / `[?]`.

## Лицензия

MIT. См. `LICENSE`. Автор: Dimasick-git.

<!--RYAZHENKA-ECOSYSTEM-->

## 🥛 Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**Ryazha-cheker** — часть **Ryazhenka CFW**, раздел «🤝 Утилиты и сообщество».

- Карта связей и все проекты — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
