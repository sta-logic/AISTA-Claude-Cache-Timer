# AISTA Claude Cache Timer

**Real-time prompt cache countdown band for Claude Code. Shows remaining cache lifetime, cached tokens, and cold-start cost multiplier in a single line above the prompt box.**

[Türkçe](./README.md) · **English**

![License: MIT](https://img.shields.io/badge/license-MIT-5db8a6)
![Version](https://img.shields.io/badge/version-0.1.0-cc785c)
![Platform: Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-e8a55a)
![TypeScript](https://img.shields.io/badge/TypeScript-TSX-141413)

![AISTA Claude Cache Timer preview](./docs/screenshot.png)

> **Display-only by default.** Showing or hiding the band never touches the cache. It only refreshes the cache when you explicitly press **♻ Sıcak tut** or run `/onbellek sicak`.
>
> *Note: The in-app interface labels and slash commands of this plugin are in Turkish.*

Once the prompt cache expires in Claude Code, your next message pays to rewrite the entire context from scratch (roughly 13x - 20x the cost of a cache read). **AISTA Claude Cache Timer** (`onbellek-sayaci`) lets you see that coming in real time right above the prompt box.

## Features

- **🔥 Warm state:** 12-cell countdown bar, remaining time (`mm:ss`), cache lifetime (`5m` / `1h`), and cached token count.
- **⏳ Expiry warning:** Turns amber and triggers a toast notification in the last 5 minutes (1h cache) or last 1 minute (5m cache).
- **❄️ Cold state:** Displays how many tokens the next message will rewrite and the rough cost multiplier.
- **Early expiry detection:** Reports early invalidation causes (model switch, `/compact`) and resets cleanly on `/clear`.
- **Automatic TTL learning:** Learns whether your session uses a 5-minute or 1-hour cache lifetime automatically.
- **♻ Keep warm button:** Refreshes the cache on demand for roughly `0.1x` base input cost.
- **Expandable details:** Toggle `▾` to inspect last request read/write split, session cached tokens, and cold-start count.

## Installation

### In a Claude Code terminal session
```text
/plugin install onbellek-sayaci --marketplace sta-logic/AISTA-Claude-Cache-Timer
```

### From a shell (CLI)
```bash
claude plugin install onbellek-sayaci --marketplace sta-logic/AISTA-Claude-Cache-Timer
```

### In Claude Code Desktop
Click **`+`** next to the prompt box > **Plugins** > **Add marketplace** (`sta-logic/AISTA-Claude-Cache-Timer`) > **Add plugin**.

## Commands

| Command | Action |
| :--- | :--- |
| `/onbellek` | Show current cache status, TTL mode, and session stats |
| `/onbellek 5m` | Manually set cache TTL to 5 minutes |
| `/onbellek 1h` | Manually set cache TTL to 1 hour |
| `/onbellek auto` | Switch back to automatic TTL detection |
| `/onbellek gizle` | Hide the band above the prompt box |
| `/onbellek goster` | Show the band again |
| `/onbellek sicak` | Refresh the cache immediately (~0.1x read cost) |

## License

Distributed under the [MIT License](./LICENSE). Copyright (c) 2026 Stalogic.

## Contact

- Web: [stalogic.net](https://stalogic.net)
- Email: [contact@stalogic.net](mailto:contact@stalogic.net)
