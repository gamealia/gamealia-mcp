# Gamealia MCP server

[![gamealia/gamealia-mcp MCP server](https://glama.ai/mcp/servers/gamealia/gamealia-mcp/badges/score.svg)](https://glama.ai/mcp/servers/gamealia/gamealia-mcp)

Publish your web game on [Gamealia](https://gamealia.app) from your AI coding assistant, and keep
**50% of the ad revenue** (100% from the players you bring), with **no exclusivity**.

Tell Claude Code, Cursor, Codex, VS Code, Gemini CLI, Windsurf, Cline, Zed or Claude Desktop:

> Publish this game on Gamealia. It's in ./my-game.

The server analyzes the project, integrates the Gamealia SDK (or swaps Poki / CrazyGames calls
through the compatibility layers), builds it, tests it in a real browser on desktop and mobile,
writes the listing and the cover, uploads the build and submits it for review **after you
confirm**. You approve one sign-in in your browser. A person reviews every version before it goes
live.

Works with any engine that exports to the web: plain HTML5 and JavaScript, Unity WebGL, Godot 4
and 3.5, Phaser (plugin), Defold, GDevelop and Cocos Creator, Construct 3 and GameMaker (beta),
and PlayCanvas, Babylon.js, Wonderland Engine, PixiJS or three.js through the script tag.

## What your game gets on Gamealia

- **Coming from Poki or CrazyGames:** their SDK calls and engine plugins keep working through
  drop-in compatibility layers (CrazyGames v2 callbacks and error codes, Poki AUDS and Netlib
  included), your backend keeps its calls (token verification, CrazyGames-style score API), and the
  server migrates the project for you.
- **Quality:** an autotest of about 50 checks on desktop and mobile, each with the exact fix, a
  QR code to try the preview on your phone, and an optional player test (a capped sample of players
  first, then the full launch with a fit report against the portal median), plus pre-release
  recordings and repeatable player fit tests of unreleased versions.
- **Insights:** funnel, 7-90 day ranges, traffic origin, load vs play crashes, custom events,
  D1/D7 audience, completion %, playtime, load times, device/version/country splits and category
  benchmarks. Player feedback with screenshots, recapped weekly by e-mail, and
  opt-in playtest recordings (game screen, input timeline and console).
- **Store page:** cover A/B experiments, preview videos and a portrait cover, the listing in 32 languages, brand assets
  and "Play on Gamealia" badges.
- **Social:** leaderboards (weekly seasons, trophies, server API, suspicious score flagging), friends, parties, "Play with
  friends", invite links, rooms and multiplayer with peer-to-peer signaling, game chat.
- **Player data:** cloud save with a localStorage and IndexedDB mirror, shared player content, player
  accounts with tokens your server verifies (optional per-game signing keys).
- **Ads:** midgame and rewarded ads, ad-block detection and in-game banners on menu screens (all of
  them show once ads are live on Gamealia).
- **Offline play** in the installed app for the games players played.
- **Purchases** through your own payment provider, and **game jam** pages.

Everything, engine by engine: [gamealia.app/docs/features](https://gamealia.app/docs/features).
No local setup? Publishing also works from a remote server at `https://mcp.gamealia.app/mcp`.

## Install

Node.js 22 or newer.

```sh
# Claude Code
claude mcp add gamealia -- npx -y gamealia-mcp
```

Any other MCP client (stdio):

```json
{
  "mcpServers": {
    "gamealia": { "command": "npx", "args": ["-y", "gamealia-mcp"] }
  }
}
```

The local autotest, preview and cover tools also use `playwright-core` with a headless Chromium
(`npx playwright-core install chromium`).

Ready-made skills and configs for each assistant:
[gamealia.app/developers](https://gamealia.app/developers#mcp).

## Tools

| Tool | What it does |
|---|---|
| `gamealia_analyze_project` | Detects the engine, the build and what the game needs |
| `gamealia_integrate_sdk` | Adds the SDK and lifecycle calls, or migrates Poki / CrazyGames calls |
| `gamealia_run_autotest` | Runs the game in a headless browser, desktop and mobile, with screenshots |
| `gamealia_create_game` | Creates the game page: title, description, controls, cover, translations |
| `gamealia_upload_version` | Uploads the build and submits it for review |
| `gamealia_get_status` | Review state and live version |
| `gamealia_get_earnings` | Estimated and confirmed earnings |
| `gamealia_playtest` | Plays the game in a browser and reports what it sees |

Full reference: [Publish with AI](https://gamealia.app/docs/publishing-with-ai).

## Store listings (Android, iOS, Steam, consoles, VR and more)

A game that lives in other stores (Google Play, the App Store, Steam, the Epic Games Store, GOG,
itch.io, the Microsoft Store, PlayStation, Xbox, Nintendo eShop, Meta Quest and other known stores)
can get a free showcase page on Gamealia with links to those stores: `gamealia_create_game` with
`kind: "store"` and `storeLinks` keyed by store id (`{ android, ios, steam, epic, ... }`). No build, no
upload, no autotest and no revenue share; every change is reviewed by a person. The accepted stores and
link formats are in the `store-listings` docs page. If the game also has a web version or demo, publish
it as a web game too.

## The deal for developers

- 50% of your game's ad revenue; launch partners (first game live by December 31, 2026) get 70%
  on all their games until June 30, 2027, then 60%.
- 100% of the ads seen by players who arrive through your own link.
- Once ads are live, payouts are planned monthly once your confirmed balance reaches USD 50, by PayPal,
  Payoneer, Wise or international bank transfer.
- To be fully transparent: ads aren't live yet (we're in the approval process to show them), so
  there are no earnings and no payouts so far.
- No exclusivity: keep your game on Poki, CrazyGames, itch.io or your own site.
- In-game purchases through your own payment provider are 100% yours for now; Gamealia's own
  purchases (80% for you) are coming soon.

More: [gamealia.app/developers](https://gamealia.app/developers) ·
[Revenue and payouts](https://gamealia.app/docs/revenue-and-payouts) ·
[Migrate from Poki](https://gamealia.app/docs/migrate-from-poki) ·
[Migrate from CrazyGames](https://gamealia.app/docs/migrate-from-crazygames) ·
[All features](https://gamealia.app/docs/features)

## Contact

hello@gamealia.app

## Error reports

When a tool fails, the server sends an anonymous report so we can fix it: the tool's name, the error
message with file paths, emails, keys and other sites' addresses removed, the server version and the
OS. Never your account, code, files or conversation. Turn it off with `GAMEALIA_TELEMETRY=0` (or
`DO_NOT_TRACK=1`). Details: [privacy policy](https://gamealia.app/privacy).
