---
name: "gamealia-sdk"
description: "Reference for the Gamealia web games SDK (window.Gamealia): init, the portal language (locale, localeChange), loadingStop, gameplayStart/gameplayStop, happyTime, midgame and rewarded ads, in-game banners, players and tokens, cloud saves, multiplayer rooms, Unity/Godot plugins and the CrazyGames/Poki shims. Use when writing, reviewing or debugging game code that calls Gamealia.* or when integrating the Gamealia SDK by hand."
---

# Gamealia SDK (`window.Gamealia`)

Load the SDK in `index.html`, before the game scripts (`gamealia_integrate_sdk` does it):

```html
<script src="https://gamealia.app/sdk/v1.js"></script>
```

Every call is safe outside the portal: locally it runs a mock (mock ads, a fake user, saves in
localStorage). The full reference is the MCP resource `gamealia://docs/en-sdk-reference` (or
`gamealia_docs_search {query}`). What the platform offers beyond the SDK calls (engines, migration
from other portals, autotest, Insights, feedback, cover A/B, remote config and A/B tests, leaderboards, achievements, friends and parties, cloud
save, jams): `gamealia://docs/en-features`.

## Lifecycle (required)

```js
const { locale, user, device } = await Gamealia.init(); // first SDK call, at startup
Gamealia.game.loadingStart();
// ... load assets ...
Gamealia.game.loadingStop();   // REQUIRED when the game is ready: the autotest fails without it
Gamealia.game.gameplayStart(); // required: real play starts (after the first input, level start, unpause)
Gamealia.game.gameplayStop();  // required: play stops (game over, pause menu, level end)
Gamealia.game.happyTime();     // a big moment (win, record); optional intensity 0..1
```

Optional: `Gamealia.game.loadingProgress(percent)` (0..100 while loading), `Gamealia.game.movePill({ topPercent, topPx })`
(moves the portal's exit-fullscreen button off your UI), `await Gamealia.openExternalLink(url)` (opens an http(s) link in a new
tab; never `window.open`). `init().offline` is `true` in the installed app's offline copy (guest, no ads, no online features).

Daily rewards, streaks and timed events: `const now = await Gamealia.serverTime()` (ms, the server's clock, cached
offset; never trust `Date.now()` for them: players move the device clock). "More from this developer":
`await Gamealia.game.getOtherGames()` lists the developer's other live games (`{ slug, title, coverUrl, thumbUrl, url }`,
title in the player's language; `[]` off Gamealia, two samples in local runs) and `Gamealia.game.openGame(slug)` opens
one on the portal from a button press (never `openExternalLink(url)` for them).

`init()` resolves with `{ environment, locale, gameId, user, joinRoom, joinKey, device, deviceClass, country, app, os, browser }`:
`deviceClass` is `"mobile" | "tablet" | "desktop"`, `country` an ISO 3166-1 alpha-2 code from the connection
(coarse, `null` when unknown; only for country rules, never to identify a player), `app` `"web" | "pwa"`,
`os` / `browser` `{ name, version }` (coarse family and major version only, e.g. `{ name: "Safari", version: "17" }`).

Optional: call `Gamealia.game.setProgress(n * 100 / N)` when the player advances (level n of N; 0..100,
shown on the player's "continue playing" row), and `Gamealia.game.setContext({ level, mode, build })` with
up to 10 string/number/bool values for crash reports and player feedback (never player names or e-mails).
Uncaught script errors are reported automatically (Insights: crash rates while loading and while playing);
call `Gamealia.game.reportError(message)` for errors the game catches itself.
Custom events for the developer's Insights: `Gamealia.game.track(category, what, action?)` (each name 1-32 of
`[a-z0-9_-]`, counted per day, never per player); purchases through the game's own provider:
`Gamealia.analytics.trackOrder({ provider, sku, amount, currency, status })` (status `new|done|canceled`, only `done` or no status counts as a purchase; self-reported, shown only to the developer).
Standard progression calls (level funnel, tutorial and offer rates in Insights; a jam can require the level and tutorial
ones, "investor metrics"): `Gamealia.game.levelStart(id)` when a level starts and `Gamealia.game.levelEnd(id, "complete" | "fail" | "quit", { score? })`
when it ends (id: a number or 1-32 of `[a-z0-9_.:-]`; endless games: `levelStart("run")` / `levelEnd("run", "fail")` per attempt); pass the run's score in `{ score }` when the game has one: after `gameplayStop` the portal offers the player a "Challenge a friend" share with that score, nothing else to code);
`Gamealia.game.tutorialStart()` / `Gamealia.game.tutorialEnd({ skipped? })` around the tutorial (no tutorial: set `noTutorial: true`
in the listing); `Gamealia.game.offer("rewarded" | "purchase", "shown" | "accepted" | "declined", { placement?, sku?, price?, currency? })`
for monetization intent (no money counted). Add the level and tutorial calls to every game: they cost nothing and they are required
when the game joins a jam that asks for investor metrics (the autotest then fails without `levelStart` and `submit_for_review` answers
`investor-metrics-required`). Unity `Gamealia.Game.LevelStart/LevelEnd/TutorialStart/TutorialEnd/Offer`, Godot `level_start`,
`level_end`, `tutorial_start`, `tutorial_end`, `offer`.
Screenshots for player feedback (only when the player opts in) are automatic from the largest canvas; a game
without a canvas, or one that wants to pick its image, calls `Gamealia.game.onCapture(() => canvas | dataUrl | null)`.

