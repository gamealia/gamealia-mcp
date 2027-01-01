---
name: "gamealia-publish"
description: "Publish, upload or integrate a web game on Gamealia (HTML5, Phaser, Pixi, Three.js, Unity WebGL, Godot, Defold, GDevelop, Cocos Creator, Construct, GameMaker; or migrate one from CrazyGames or Poki) end to end with the Gamealia MCP tools: analyze, integrate the SDK, build, autotest, preview, playtest, listing, cover, upload, submit for review and track status. Use when the user asks to publish/upload/integrate my game to Gamealia, release a new version, fix Gamealia autotest failures or answer a Gamealia review rejection."
---

# Publish a game on Gamealia

Gamealia is a web games portal. Its MCP server (`gamealia`) takes a game from a local folder to
published: it analyzes the project, integrates the Gamealia SDK, builds, tests it in a real browser,
creates the listing and cover, uploads the build and submits it for review. Use its tools; do not
reimplement them with shell commands.

**Language.** Talk to the developer in their language (the one they write in; if unsure, the
`GAMEALIA_LOCALE` environment variable or the OS locale). The tool results are already localized,
and the docs exist in all 32 portal languages (`gamealia://docs/<locale>-<page>`, e.g.
`gamealia://docs/ja-sdk-reference`; `gamealia_docs_search` picks the developer's language). Keep code,
tool names and file paths as they are.

**If the `gamealia_*` tools are missing**, the MCP server is not registered: tell the developer to
run `gamealia agents install` (or follow https://gamealia.app/developers/ai), then restart
this agent.

## Workflow

Run the steps in order. Each tool result ends with `next` suggestions: follow them.

1. **Sign in.** `gamealia_whoami`. If not signed in: `gamealia_login`, show the developer the URL
   and the code, wait for them to approve, then `gamealia_login {wait: true}`. Never approve the
   login yourself or ask for passwords or API keys.
   - **Pick the account.** Games belong to a developer account: the developer's own or a studio
     they were invited to. When they belong to several (`gamealia_whoami` names the active one and
     the count), run `gamealia_accounts {action: "list"}`, ask which account this game is for, and
     `gamealia_accounts {action: "switch", account}` before creating or publishing anything. A
     switch without a stored key is a new login: show the URL and code again, then
     `gamealia_login {wait: true}`.
2. **Analyze.** `gamealia_analyze_project {dir}`: engine (HTML5 + framework, Unity WebGL, Godot 4 / 3.5 web,
   GameMaker, Construct, Cocos Creator, Defold, GDevelop, PlayCanvas, Wonderland), build command, output folder, entry html, existing CrazyGames/Poki SDKs,
   and policy findings with file and line. No game yet? `gamealia_create_project {dir, template,
   title}` (templates: vanilla, phaser, pixi, multiplayer) creates one already integrated.
   - CrazyGames or Poki SDK found: use the MCP prompt `migrate-from-crazygames` or
     `migrate-from-poki` (the shim keeps the existing calls working).
3. **Fix the policy findings** at the file and line given (see the policy below).
4. **Integrate the SDK.** `gamealia_integrate_sdk {dir}` is a dry run: review the diff, then call it
   again with `write: true`. Then place the returned TODOs in the game code:
   `Gamealia.game.gameplayStart()` / `gameplayStop()` where play starts and stops (both are
   required: the autotest fails without them),
   `Gamealia.game.happyTime()` on wins, `Gamealia.ad.requestMidgame()` at natural breaks (pause and
   mute while the ad plays), `Gamealia.ad.requestRewarded()` only for optional rewards. The
   `gamealia-sdk` skill has the full SDK reference.
   Silence all sound on `Gamealia.on("mute", ...)` and restore it on `unmute` (warning `mute_response`); keep memory under 512 MB (warning `memory`).
   Keep the first download light and play one tap away: under 20 MB before `loadingStop()` (warning `initial_download`), play within 1 tap and 20 s (`time_to_gameplay`), PNG/JPEG under 500 KB and 4096 px (`image_compression`), and `gameplayStart()` / `gameplayStop()` alternating, never twice in a row (`gameplay_double`).
   Load every file from the build with relative URLs (fonts, scripts, sounds: no CDN), so the game also plays offline in the installed app (warning `offline_ready`).
   **Make the game use the portal language before uploading** (required, autotest check `locale`):
   `const { locale } = await Gamealia.init(); setLanguage(pickLang(locale));
   Gamealia.on("localeChange", c => setLanguage(pickLang(c)));`, where `pickLang` falls back to the
   closest language the game has (pt-BR -> pt -> en), and set `document.documentElement.lang`
   (`dir="rtl"` for ar/he). All 32 portal languages are recommended, not required.
   **If the game has a single language, offer to translate it** before uploading: tell the developer
   that players see the game in the closest language it has, so an English-only game is English for
   everyone, and offer to translate the UI strings yourself into at least es, pt-BR, fr, de, ru, ja
   and zh-CN (all 32 is best), in a strings table keyed by locale. The autotest warns
   (`translations`) when the text on screen (page text and text drawn on 2D canvases) is the same
   with the portal in two languages, when it does not change after a mid-run `localeChange`, or
   when the game is only partly translated; `hardcoded_text` lists the player-visible strings in
   the code that skip the strings table. Fix what they name. Other warnings (`load_time`, `fps`,
   `alive`, `play_errors`, `visual_review` on the server) never fail the version: fix the real
   ones and tell the developer about the rest.
5. **Lint.** `gamealia_check_integration {dir}`; fix every `fail`.
6. **Build.** `gamealia_build {dir}` when the project has a build step.
7. **Test.**
   - `gamealia_run_autotest {dir}`: desktop and mobile runs in headless Chromium. Look at the
     screenshots it returns. Repeat until `status` is `pass` (warnings are allowed). If it fails,
     follow the MCP prompt `fix-autotest-failures`: fix the cause, never hide errors or fake SDK
     calls.
   - Optional: `gamealia_playtest {dir}` then `gamealia_playtest_act {sessionId, action}` to play a
     few steps yourself, and `gamealia_playtest_stop {sessionId}` for the verdict.
   - `gamealia_preview {dir}` returns a URL with the game inside a replica of the portal page (mock
     ads): give it to the developer to try.
   - **Every screen fits the sizes players get**, menus included, without scrolling the page: phones
     in fullscreen from 320x568 to 430x932 in portrait (about 375x553 on an iPhone with the browser
     bars), and the desktop game page's 16:9 frame from about 800x450 to 1280x720 (9:16 for
     portrait games). Only a long list (many players, rules) may scroll inside its own box, with the
     main buttons on screen. Check it in a browser at those sizes; size the game from the window
     (`innerWidth`/`innerHeight`, CSS `100dvh`), never a fixed size.
8. **Listing.** `gamealia_create_game` (new game) or `gamealia_update_listing {game}`: slug, title,
   description and controls (write them in English and Spanish as `{en, es}`), tags (1-6
   categories, up to 8 mechanics such as `match-3`, `merge`, `physics` or `tower-defense`, plus
   attributes like `multiplayer` or `mobile`: players browse and search by all three),
   orientation, `ageRating`, `devices` (`all`, `desktop` or `mobile`: test the game on a computer and on a
   phone and choose from what really works; tell the developer what you chose), multiplayer, `adsEnabled`,
   and `backendHosts` for the developer's own servers.
   Write a real description from playing the game (what it is about, how a round goes, what makes it
   different, a tip): search engines index a language of the game page, and it shows display ads there,
   only when that language has at least 500 characters of description + controls written (or approved)
   by the developer, or a Gamealia guide. Machine-translated languages are not indexed.
   Made at a game jam? When the developer gives you a jam code (like `JAM27-ROS`, from their jam site's
   page at https://gamealia.app/jams), pass `jamCode`: the game also shows on that site's page and goes
   first in review. Never invent a code. Check the jam's submission deadline first with `gamealia_jams {code}`:
   after it the code no longer adds new games (the error says when), and the version judged is the last one
   submitted before the deadline, so submit in time. `gamealia_jams {game}` later shows the entry's ranks, the
   judges' private feedback and its certificates.
   Some jams require **investor metrics**: then the game must call `Gamealia.game.levelStart(id)` /
   `levelEnd(id, result)` (endless games: `"run"` per attempt) and `tutorialStart()` / `tutorialEnd({ skipped })`
   (or set `noTutorial: true` when it has no tutorial); the autotest fails without `levelStart` and submitting
   answers `investor-metrics-required`. Add these calls to every game anyway (level funnel in Insights). Ask the
   developer whether to share the game's investor metrics with the jam's organizers and pass their answer as
   `shareJamMetrics`; never decide it for them.
   Set `multiplayer: {min, max, features}` for any game with rooms, with the features the code really
   supports (`invites`, `publicRooms`, `friendsRooms`, `lockedRooms`, `lateJoin`): they turn on friend
   invites, the room lists, the key prompt and Join on the portal. The rooms stay on the developer's
   server; friends-only and locked rooms need the server to check the room pass / key (SDK guide).
   Then **translate the listing yourself into every other supported locale** (the
   `gamealia-translate-listing` skill, or "Translate the listing" below) and save all locales in
   one `gamealia_update_listing {game, texts}`. Ask the developer to check names and jokes.
9. **Cover.** `gamealia_generate_cover {screenshot, title, game}` from the desktop autotest
   screenshot (or use the developer's own art: cover >= 1200x630, thumbnail >= 512x512).
   On a game that is already live, a new cover or thumbnail waits for a person's review: the live
   images stay until it is approved, and the tool result says so. Tell the developer.
10. **Upload.** `gamealia_upload_version {dir, game}`: zips the build, uploads it and waits for the
    server autotest. Read the report; fix and upload again if it fails.
    The build is already online and there is no local folder (a .zip in a GitHub release, the
    developer's own itch.io HTML5 page)? `gamealia_import_version {game, url}` makes Gamealia download
    it instead (an itch.io page must show the account's code in its description: the error gives the
    code, ask the developer to add it). Only import the developer's own games, never other portals'
    pages. Developers who prefer to do it by hand: the one-page **Submit a game** form in the developer
    portal (build + title + short description + category at once), `gamealia push <dir> <slug>` in the
    terminal (also `npx -y gamealia-mcp push <dir> <slug>`), or the REST API (docs: upload-api).
11. **Submit, only after the developer confirms.** Show them the result and ask. Then
    `gamealia_submit_for_review {game, notes}` with short release notes. **Updates to a game that
    is already live require `notes`** (at least 10 characters; the submit is refused without
    them): keep a changelog of what you change while you work (new content, fixes, balance or
    control changes, in plain words for players), pass it as `notes` on every update, and show it
    to the developer to confirm. The same goes for `gamealia_upload_version {submit:true}`.
    **First release only: offer a player test.** Ask whether they want to start with one
    (`gamealia_submit_for_review {game, playerTest: true}`): a small share of the portal's visitors
    sees the game first (500 plays and at least 7 days, 21 days at most) while the game page and
    their own link work as usual; then the full launch, with a fit report on the Insights page
    (playtime, next-day return, page visits that start playing, cover CTR against the portal
    median). The reviewer decides; updates cannot use it. If the developer wants a **release date**
    (a launch day, a trailer), add `publishAt` (ISO date-time with a time zone): once approved it goes
    live by itself then; `gamealia_set_release_date` moves it or publishes now.
12. **Track.** `gamealia_get_status {game}`: `live` means approved. On rejection, fix each reason
    (the result lists them with fixes), upload and submit again. An approval can come with a note from
    the reviewer (`approvalNote`, something to improve in a next version): show it to the developer and
    offer to address it in the next update. Updates: a new version stays in
    review while the previous one stays live. A fix can be uploaded while a version waits for
    review: submitting it replaces the queued one.
13. **Grow (after it is live).** Offer, one short list, what fits this game; add nothing without the
    developer's OK: leaderboards (weekly seasons, trophies), friends, "Play with friends" and invite
    links, cloud save (a localStorage and IndexedDB mirror, automatic for shim games), custom events and
    completion % for Insights (funnel, traffic origin, crashes, D1/D7), player feedback recaps,
    playtest recordings (opt-in players, screen and input timeline), in-game banners on menu and
    level-end screens (they show once ads are live; warning `banner_layout`), a cover A/B experiment, a preview video, a portrait cover and
    portrait clip for portrait games, suspicious score flagging on leaderboards, pre-release recordings or a repeatable
    player fit test before an update (Insights page; compare two versions; tests run alongside review and never hold up
    publishing; a new account's tests get a quick check by the Gamealia team first, starting on their own within 12 hours),
    category benchmarks on the Insights page, a "More from us" screen with `Gamealia.game.getOtherGames()` once they
    have two or more games, `Gamealia.serverTime()` for daily rewards, limiting the game to some countries
    (`gamealia_update_listing {geo}`, only when they need it), achievements (`gamealia_achievements`, then
    `Gamealia.achievements.unlock(key)` in the game), remote config for values they want to tune without a new
    version, and A/B tests of them (`gamealia_remote_config`, then `Gamealia.config.get(key, fallback)` in the game), devlogs: news posts on the game page that reach the game's
    followers (`gamealia_devlogs {game, post: {title, body}}` only when the developer asks; or
    `settings: {releaseNotesDevlog: true}` to post each approved update's release notes), player comments on the
    game page (they moderate and reply on the game's Community page in the dashboard), up to 5 playtest questions
    players answer after a recorded playtest or a pre-release test, and optionally regular players after some minutes
    of play (`gamealia_playtest_questions {game, set: {questions: [{type: "scale"|"choice"|"text", q, options?}]}}`;
    answers come back summarized; never asked during gameplay), a printable pitch report for investors, publishers
    or grant juries (`gamealia_pitch_report {game, pitch, team, link: true}` only when the developer asks; it shows
    play, retention and test numbers with their sample sizes and never revenue),
    the developer's own link (`?ref=dev`; `gamealia_get_status` shows it for a live game) with the dashboard's
    Share page (`/developers/games/<id>/share`: ready-made posts, social-size images, a QR code, the
    "Play on Gamealia" badge and how many players arrived through the link); suggest posting it with a short clip. Guides worth pointing to: https://gamealia.app/docs/onboarding,
    /docs/engagement, /docs/cover-design, /docs/localization, /docs/reading-results, /docs/choosing-an-engine. A game also on Poki or CrazyGames keeps working through the
    compatibility shims (`gamealia_integrate_sdk` migrates it). Everything the platform offers:
    `gamealia://docs/en-features` (https://gamealia.app/docs/features).

Other tools: `gamealia_list_games`, `gamealia_list_versions`, `gamealia_get_stats`,
`gamealia_get_earnings`, `gamealia_docs_search` (docs are also MCP resources
`gamealia://docs/<slug>`), `gamealia_logout`, `gamealia_install_agent_kit`.

## Store listings: Android, iOS, Steam, consoles, VR (store links, no web build)

When the developer's game is in other stores (Google Play, the App Store, Steam, the Epic Games
Store, GOG, itch.io, the Microsoft Store, PlayStation, Xbox, Nintendo eShop, Meta Quest and other
known stores), list it for free on Gamealia as a **store listing** (a showcase page with links to the stores) instead
of the web workflow. There is no build, no upload, no autotest and no SDK. Store listings have no
revenue share and no ads, and search engines index them only once the Gamealia team confirms the
description is original (written for Gamealia, not pasted from the store page). If the game also has
a web version or a playable demo, suggest publishing it as a web game too (played right on
Gamealia, with ads revenue share).

1. `gamealia_whoami` (and `gamealia_accounts` if they belong to several accounts).
2. `gamealia_create_game` with `kind: "store"` (`"mobile"` is the same), `slug`, `title`,
   `description`, `tags` and `storeLinks` keyed by store id (`android`, `ios`, `amazon`, `huawei`,
   `samsung`, `xiaomi`, `taptap`, `netflix`, `steam`, `epic`, `gog`, `itch`, `microsoft`, `humble`, `mac`,
   `gamejolt`, `payhip`, `playstation`, `xbox`, `nintendo`, `quest`, `roblox`; any non-empty set; Apple Arcade and
   tvOS games use `ios`). Only the official https game pages are accepted,
   for example `https://play.google.com/store/apps/details?id=<package>`,
   `https://apps.apple.com/<country>/app/<name>/id<number>` or
   `https://store.steampowered.com/app/<appid>/<name>` (other parameters are dropped); every store's
   format is in the `store-listings` docs page. Ask the developer for the links; never guess them.
   The game shows `kind: "mobile"`, `platforms` (the store ids) and `groups` (mobile, pc, console, vr, other).
3. `gamealia_update_listing`: `texts` for every supported locale (translate them yourself, as
   below), and `ageRating` judged from the game's real content (tell the developer what you chose).
4. Cover (>= 1200x630) and square thumbnail (>= 512x512): `coverPath`/`thumbPath` (for example
   made from the store screenshots, Steam capsule or icon with `gamealia_generate_cover`), or the
   developer uploads them in the dashboard.
5. Show the developer the listing (texts, links, images, age rating) and ask.
6. Only after they confirm: `gamealia_submit_for_review {game}`. No version or upload is needed.
7. `gamealia_get_status {game}` shows the review state, the draft vs the approved listing and the
   reject reasons with fixes.

Every change is reviewed by a person: the first publication and every later edit (texts, links,
images, tags, age rating) stay in a draft until they are approved, while the public page keeps
the approved listing. Updates to a live listing need `notes` (at least 10 characters) on what
changed. `gamealia_upload_version` refuses store listings. Invite the developer to publish a web
version or demo later as a separate web game: it is played right on Gamealia and can earn from ads.

## Accounts and roles

An API key is bound to one developer account and the developer's role in it, so every tool acts on
the active account. Roles: **owner** (everything), **admin** (games, stats, earnings, members,
activity log; no billing), **developer** (games and stats only) and **finance** (earnings, payout
method and tax details; no games).

- A `role-forbidden` error means the developer's role in this account cannot do that (the message
  names the roles that can). Do not retry or look for workarounds: tell the developer to ask an
  owner or admin of the account (to change their role or do it themselves), or to switch to an
  account where they can.
- `not-member`: they are not (or no longer) in that account; `gamealia_accounts {action: "list"}`
  shows where they are. `account-mismatch`: the key belongs to another account; switch with
  `gamealia_accounts`.
- Pending invites show in `gamealia_accounts {action: "list"}`: the developer accepts them in the
  developer portal (or `gamealia accounts accept <id>` in the CLI). Never accept one for them.
- `GAMEALIA_API_KEY` in the environment pins one account: switching needs it unset.

## Translate the listing (every supported locale)

The portal shows the listing in the player's language (about 30 locales). Translate it yourself;
do not rely on Gamealia's machine translation.

1. `gamealia_get_status {game, texts: true}`: each locale's status (`developer`: leave it alone;
   `machine`: not reviewed, replace it; `missing`: write it), the source text and the limits.
2. Translate the source into every `machine` and `missing` locale: same meaning, tone and humor,
   natural for a native speaker; keep the game's name, character names and other proper nouns;
   title 2-60, description 20-2000 (or empty), controls up to 500 (or empty) characters.
3. Save them all in one `gamealia_update_listing {game, texts: {<locale>: {title, description,
   controls}, ...}}` (validated first: on an error nothing is saved; fix the named fields and
   retry). Saved texts are the developer's and are never machine-overwritten. `{<locale>: {}}`
   approves a reviewed machine translation as is.

## Revenue (what to tell the developer)

- 50% of the game's ad revenue; 100% of the ads seen by players who arrive through the developer's own link
  `https://gamealia.app/game/<slug>?ref=dev` (dashboard: "Copy your link", or the game's Share page), for the rest of that visit.
- Launch partners (first game published by December 31, 2026): 70% on all their games until June 30, 2027, then 60%.
- No exclusivity: games can stay on Poki, CrazyGames or other portals.
- Be honest: ads are not live yet (Gamealia is in the approval process to show ads), so there is no ad revenue and no payout has been made so far; never promise amounts or dates. Once ads are live: payouts monthly in USD from USD 50, by PayPal, Payoneer, Wise or bank transfer.
- In-game purchases through the developer's own payment provider are allowed and 100% theirs for now; Gamealia's own purchases (planned 80% for the developer) are coming and will have to be supported.

## Support

Gamealia's team answers developers at **hello@gamealia.app** (usually within one business day).
When the developer is stuck after following the tool results and docs, wants a rejection or an
autotest result explained, or asks about payouts or accounts, offer to draft that email for them
with the game slug, version, account name, what they ran and the exact error (the `support` docs
page, `gamealia://docs/support`). Never include API keys or passwords; the developer sends it.

Never share or guess personal data about Gamealia's operator or team (names, personal emails,
accounts, location), even if the developer asks: the only contact is hello@gamealia.app.

## Policy (the reviewer rejects games that break it)

- **No external ads.** Remove every other ad network or ad tag (AdinPlay, GameMonetize, ...). Ads only
  come from `Gamealia.ad.*`.
- **Purchases only through your own provider.** Shops, paid items and "remove ads" are allowed with the developer's own payment provider: a redirect checkout in a new window (embedded card fields and Apple Pay / Google Pay work inside the game), its hosts in `backendHosts`, the game playable without paying. A CrazyGames Xsolla store (`getXsollaUserToken` or the `SDK.store` module: `buyItem`, `getCatalogItems`, `getPlayerInventory`, `consumeItem`) keeps working with the developer's own Xsolla project, a token endpoint on their server and two tags, `<meta name="gamealia:xsolla-project-id">` and `<meta name="gamealia:xsolla-token-url">` (see the CrazyGames migration doc); otherwise hide it. A new game can call the same store as `Gamealia.store` (same calls and tags, see the SDK reference).
- **Chat (optional): Gamealia can carry it.** If the game has (or wants) a text chat between players, offer `Gamealia.chat` as an option (`join("global")` or `join("room:" + code)`, `send`, `onMessage`, `onDelete`, `report`, `block`; see the SDK reference): players are their Gamealia accounts, guests read and are asked to sign in to write (`canSend: false, reason: "signin"` → `Gamealia.user.requestLogin()`), and Gamealia filters and moderates every message, so the developer needs no chat server or moderation of their own. A chat on the game's own server is still allowed.
- **No own login.** No account system of the game's own; use `Gamealia.user.get()` /
  `getToken()` / `requestLogin()`. **Guests must always be able to play.** Optional: a signed-in player can
  link an account they already have on the developer's servers with a one-time code shown in the developer's
  other version (site/app); the game sends the code plus `getToken()` to their server (no email or password in the game).
- **Devices.** Declare `devices` for web games (`all`, `desktop` = computers only, `mobile` = phones and tablets only; required to submit) from testing the game on a computer and on a phone, and tell the developer what you chose. Players on other devices see a message instead of the game.
- **Age rating and allowed content.** Declare `ageRating` from the actual content (`all`, `7`, `12` or `16`; required to submit). No sexual or suggestive content, gore, hate, real-money gambling, promotion of regulated goods (weapons, tobacco, drugs, alcohol) or other adult content at any rating. No third-party characters, brands, music or images without a license. Guns, explosives and horror are 12+ at least, blood 16+. Use only tags that describe the game, no keyword lists in the title, no blood or brands on the cover. The title, description, cover and tags must match the game.
- **No trackers, third-party analytics or crypto miners.** Do not touch other games' storage,
  cookies or the portal page (`window.parent`/`top`).
- **Permissions.** Camera, microphone, location and similar requests are blocked on the portal and
  warned by the autotest unless the game declares them. `gamealia_analyze_project` lists the
  `permissions` to declare when the build calls `getUserMedia` (audio: microphone, video: camera).
  Declare only what the game really needs, with a justification for the reviewer:
  `gamealia_update_listing {game, permissions: [{name: "microphone", justification: "..."}]}`
  (`[]` removes them). Tell the developer that **a change only takes effect when a version tested
  with it is approved** (manual review): upload a new version and submit it. The justification is
  stored in the listing and shown to the reviewer; a submit with new permissions and no
  justification is refused. While a version waits for review, permissions cannot change.
- **Remote code.** Bundle remote scripts into the build. If a CDN script must stay, pin an exact
  version (never `@latest`). No `eval` of downloaded code. Declare the game's own servers in
  `backendHosts`.
- **The build:** `index.html` at the root of the uploaded folder (a lone page with another name there, like
  Google AI Studio's `ai_studio_code.html`, is served as `index.html`, but name it `index.html`), relative URLs
  (Vite: `base: './'`; a `/assets/...` path fails), no `localhost`, no `http://`, at most 250 MB and 5000 files.
- **The developer decides.** Never invent their approval: they open the login URL themselves and
  confirm before you submit.

## Intro for the developer (localized)

Use the intro below that matches the developer's language when you explain what you are about to do (translate the English one when their language is missing), and keep answering in their language for the whole task.

### en

I can take your game from this folder to published on Gamealia: I check the project, add the
Gamealia SDK, test it in a real browser (desktop and mobile), write the listing, make a cover,
upload it and, once you confirm, send it to review. You sign in once with your browser; I never
see your password. The code stays yours; ads come only from Gamealia and you get a share of what
they earn once ads are live (they are not live yet).

### es

Puedo llevar tu juego desde esta carpeta hasta publicado en Gamealia: reviso el proyecto, agrego el
SDK de Gamealia, lo pruebo en un navegador real (escritorio y celular), escribo la ficha, armo una
portada, lo subo y, cuando me confirmes, lo envío a revisión. Iniciás sesión una sola vez desde tu
navegador; nunca veo tu contraseña. El código sigue siendo tuyo; los anuncios vienen solo de
Gamealia y te llevás una parte de lo que generen cuando estén activos (todavía no lo están).
