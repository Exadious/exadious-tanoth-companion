<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Exadious Tanoth Companion</h1>
  <hr width="85%">
  <p>Manage your Tanoth session from a local web dashboard.</p>
  <p>
    <img alt="Runtime Node.js" src="https://img.shields.io/badge/Runtime-Node.js-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Browser Chromium" src="https://img.shields.io/badge/Browser-Chromium-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="#-installation">Installation</a> · <a href="#-configuration">Configuration</a> · <a href="CHANGELOG.md">Changelog</a></p>
  <p><strong>English</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ru.md">Русский</a></p>
</div>

## About the project

Tanoth players can review their character and choose which activities to automate. After signing in once, reopen the dashboard to check daily results and adjust adventure priorities while the session remains valid.

## Features

<p align="left">
  <img width="367" src="docs/features/en/user.svg" alt="Saved session — Reuse a local Chromium login between runs.">&nbsp;&nbsp; <img width="367" src="docs/features/en/screen.svg" alt="Dashboard — Start and stop the bot from your browser."></p>

<p align="left">
  <img width="367" src="docs/features/en/list.svg" alt="Character overview — Inspect equipment, inventory, companions and mounts.">&nbsp;&nbsp; <img width="367" src="docs/features/en/chart.svg" alt="Daily reports — Review activity and character statistics."></p>

<p align="left">
  <img width="367" src="docs/features/en/play.svg" alt="Automation — Configure adventures, PvP and dungeon runs.">&nbsp;&nbsp; <img width="367" src="docs/features/en/globe.svg" alt="Four languages — Use English, German, French or Spanish."></p>

> [!WARNING]
> This is an unofficial community project and is not affiliated with Gameforge or Tanoth. Use it at your own risk and review the applicable game rules and terms of service before using it.

## Activity settings

### Automation

- Select and complete adventures based on gold or experience priority.
- Respect configured difficulty, gold reserve, and bloodstone reserve settings.
- Perform PvP battles against configurable lower-level opponents.
- Complete free dungeon and map battles, with optional protected bloodstone usage.
- Schedule work from the configured duration so it finishes at midnight.
- Detect existing tasks after a restart and wait for them instead of starting duplicate actions.
- Upgrade player attributes or purchase summoning-circle items.
- Equip better items for the player and each companion according to individual attribute priorities.
- Sell selected inventory items based on rarity, value, and protected attributes.
- Donate gold to the guild while preserving a configurable player reserve.
- Purchase gold-only guild upgrades with configurable priorities and daily limits.

### Dashboard and reports

- Display player attributes, resources, ranks, fame, guild, mount, potions, equipment, and inventory.
- Display companion attributes and equipment.
- Show guild members, bonuses, upgrade levels, and recent activity.
- Keep daily bot statistics for the current day across bot and server restarts.
- Show reports for the latest PvP battle, adventure, dungeon battle, and work session.
- Display the active task, remaining duration, and expected completion time.
- Organize bot settings, reports, companions, guild information, statistics, and logs in collapsible sections.

### Discord notifications

- Send a scheduled daily statistics report.
- Report bot starts, stops, expired sessions, connection changes, and critical errors.
- Send adventure, PvP, dungeon, and work results.
- Report inventory, equipment, resource, player, and guild events.
- Support configurable warning thresholds and quiet hours.

### Languages and privacy

The dashboard supports German, English, French, and Spanish. The selected dashboard language also controls the game-client language.

Sensitive information such as browser profiles, session data, webhook URLs, logs, runtime reports, and local configuration remains stored locally and is excluded from Git.

## 📋 Requirements

- Windows 10 or Windows 11
- [Node.js](https://nodejs.org/) 18 or newer (the current LTS version is recommended)
- npm, which is included with Node.js
- A Tanoth account
- An internet connection for installation and gameplay

Verify your installed versions:

```powershell
node --version
npm --version
```

## 📦 Installation

Clone the repository and enter the project directory:

```powershell
git clone https://github.com/Exadious/exadious-tanoth-companion.git
cd exadious-tanoth-companion
```

Install the dependencies and Chromium:

```powershell
npm install
npx playwright install chromium
```

On the first start, the application automatically creates a local `config.json` from `config.example.json`.

## 🔐 First-time login

Before running the bot headlessly, create a browser session once:

```powershell
npm run login
```

1. Sign in to Tanoth in the Chromium window that opens.
2. Open your preferred server and character.
3. Wait until the game client has fully loaded.
4. Return to the terminal and press `Enter`.

The session is stored only on your computer in `.browser-profile/`. Login credentials are not stored in the bot configuration.

## 🚀 Starting the bot

```powershell
npm start
```

Open the dashboard in your browser:

<http://127.0.0.1:3210>

The dashboard lets you start and stop the bot, change its settings, and view player information, daily statistics, companions, equipment, inventory, and reports.

Keep the terminal open while the bot is running. Press `Ctrl+C` in the terminal to stop the server.

## 🧰 Available commands

| Command | Description |
| --- | --- |
| `npm run login` | Opens Chromium for manual login and stores the browser session locally |
| `npm start` | Starts the server, dashboard, and headless browser |
| `npm run check` | Checks the JavaScript files for syntax errors |

## ⚙️ Configuration

Local settings are stored in `config.json`. Most bot settings can also be changed directly from the dashboard.

Important base options:

| Setting | Description |
| --- | --- |
| `serverUrl` | URL of the Tanoth server to use |
| `dashboardHost` | Local address used by the dashboard |
| `dashboardPort` | Dashboard port; defaults to `3210` |
| `autoStart` | Starts the bot automatically when the server starts |
| `uiLocale` | Controls both the dashboard and game-client language |

Automation options include adventure priority, difficulty, gold and bloodstone reserves, attribute or circle upgrades, PvP, dungeon battles, automatic equipment upgrades, and selling inventory items.

## 🌍 Supported languages

- 🇬🇧 English (`en-EN`, default)
- 🇩🇪 German (`de-DE`)
- 🇫🇷 French (`fr-FR`)
- 🇪🇸 Spanish (`es-ES`)

Select the language from the dashboard next to the Start and Stop buttons. The selected UI language also controls the game-client language.

## 🔄 Expired browser session

If the dashboard reports that the browser session has expired:

1. Stop the server with `Ctrl+C`.
2. Run `npm run login` again.
3. Complete the login process, then run `npm start`.

## 🛡️ Privacy and GitHub safety

Personal runtime data is excluded from Git through `.gitignore`:

- `.browser-profile/` — browser session and cookies
- `config.json` and `.env*` — local configuration and environment variables
- `.player-cache.json` — cached player information
- `.daily-stats.json` — local daily statistics
- `.reports.json` — combat and activity reports
- `*.log` — local server and error logs
- `node_modules/` — installed dependencies

Do not force-add or publish these files. New installations should use only `config.example.json` as their configuration template.

You can verify ignored files before committing:

```powershell
git status --short --ignored
```

Sensitive ignored files are shown with the `!!` prefix.

## 🩹 Troubleshooting

### The dashboard is unavailable

- Make sure `npm start` is still running.
- Check whether another application is already using port `3210`.
- Open the port configured in your local `config.json`.

### Chromium does not start

Install or repair the bundled browser:

```powershell
npx playwright install chromium
```

### Player data remains empty

- Refresh the browser session with `npm run login`.
- Make sure the character has fully loaded before saving the session.
- Restart the server afterward.

## 📜 License

No license has been granted yet. Unless a license file is added, all rights remain with the copyright holder.

## Contributors

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