### Language (required: autotest check `locale`)

`locale` is the language the player chose on the portal (one of 32 codes: en, es, pt-BR, ja, ar...),
not the browser's. The game **must** show its UI in it, falling back to the closest language it has
(pt-BR -> pt -> en), and follow `localeChange` when the player switches language mid-game (no
reload). Supporting all 32 languages is recommended, not required; ignoring the locale fails the
autotest (reading it but not following `localeChange` warns).

```js
const LANGS = ["en", "es", "pt"]; // the languages the game has
const pickLang = (code) =>
  [code, code.split("-")[0]].find((c) => LANGS.includes(c)) ?? "en"; // pt-BR -> pt -> en
function setLanguage(lang) {
  document.documentElement.lang = lang;
  document.documentElement.dir = ["ar", "he"].includes(lang) ? "rtl" : "ltr";
  // ...swap the game's strings
}
const { locale } = await Gamealia.init();
setLanguage(pickLang(locale));
Gamealia.on("localeChange", (c) => setLanguage(pickLang(c)));
```

`Gamealia.peekInit().locale` gives the same code once init finished. With the CrazyGames/Poki shims,
`SDK.user.systemInfo.locale` / `getSystemInfo()` or `PokiSDK.getLanguage()` count too (a portal
language change reloads the game). If the game has its own language menu or hard-coded strings,
wire both up (default to the portal's language; the player's own in-game choice can still override
it).

## Ads

```js
Gamealia.onAdStart(() => { pause(); muteAudio(); });
Gamealia.onAdEnd(() => { resume(); unmuteAudio(); });
await Gamealia.ad.requestMidgame();               // at natural breaks: game over, between levels
const { rewarded } = await Gamealia.ad.requestRewarded();
if (rewarded) giveExtraLife();                     // reward only when rewarded is true
```

Both resolve `{ shown, rewarded, reason? }` and never reject. When no ad showed, `reason` says why: `"cap"`,
`"noFill"`, `"adblock"`, `"off"`, `"inPlay"` (midgame during play), `"busy"`; just continue the game. A rewarded
ad that showed restarts the midgame interval. `await Gamealia.ad.hasAdblock()` is `true` when the browser
blocks ads (`false` if unknown): at most hide a rewarded button; never block or nag the player. Never show
ads from other networks.

Optional in-game banners: `await Gamealia.ad.requestBanner({ id, size: "320x50" })` (container `#<id>`, or
`anchor` + `position` fractions for engines without DOM), only on menu / level-end / game-over screens, cleared
with `Gamealia.ad.clearBanner(id)` before `gameplayStart()`. They show once ads are live on Gamealia: until then
the result is `{ ok: false, reason: "not-live" }`, so keep the screen fine without one (see the ads doc).

