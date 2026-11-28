### Nikita Pugach

Python / .NET / JavaScript developer. I build tools that make agents useful on a
real desktop instead of a chat window, and I measure what I ship.

### What I'm building

**[SneakerCheckPriceBot](https://github.com/Nikita-Pugach/SneakerCheckPriceBot)** —
a Telegram bot that compares sneaker prices across three Belarusian stores
(bunt.by, sneakers.by and the Kufar marketplace) and follows sneaker news.

<img src="https://raw.githubusercontent.com/Nikita-Pugach/SneakerCheckPriceBot/master/docs/screenshots/results.png" width="420" alt="Search results with a price summary and filters">

- guided search by brand, model and size, or just typing `nike air max 42`
- price cap and new/used filters, "show more" pagination, a ten minute cache
- every search is stored in SQLite and can be replayed, with a price delta
  against the previous run of the same query
- sneaker-only news from several RSS feeds, with a keyword filter so film and
  TV stories never reach the users
- Python 3.12, aiogram 3, aiohttp, BeautifulSoup, Docker, 150 tests

**[som-window-mcp](https://github.com/Nikita-Pugach/som-window-mcp)** — a
read-only MCP server that gives AI agents eyes for Windows desktop UI: the
accessibility tree for structure, `PrintWindow` for pixels, and numbered
Set-of-Mark badges so a model answers "click 7" instead of guessing
coordinates. Five tools, 33 tests, on [PyPI](https://pypi.org/project/som-window-mcp/)
and [Glama](https://glama.ai/mcp/servers/Nikita-Pugach/som-window-mcp).

### Projects

| Project | What it is |
|---|---|
| **[SneakerCheckPriceBot](https://github.com/Nikita-Pugach/SneakerCheckPriceBot)** | Telegram bot: price comparison across three stores, filters, search history, sneaker news. Python, async, SQLite, Docker. |
| **[som-window-mcp](https://github.com/Nikita-Pugach/som-window-mcp)** | Read-only MCP server for Windows UI. Five tools, 33 tests, on PyPI. |
| **[TravelGuide](https://github.com/Nikita-Pugach/TravelGuide)** | Travel booking app. ASP.NET Core (.NET 9), roles, admin panel, tests, desktop installer. [Static demo](https://github.com/Nikita-Pugach/travelguide-static). |
| **[EJ gradebook](https://github.com/Goldie228/multitenant-gradebook)** | Multi-tenant gradebook platform. 76 of 281 commits, backend and frontend. |

**Stack:** Python · C# / .NET · JavaScript · PostgreSQL · Docker