Mock state params for local tests (no effect on the portal): `?gamealia_user=guest` / `cancel`
(`requestLogin()` resolves `null`), `?gamealia_token=expired` (`getToken()` returns an expired unsigned token
the game's server must reject), `?gamealia_mute=1` (`mute` right after init), `?gamealia_adblock=1`
(`hasAdblock()` true, ads `reason: "adblock"`), `?gamealia_instant=1` (`instantMultiplayer` true),
`?gamealia_chat=off` (`chatOff` true, `chat.join` reason "off"), `?gamealia_consent=no` (`requestLinkConsent()`
false); the page's `?gd<Name>=` params arrive as `init().joinParams`.

## Players

- `await Gamealia.user.get()`: `{ id, username, avatarUrl }` or `null` for a guest.
- `await Gamealia.user.getToken()`: a signed token for the game's own backend to verify, or `null` (ES256, 5 min; JWKS URL, `iss`, `aud` and `kid` are on the game's dashboard page, "Player tokens"). A backend that prefers not to check signatures sends it to `GET https://api.gamealia.app/v1/auth/verify-token?game_id=<game id>` (`Authorization: Bearer <token>`); the token also carries CrazyGames' claim names (`userId`, `profilePictureUrl`).
- `await Gamealia.user.requestLogin()`: shows the portal sign-in. Never build a login of your own (linking an existing account on your servers with a one-time code is allowed: see the user-accounts doc).
- `await Gamealia.user.requestLinkConsent()`: before linking the player's Gamealia account to an account on the game's own servers, ask it (portal dialog; guests sign in first): `true` = allowed, `false` = not now. The server sees the per-game player id and username, never the e-mail.
- `Gamealia.user.onChange(cb)`. Guests must always be able to play.
- No backend of your own? A hosted game backend such as IndieStack (https://indiestackapp.com: player accounts, scores, leaderboards) is an option: guests must still play and the game shows no sign-in form of its own, so use an anonymous IndieStack account (`isGuest: true`) in the background, and declare its API host in `backendHosts` (guide: https://gamealia.app/docs/indiestack). Leaderboards alone need no backend (`Gamealia.leaderboard`, below).

## Saves

- `await Gamealia.data.get(key)` / `await Gamealia.data.set(key, value)` (JSON, 1 MB total; resolves
  `false` when over).
- `await Gamealia.data.load()`: `{ ok: true, data }` or `{ ok: false, error }`. On `ok: false` do not
  start a new save over the old one.
- `getAll()`, `remove(key)`, `clear()`. Synced to the account when signed in.

## Multiplayer rooms

The game's own server hosts the rooms and decides who enters; Gamealia adds friends, presence,
invites, room lists, Join and the key prompt. Build any subset and declare it in the listing:
`multiplayer: { min, max, features }`, features from `invites`, `publicRooms`, `friendsRooms`,
`lockedRooms`, `lateJoin` (omitted = invites + publicRooms; locked/lateJoin need a rooms feature).

- Join code, every multiplayer game: `const { joinRoom } = await Gamealia.init()` (=
  `room.getJoinCode()`) and `Gamealia.on("roomJoin", (code, { key }) => connect(code, key))`.
- Invites: `Gamealia.room.showInvite(code)` (sheet with the player's online friends) or
  `await Gamealia.room.inviteLink(code, { level: "3" })` (optional params, up to 2,000 characters
  in all, travel as `gd<Name>`; the joined game reads them in `init().joinParams`). Friends can also invite from Gamealia once
  the game reports a room. The invited friend gets `code` unchanged.
- "Play with friends": when `init().instantMultiplayer` is true, create a room right away and call
  `room.showInvite(code)` (skip the menus).
- Rooms: `Gamealia.room.publish({ code, name, players, max, inProgress, visibility, locked, lateJoin })`,
  again on every change (heartbeat every 15 s). `visibility: "public"` lists it for everyone,
  `"friends"` only for the host's friends (needs a signed-in host). Full and started rooms stay
  published; `Gamealia.room.unpublish()` only when the room closes.
- Locked rooms (`locked: true`): never publish the key. The portal asks the joining player for it and
  hands it to the game only: `Gamealia.room.getJoinKey()` / `key` in `roomJoin`. The server checks it
  (constant-time compare); on a wrong key call `Gamealia.room.joinFailed("wrong-key")` and the portal
  asks again. Also `"full"`, `"in-progress"`, `"closed"`.
- Room pass: `await Gamealia.room.getJoinPass(code)` = JWT signed by Gamealia (ES256, JWKS
  `https://api.gamealia.app/.well-known/jwks.json` or, with a per-game key, `https://api.gamealia.app/v1/games/<game id>/jwks.json`, `iss` `https://api.gamealia.app`, `aud` = game id,
  `typ` `"gamealia-room-pass"`, `room`, `sub`, `why` host|friend|invite, `host`, `by`, 120 s, `jti`) or
  null. Friends-only rooms: the server must require a pass (`why: "friend"` with `host` = the room's
  creator from `user.getToken()`, or `why: "invite"` with `by` in the room). Invited players may skip
  the key. Reject unsigned mock passes (`mock.` prefix).
- `Gamealia.presence.setStatus(text)`.
- Friends (signed-in players; ids are per game, like `user.get().id`): `await Gamealia.friends.list()` ->
  `{ ok, friends: [{ id, username, avatarUrl, online, playingThisGame, room: { code, name, players, max, locked } | null }] }`
  (guests: empty list; mock: two fake friends). `await Gamealia.friends.invite(friend.id, code)` ->
  `{ ok, delivered: "app" | "pushed" | false }` (one per friend every 30 s). `Gamealia.friends.onChange(() => list())`
  (at most every 5 s). `Gamealia.room.onJoin((code, { key }) => connect(code, key))` = `on("roomJoin")`.
- Parties (portal groups of up to 8 friends; the leader picks the game): nothing new to build. The leader's game
  creates a room and publishes it (`visibility: "friends"`); every other member arrives through `joinRoom` /
  `roomJoin`, as with an invite. Optional: `await Gamealia.party.get()` -> `{ id, isLeader, members: [{ id, username,
  avatarUrl, isLeader }], size, roomCode } | null` and `Gamealia.party.onChange(cb)` for a lobby. Mock party: see "Testing
  with the mock" in the multiplayer docs.
- Declare the game's own servers in the listing's `backendHosts`.
- Test joins locally with two tabs: see "Testing with the mock" in `gamealia://docs/en-multiplayer`.
- The autotest `multiplayer` check (warning) says what is missing, with the exact call.

## Leaderboards

Optional: weekly leaderboards (plus all time) with global / country / friends ranks and trophies, shown on the game page.
The developer creates the boards in the dashboard (Leaderboards: up to 5, id `^[a-z0-9-]{1,32}$`, metric, sort, best or
sum, min/max, cooldown). Only signed-in players have scores.
- `await Gamealia.leaderboard.submit("main", score)` -> `{ ok, best?, rank?, reason? }`; reason "signin" (guest: show
  "Sign in to save your score" and call `Gamealia.user.requestLogin()`), "cooldown", "range", "unknown-board",
  "server-only" or "unavailable". Never rejects.
- `await Gamealia.leaderboard.get("main", { scope: "global" | "country" | "friends", season: "current" | "all", limit: 1..50, around })`
  -> `{ ok, entries: [{ rank, id, username, avatarUrl, value, isMe }], me, total, reason? }`.
- `Gamealia.leaderboard.show("main")` opens the portal's leaderboard sheet over the game (`pause`, then `resume`).
- Mock (localhost, `?gamealia_debug=1`): an in-memory board with fake players; sign in first with `user.requestLogin()`.
- Authoritative scores from the developer's server: see `gamealia://docs/en-leaderboards`.

## Achievements

Optional, only when the developer wants them: up to 100 per game, shown on the game page with the share of players who
unlocked each, a toast over the game, and the player's account. Create them with `gamealia_achievements {game, set:
[{key, name, description, points, target?, hidden?, serverOnly?}]}` (English texts; the other 31 languages are
machine-translated) or in the dashboard (Achievements; icons there or with `iconPath`). Guests can unlock too (kept on
their device, moved into their account on sign-in), so never ask them to sign in first.
- `await Gamealia.achievements.unlock("first-win")` -> `{ ok, unlocked, achievement?, reason? }`; `unlocked` is true only
  the first time; reason "unknown-achievement", "server-only", "cooldown" (60 calls/min) or "unavailable". Never rejects.
- `await Gamealia.achievements.progress("coins_100", totalCoins)` for incremental ones: the progress so far (not an
  increment); it unlocks at the target set in the dashboard. Call it at sensible moments, not every frame.
- `await Gamealia.achievements.list()` -> `{ ok, achievements: [{ key, name, description, iconUrl, points, hidden, target,
  unlocked, unlockedAt, progress, percent }] }` for the game's own achievements screen.
- `Gamealia.achievements.onUnlock((a) => ...)`: the game's own celebration (the portal already shows a toast).
- Mock: every key exists. Unity: `Gamealia.Achievements.Unlock/Progress/List`, event `Achievements.OnUnlock`. Godot:
  `achievement_unlock`, `achievement_progress`, `achievements_list`, signal `achievement_unlocked`.
- Achievements that must not be faked: `serverOnly` plus the server API, see `gamealia://docs/en-achievements`.

## Remote config and A/B tests

Optional, only when the developer wants to tune values without a new version (difficulty, prices in game coins, lives,
a seasonal theme). Values are public: never secrets. Set them with `gamealia_remote_config {game, set: [{key, type
string|number|bool|json, value, rules?}]}` or in the dashboard (Remote config); rules target countries, devices
(mobile, tablet, desktop), portal locales and new or returning players.
- In the game, after `await Gamealia.init()`: `const speed = Gamealia.config.get("speed", 1)`. Synchronous; the fallback
  is used when the key is missing, holds another type, or there is no remote config (older portal, autotest), so the
  game must work with the fallbacks alone. Always pass a fallback of the right type.
- `Gamealia.config.getAll()`; `Gamealia.config.onChange((values) => ...)` only if the game can apply new values live.
- A/B tests: `gamealia_remote_config {game, start: {name, variants: [{name: "A", weight: 50}, {name: "B", weight: 50,
  values: {speed: 1.5}}]}}` (first variant = control, no values; 2 running at most); results with `{game, results:
  experimentId}`; the developer picks the winner (`apply`). The variant's values come through `config.get`;
  `Gamealia.config.variant(experimentId)` only when the code must know the variant.
- Local test: `?gamealia_config=<URL-encoded JSON>` and `?gamealia_variant=<experimentId>:<name>`. Unity:
  `Gamealia.Config.GetNumber/GetString/GetBool/GetJson/Variant`, event `Config.OnChange`. Godot: `config_get`,
  `config_get_all`, `config_variant`, signal `config_changed`. Docs: `gamealia://docs/en-remote-config`.

## Community: comments, followers, devlogs

No game code: players comment on the game page and follow the game or the developer. The developer replies (marked
"Developer"), pins, hides or turns comments off on the game's Community page in the dashboard, or with
`gamealia_devlogs {game, settings: {commentsOff}}`. Devlogs are posts in the "Updates" section of the game page with an
RSS feed; followers get a notification. Post one only when the developer asks: `gamealia_devlogs {game, post: {title,
body (Markdown), imagePath?}}` (no game = studio post on their developer page); show them the text first. Published at
once when the account already has an approved game (else after a quick review; images always after a review). After an
approved update, offer `settings: {releaseNotesDevlog: true}` so the release notes become a devlog automatically.
`comments: true` lists the latest comments to summarize what players say. See `gamealia://docs/en-community`.

## Game chat

Optional: a game's text chat can go through `Gamealia.chat` instead of its own server: every message is tied to a
Gamealia account (the username is shown), and Gamealia filters it (links, e-mails, @handles and phone
numbers refused, insults masked), rate-limits it (1 per 1.5 s, 20 per minute) and moderates it
(reports, blocks, 24 h mutes). Channels per game: `"global"` and `"room:<code>"`.

- `await Gamealia.chat.join(channel)` → `{ ok, messages (last 50, 7 days), canSend, reason? }`;
  `reason: "signin"` for guests (they read; show "Sign in to chat" and call `user.requestLogin()`),
  `"muted"`, `"unavailable"`; `{ ok: false, reason: "off" }` when the player turned game chat off (`init().chatOff`):
  hide the chat UI. `chat.leave(channel)`.
- `await Gamealia.chat.send(channel, { text })` (max `chat.MAX_CHARS` = 200) or `{ sticker: "gg" }`
  (your own id `^[a-z0-9_-]{1,24}$`, the game translates it: quick phrases) → `{ ok, message }` or
  `{ ok: false, error }` (`signin`, `rate`, `muted`, `blocked-content`, `too-long`, ...).
  `chat.check(text)` runs the filter locally.
- `chat.onMessage(m => ...)` (each message once, own included; `m.from.id` = the player's per-game id,
  `m.from.username`, `m.mine`), `chat.onDelete(({ channel, ids }) => ...)` (moderation or blocks: remove
  them), `chat.onState(({ channel, canSend, reason }) => ...)` (sign in/out, mute).
- `chat.report(messageId)`, `chat.block(messageId)` (blocks the sender on all of Gamealia).
- Locally (localhost, mock) it is an in-memory echo through the same filter; in preview/autotest
  `canSend` is false (`"unavailable"`). Voice chat may use the developer's own service.

## Peer to peer (WebRTC signaling)

Optional, for fast games of up to 8 players without a game server: `Gamealia.p2p` relays WebRTC signaling between
the players of one room code; the game data goes player to player. **TURN relay included** (capped below the free
monthly allowance; falls back to STUN): after `join`, `Gamealia.p2p.iceServers()` lists Gamealia's TURN relay
(short-lived credentials) plus public STUN, so strict NATs / corporate networks usually connect too; once the
monthly allowance is used up, joins get just the public STUN servers until the next month, so keep a fallback (the developer can
also pass their own TURN server in `iceServers`). Unity: `Gamealia.P2P.GetIceServers()`; Godot: `p2p_ice_servers()`.

- `await Gamealia.p2p.join(code)` → `{ ok, peerId, peers }` or `{ ok: false, error: "full" | "bad-room" | "unavailable" }`.
  Peer ids = the player's per-game id (signed in) or a random guest id; one room at a time; `p2p.leave()`.
- `const c = Gamealia.p2p.connect(peerId, { iceServers? })` → `{ pc, channel }` (JS only; both players call it for
  every peer in `peers` and every `p2p.onPeer` join; use `channel` after `onopen`). Or raw signaling:
  `p2p.signal(peerId, data)` (JSON <= 16 KB, 50/s) + `p2p.onSignal(({ from, data }) => ...)`.
- `p2p.onPeer(({ peerId, state, self }) => ...)`: `self: true` = the player's own connection dropped, join again.
- Unity/Godot: signaling, lobbies (Unity `P2P.Join(code, P2PJoinOptions.CreateLobby(...))`, `P2P.Lobbies`, `PlayerCounts`,
  `UpdateLobby`, `OnP2PLobby`, `OnP2PRejoin`; Godot `p2p_join(code, {lobby, rejoin})`, `p2p_lobbies`, `p2p_player_counts`,
  `p2p_update_lobby`, `p2p_lobby_changed`, `p2p_rejoined`) and stats of a `p2p.connect` connection (`P2P.Stats` /
  `p2p_stats`); the data channel is the engine's own WebRTC, or in Godot the SDK's `p2p_connect` (auto-reconnect,
  `p2p_send` / `p2p_message`).
- Locally the mock connects tabs of the same browser (localhost, BroadcastChannel); preview/autotest: `"unavailable"`.

## In-game purchases (store)

Sell through your own Xsolla project with `Gamealia.store` (Gamealia takes no part of the sale): add
`<meta name="gamealia:xsolla-project-id" content="123456">` and
`<meta name="gamealia:xsolla-token-url" content="https://your-server/xsolla-token">` (an endpoint that
receives `{ gamealiaToken }`, verifies it and answers `{ token }`, an Xsolla user token: example in
`https://gamealia.app/downloads/examples/xsolla-token-endpoint/`).

- `Gamealia.store.isAvailable` (false without both tags: every call rejects `storeUnavailable`),
  `setSandbox(true)` for test payments, `getCatalogItems()`, `getPlayerInventory()`,
  `buyItem(sku)` (call it from a click: opens Xsolla's checkout in a new window; resolves when paid,
  rejects `purchaseCancelled`), `consumeItem(sku, quantity)`. Guests get `userNotAuthenticated`: ask
  them to sign in.
- Grant what was paid on your server (verify with Xsolla, consume there), never only in the client.
  Declare your server and the Xsolla hosts in `backendHosts`. The game stays playable without paying.

## Events

`Gamealia.on(event, cb)` returns an unsubscribe function. Events: `adStart`, `adEnd`,
`userChange`, `roomJoin` (`(code, { key })`), `pause`, `resume`, `mute`, `unmute`, `localeChange`,
`friendsChange`, `partyChange`
(chat events arrive through `chat.onMessage` / `onDelete` / `onState`).
Honor `mute` / `unmute` (silence all sound, restore it): the autotest's `mute_response` check warns when sound keeps playing after `mute`.

## Engines and migrations

- **Unity WebGL:** `Gamealia.jslib` plugin plus the `Gamealia.cs` wrapper. **Godot:** the
  `addons/gamealia` addon (a `Gamealia` autoload), one for Godot 4 and one for Godot 3.5, picked
  from `project.godot` (`config_version=5` is Godot 4, `4` is Godot 3). `gamealia_integrate_sdk`
  adds them. Godot 4: `var info := await Gamealia.init()`. Godot 3.5:
  `var info = yield(Gamealia.init(), "completed")`. Then show `info.locale`, call
  `Gamealia.loading_stop()`, `gameplay_start()`/`gameplay_stop()`. Do not call `window.Gamealia`
  through `JavaScript.eval` / `JavaScriptBridge.eval` by hand. Both wrappers also cover chat and store
  (Unity `Gamealia.Chat.*` / `Gamealia.Store.*`, Godot `chat_*` / `store_*`), the ad reason
  (Unity `Ad.RequestMidgameResult` / `RequestRewardedResult`, Godot `reason` in the ad result),
  `has_adblock()` / `Ad.HasAdblock`, `device_class` / `country` / `os_name` / `browser_name` (Unity `DeviceClass` /
  `Country` / `Os` / `Browser`) and in-game banners (Unity `Ad.RequestBanner` / `RequestResponsiveBanner` /
  `ClearBanner` + event `Ad.OnBanner`, Godot `request_banner` / `request_responsive_banner` / `clear_banner` + signal
  `banner_state`; they show once ads are live). Unity extras: awaitable `*Async` calls (`Task`), PlayerPrefs-like
  `Gamealia.Data.GetInt/SetInt/...`, `Gamealia.Settings.AutoPauseDuringAds`, the `GamealiaBanner` component,
  `Gamealia.CopyToClipboard`, `Gamealia.Analytics.TrackOrder`; Unity 5.6-2020.3 builds made with Poki's Unity package run
  through the Poki shim and its templates. Godot 4.0-4.2 (threaded exports) and 3.5 are supported, with `track_order` and
  `data_has_key`.
- **Phaser 3:** load `https://gamealia.app/sdk/phaser-plugin.js` after the SDK tag and add
  `plugins: { global: [{ key: "Gamealia", plugin: window.GamealiaPlugin, start: true, data: { loadingScene: "Boot", gameplayScenes: ["Game"] } }] }`
  to the game config: it calls init, loadingStop and gameplayStart/Stop from the scene events and
  handles pause, mute and ads. In scenes: `const gml = this.plugins.get("Gamealia")`, `await gml.ready`,
  `gml.locale`, `gml.on("localeChange", cb)`, `await gml.midgame()`, `(await gml.rewarded()).rewarded`,
  `gml.sdk` for the rest. `gamealia new <dir> --template phaser` starts from it.
- **Construct 3** (beta: addon validated against Construct's official formats, not verified with a real export): the Gamealia addon
  (https://gamealia.app/downloads/gamealia.c3addon; Menu > View > Addon manager > Install new addon), a
  single global object "Gamealia". Init and Loading stop are automatic; in events add Gamealia > Gameplay
  start / Gameplay stop, Request midgame ad, Request rewarded ad (reward in On rewarded ad completed),
  `Gamealia.Locale` + On locale changed, Load data / Set data / `Gamealia.Data(key)`. Works with "Use
  worker" on. Docs: /docs/construct.
- **GameMaker** (beta: package validated against GameMaker's official formats, not verified with a real export; HTML5 / GX.games targets): the Gamealia extension
  (https://gamealia.app/downloads/gamealia.yymps; Tools > Import Local Package). Put the persistent
  obj_gamealia in the first room (it calls `gamealia_init()`, `gamealia_loading_stop()` and mutes with
  `audio_master_gain`). In GML: `gamealia_gameplay_start()` / `gamealia_gameplay_stop()`,
  `gamealia_ad_midgame()`, `gamealia_ad_rewarded()`; results arrive in the Async - Social event
  (`async_load[? "type"] == "gamealia_ad"`, reward only when `async_load[? "rewarded"] == 1`);
  `gamealia_locale()` + the `gamealia_locale_change` event; `gamealia_data_load()` / `gamealia_data_set*` /
  `gamealia_data_get(key)`. Docs: /docs/gamemaker.
- **Cocos Creator 3.x** (verified with a real 3.4.2 web-mobile build; editor builds and 3.6+ not verified yet): `gamealia init` copies `assets/gamealia/`
  (Gamealia.ts + GamealiaBootstrap.ts; also https://gamealia.app/downloads/gamealia-cocos.zip). Add the
  GamealiaBootstrap component to a root node of the first scene (init, loadingStop, pause and AudioSource
  mute are automatic). In scripts: `import { Gamealia } from "./gamealia/Gamealia"`,
  `Gamealia.game.gameplayStart()/gameplayStop()`, `await Gamealia.ad.requestMidgame()`,
  `(await Gamealia.ad.requestRewarded()).rewarded`, `(await Gamealia.init()).locale` +
  `Gamealia.events.on("localeChange", cb)`; chat/store on `Gamealia.sdk`. Docs: /docs/cocos-creator.
- **Defold**: the Gamealia library, a dependency zip
  (`dependencies#N = https://gamealia.app/downloads/gamealia-defold.zip` in game.project [project]; `gamealia
  init --write` adds it; then Project > Fetch Libraries). Lua: `local gamealia = require("gamealia.gamealia")`,
  `gamealia.init(function(self, info, err) ... end)` (calls loading_stop), `gamealia.gameplay_start()` /
  `gameplay_stop()`, `gamealia.request_midgame(cb)`, `gamealia.request_rewarded(function(self, r) if r.rewarded
  then ... end end)`, `gamealia.locale()` + `gamealia.set_listener(function(self, event, data) end)` for
  `locale_change`, `pause`, `resume`, `mute`, ...; `data_load(cb)` / `data_get(key)` / `data_set(key, v)`. No native
  extension, no custom HTML template; the "master" sound group is muted for you. Docs: /docs/defold.
- **GDevelop** (verified with a real HTML5 export, GDevelop 5.6.269): the Gamealia extension
  (https://gamealia.app/downloads/Gamealia.json; Project manager > Extensions > Import extension). Init and
  Loading finished are automatic; in events add Gamealia > Gameplay started / Gameplay stopped, Show midgame ad,
  Show rewarded ad (reward under the condition Rewarded ad was completed), `Gamealia::Locale()` + Locale changed,
  Load saved values / Save value / `Gamealia::SavedValue(key)`. Pause and mute are automatic. Docs: /docs/gdevelop.
- **Other engines** (script tag in the exported or template `index.html`, then `window.Gamealia` from
  the engine's JavaScript):

  | Engine | Where the SDK tag goes | Loading done |
  |---|---|---|
  | Construct 3 (without the addon) | exported `index.html` | JS script "On start of layout" |
  | GameMaker (HTML5, without the extension) | custom `index.html` or the exported one | JS extension function |
  | Cocos Creator (without the package) | `build-templates/web-mobile/index.ejs` | startup component |
  | PlayCanvas | Settings → External Scripts | script `initialize()` |
  | Babylon.js, PixiJS, three.js | your `index.html` | after assets load (`scene.executeWhenReady`) |
  | Wonderland Engine | project `index.html` template | `engine.onLoadingScreenEnd` |

  Details: https://gamealia.app/docs/other-engines.
- **CrazyGames SDK:** load `https://gamealia.app/sdk/crazygames.js` instead of the CrazyGames
  script; `CrazyGames.SDK` calls keep working (v2 `(error, result)` callbacks and CrazyGames' error codes included). A backend
  that submitted scores to CrazyGames' Leaderboard API points to `https://api.gamealia.app/v1/leaderboard/scores` with the
  game's server key (same body and answer shape).
- **Poki SDK:** load `https://gamealia.app/sdk/poki.js` instead of the Poki script; `PokiSDK`
  calls keep working (`gameLoadingProgress`, `happyTime(intensity)`, `movePill`, `measure`, `openExternalLink`,
  `shareableURL` included). Poki AUDS user data maps onto `Gamealia.content`; Poki Netlib games load
  `https://gamealia.app/sdk/netlib.js` instead of Netlib (runs on `Gamealia.p2p`, lobbies included).

## Rules that affect code

No other ad networks, purchases only through your own payment provider (`Gamealia.store` with your
own Xsolla project, or any provider with checkout in a new window; hosts in `backendHosts`, playable
without paying), no own login (guests play), no
trackers, no `document.cookie`, no other games' localStorage keys, no `window.parent`/`top`, no
service workers, no `eval` of downloaded code. Bundle remote scripts or pin exact versions.
Microphone or camera only when declared in the listing (manual review).

## Updates and release notes

Keep a short changelog of what you change in the game (new content, fixes, balance or control
changes). Submitting an update to a game that is already live requires it as release notes
(`notes`, at least 10 characters, in `gamealia_submit_for_review` or `gamealia_upload_version
{submit:true}`; `--notes` in the CLI); the developer confirms it before you submit.

A **first release** can start with a **player test** (`playerTest: true` in `gamealia_submit_for_review`, or
**Start with a player test** in the dashboard): a capped sample of the portal's visitors sees the game before
the full launch (500 plays and at least 7 days, 21 days at most) and the developer gets a fit report on the
Insights page. Ask the developer; the reviewer decides. Updates cannot use it.

A **release date** (only when the developer asks): `publishAt: "2027-01-15T18:00:00Z"` in `gamealia_submit_for_review`
(1 minute to 1 year ahead). Once approved the version is `scheduled` and goes live by itself at that time;
`gamealia_set_release_date {game, publishAt | null | publishNow: true}` moves it, removes it or publishes now.
**Countries** (only when the developer asks, e.g. licensing): `gamealia_update_listing {game, geo: {mode: "allow" | "block",
countries: ["US", ...]}}` (`geo: null` = everywhere); applies at once, no review. Metric-drop alerts (plays, day-1 return,
errors, load failures) reach the developer by themselves (notification, push, e-mail; off in Notifications).

Talk to the developer in their language; keep code and API names as they are.
