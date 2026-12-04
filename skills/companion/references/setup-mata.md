# The MATA setup (house facts)

Read this before touching Companion in the MATA workspace. It describes the setup as it is (last checked
2026-11-19); when you change the setup, change this file in the same piece of work and remove what stopped being
true. The current production's own keys and looks are in the show-type skill's reference file
(`corporate-show/references/`).

## Machines

| Machine | Companion | Role |
|---|---|---|
| NUC-01 (2.0.0.31) | 5.1.2 | **The show's Companion.** Both Stream Deck XLs are plugged into it. Admin and HTTP API bound to 2.0.0.31:8000. |
| NUC-02 (2.0.0.32) | 5.1.2 (since 2026-11-19) | **Spare, a copy of NUC-01**: same settings, connections, variables and pages. No deck is plugged in; if NUC-01 fails the decks move here. Bound to 2.0.0.32:8000. Keep it equal to NUC-01: whatever you change there, change here. **Exception since 2026-12-03: its page 9 DISNEY is stale** (the 2026-11-30 placeholder page: SLOT and PIP keys that now fire the wrong DISNEY cues, and the variables `disney_slot01`..`10`); Gabriel had page 9 rewritten on NUC-01 only. Run `disney_deck.py http://2.0.0.32:8000` before the decks ever move there. |

Both NUCs: Intel NUC11PAHi5 (i5-1135G7, Iris Xe, 24 GB), Windows 11 Pro 26200, one wired NIC on 2.0.0.x (no 10.0.0.x
leg), NetBird, Windows firewall off; they also carry Smode Compose (section "Smode Compose on the NUCs").
| Notebook (Gabriel's working machine) | 5.1.2 | For experiments only. Companion is usually not running, no deck is plugged in, and its pages are older than the NUCs'. `http://127.0.0.1:8000` when started. |

**Reaching the NUCs.** On the venue network: `http://2.0.0.31:8000`, `http://2.0.0.32:8000`, `ssh nuc01`, `ssh nuc02`.
From anywhere else, through the control NUC over NetBird:

```bash
ssh -f -N -L 18031:2.0.0.31:8000 -L 18032:2.0.0.32:8000 nb-rds      # then http://127.0.0.1:18031 and :18032
ssh -J nb-rds nuc01 "..."                                           # a shell on a NUC
```

The `companion` MCP tools of a Claude session are registered against the notebook (`C:\Projetos\MATA\.mcp.json`),
so for the NUCs use the shell form, which takes a URL:
`node C:/Projetos/MATA/companion-mcp-server/scripts/call.mjs --url http://127.0.0.1:18031 <tool> '<json>'`.

Over SSH to a NUC, `powershell -Command -` fed from stdin silently drops multi-line blocks (`if`, `try`): copy a
`.ps1` file and run it with `-File`. The SSH login shell is PowerShell (no `&` between commands: use `;`). Companion runs
in the desktop session of user `admin` (profile folder `C:\Users\Oryon`: its data is
`C:\Users\Oryon\AppData\Roaming\companion`, log in `logs\companion-<date>.0.log`); it starts at logon from the user's Run key
(`electron.app.Companion`); to start it from SSH use a one-shot scheduled task with an interactive principal
(`C:\smode_install\interactive-task.ps1`).

**Pitfall: the web page and API can come up dead after a boot (NUC-01, 2026-12-03 16:33).** Companion binds its admin /
HTTP port to one address (2.0.0.31:8000). It started at logon before the Ethernet had that address, logged `UI/Server
Failed to bind to: 2.0.0.31` (EADDRNOTAVAIL) and never tried again: the decks, the raw UDP/TCP API (16759) and the OSC
listeners worked, port 8000 did not answer (`curl` 000, `netstat` shows no :8000). Companion 5.1.2 rebinds only when an
interface is picked in its launcher window (its code: `launcher-set-bind-ip` -> `rebindHttp`) or when its core restarts
(the launcher respawns the core with the same `--admin-address`). Fix on the spot: at the NUC, open the Companion window
(tray), pick another interface then 2.0.0.31 again; or restart Companion (Gabriel did, 2026-12-03 16:5x). Lasting fix,
not applied (Gabriel's call): start Companion from a logon task that waits for the address instead of the Run key, or
bind to All Interfaces (the page has no password and would then answer on NetBird and Wi-Fi too). After every NUC boot,
check that `http://2.0.0.31:8000` answers.

## Surfaces

| Surface id | What | Offset | On |
|---|---|---|---|
| `streamdeck:A00NA6103LR6FW` | Stream Deck XL (8×4), left | x 0 | NUC-01 (known but offline on NUC-02) |
| `streamdeck:A00NA6103LR99B` | Stream Deck XL (8×4), right | x 8 | NUC-01 (known but offline on NUC-02) |
| `emulator:zx76FiUT-tzKXt8FPjdhz` | Emulator 16×4 | x 0 | NUC-01 and NUC-02 (the same id on both, read 2026-11-30) |

The grid is 16 columns × 4 rows; the two XLs together show a whole page. Each surface is its own auto group, so a
page switch carries one `set_page` action per surface (three, the emulator included). Every group starts on page 2 MENU with `use_last_page: false` (since 2026-11-30; see the house rule on MENU).

## Connections (same labels on both NUCs; the ids differ per machine, look them up)

| Label | Module | Target |
|---|---|---|
| `smode` | generic-osc 2.8.2 | the Smode master, UDP 2.0.0.15:13000; listens on 13001 for the tally |
| `novastar-h-series` | novastar-h-series 1.0.2 | the H20 LED processor, 2.0.0.2:6000 (shows "connecting" while the H20 is off) |
| `room-remote` | generic-osc 2.8.2 | the clients' phone remote on the control NUC, UDP 2.0.0.254:8082; listens on 13002 |
| `desklock` | generic-osc 2.8.2 | the desk lock on the same machine, UDP 127.0.0.1:7796; listens on 13003 |

NUC-02 also has an old `osc` connection (broadcast 2.0.0.255:7100) that nothing uses. generic-osc 2.8.2 sends
nothing while "Listen for Feedback" is off: give every such connection a free listen port. Only generic-osc and
novastar-h-series are installed on the NUCs.

Settings on both (Settings > Protocols): HTTP API, OSC, TCP, the raw UDP API (16759) and REST API v2 on; key
decoration none.

Smode OSC convention: `/mata/show <i>` ARMS SHOW item i (preloads it, nothing on air changes), `/mata/take <n>` and
`/mata/cancel <n>` fire TAKE / CANCEL on any change of n (the keys send `$(internal:time_unix)`),
`/mata/transition <i>`, `/mata/fadetime <i>`, `/mata/ppt <i>`, `/mata/pip <i>` fire those lists' items at once.
Tally back on `/mata/state/<look|armed|ppt|transition|fadetime|pip|link>`. All generic-osc `send_int`. Show cues go
over OSC only, never through Smode's REST API.

## Pages (both NUCs)

| # | Name | Content | Written by |
|---|---|---|---|
| 1 | SUVINIL | The previous production's deck, kept as it was. Its look keys send that show's indices: do not use it on another project. | (kept; restorable from `smode-shows/companion/exports/NUC-01_full_2026-11-17.companionconfig` with `replay.mjs --pages 1`) |
| 2 | MENU | Page switches: SYSTEM 2/2/15, OURIBANK 2/3/9 (page 12), DISNEY 2/3/10 (page 9), APPLE 2/3/11 (page 8), UPSCALE TEST 2/3/12 (page 7), CASAMENTO 2/3/13, SUVINIL 2/3/14, BACK 2/3/15 | by hand; 2/3/12 by `upscale_deck.py --setup`, 2/3/11 made once by `apple_deck.py --setup` (2026-11-27), 2/3/10 by `disney_deck.py`, 2/3/9 by `ouribank_deck.py` (2026-12-03) |
| 3 | SYSTEM | Everything that is not the show: the H20 keys (right deck: presets 1/13-15, Release 2/15, brightness 0-100 % 3/8-13, Freeze 3/14, MENU 3/15), PHONES 3/1/0 (the clients' phone remote, green ON / red OFF), LOCK ALL 3/3/0 | H20 keys from the old export; the rest by `deck_system.mjs` |
| 4 | CASAMENTO | The wedding (`casamento.project`, show 2026-11-28, over): look keys, transitions, status, TAKE / CANCEL; its look keys send that show's indices: do not use it on another project. `corporate-show/references/casamento-2026.md` | `smode-shows/tools/master/casamento_deck.py <url> --page 4` |
| 5 | LOCK | Empty on purpose: desklock draws on the decks while the desks are locked | `deck_system.mjs` |
| 6 | LOCKCTL | 6/0/0 sends every surface to LOCK, 6/0/1 every surface to page 2 MENU. desklock presses them over the HTTP API. Not for the operator, and no key links here. | `deck_system.mjs` |
| 7 | UPSCALE | Gabriel's 4K upscale demonstration (`upscale-test.project`, since 2026-11-25): BLACK / TEST / PIXEL MAP 7/0/0-2, UPSCALE A / B / C 7/1/0-2, the rest a copy of page 4. Its UPSCALE keys send 3-5 only while the master runs upscale-test; with another project open they are drawn "waiting" and send nothing (rerun the script after every switch). `smode-shows/docs/upscale-test.md` | `smode-shows/tools/master/upscale_deck.py <url>` |
| 8 | APPLE | The Apple TV event (`apple.project`): window 1/3 of its scroll page (since 2026-12-02): logical rows 1-4 of six; the far-right column 8/0/15 timecode, 8/1/15 ▲ (dimmed here), 8/2/15 ▼ (to page 10), 8/3/15 APPLE -> MENU, and 8/3/14 PIP OFF. Rows and codes: `corporate-show/references/apple-2026.md`, "The deck: one scroll page" | `smode-shows/tools/master/apple_scroll_page.py <url>` |
| 10 | APPLE 2 | Window 2/3 of the Apple scroll page: logical rows 2-5; 10/1/15 ▲ (to page 8), 10/2/15 ▼ (to page 11), 10/3/14 PIP OFF. Replaced APPLE DANCERS (10) on 2026-12-02 | `apple_scroll_page.py <url>` |
| 11 | APPLE 3 | Window 3/3 of the Apple scroll page (appended 2026-12-02 18:xx): logical rows 3-6; 11/1/15 ▲ (to page 10), 11/2/15 ▼ (dimmed), 11/3/14 PIP OFF | `apple_scroll_page.py <url>` |
| 9 | DISNEY | The DISNEY production ("Vingadores / Coletiva", `disney.project`), rewritten on NUC-01 on 2026-12-03 for the programmed show (NUC-02 still has the 2026-11-30 page, stale), FIXED indices of the cue contract. Left deck, the evening in firing order, ARM keys (`/mata/show`): 01 VITRAIS / 03 LOGO / 04 APRESENTADORES / 05 VIDEO / 05 VITRAIS 05 / 06 CONVIDADOS 9/0/0-5 (4-9), the six names REBECCA ROMIJN .. ROBERT DOWNEY JR 9/1/0-5 (10-15; SIMU LIU also shows on air at look 9, since 06 CONVIDADOS brings his name), NOMES OFF 9/1/7 (16), VOLTA LOGO / VOLTA VITRAIS 9/2/0-1 (17-18); after a gap LOGO ON / LOGO OFF 9/2/3-4 (`/mata/pip 5` / `6`, the logo's fade over any scene that has it; lit from `/mata/state/logo`: 1 = LOGO ON red, 0 = LOGO OFF white, -1 = no logo scene, neither; since 2026-12-04); TRANS CUT / FADE 0.5 / 1 / 2 s 9/3/0-3 and the base looks BLACK / TEST / PIXEL MAP / VORONOI beside them 9/3/4-7 (0-3). Right deck: PPT SIDES / BACK / SIDES + BACK / CEILING / OFF 9/0/8-12 (`/mata/ppt 0-4`), the darkening in four levels AVISO 15 / 30 / 50 / 70 9/1/8-11 (`/mata/pip 2`, `0`, `3`, `4`) and AVISO OFF 9/1/12 (`/mata/pip 1`), each lit from `/mata/state/pip` (REMOTE STATE v31: the level's own value while it is on, red; 1 = off, white), clip readout 9/0/15 (the film's time left at cue 05 VIDEO; skips the darkening since v30), CANCEL 9/3/12, TAKE 9/3/13, page-name key 9/3/15 (opens MENU). No `/mata/go` key on purpose (a cold cue freezes the master up to 7 s). Keys are copies of page 12's by kind; lights set for project `disney`. `corporate-show/references/disney-2026.md`, "Deck" | `smode-shows/tools/master/disney_deck.py <url>` (reads nothing from the master; run again at any time) |
| 12 | OURIBANK | The Ouribank production (`ouribank.project`, since 2026-12-03), FIXED indices: BLACK / TEST / PIXEL MAP / VORONOI 12/0/0-3 (`/mata/show 0-3`), FUNDO 12/1/0 (`/mata/show 4`), TRANS CUT / FADE 0.5 / 1 / 2 s 12/3/0-3, PPT SIDES / BACK / SIDES + BACK / CEILING / OFF 12/0/8-12, the overlays BRUTO / LETTERING / MENSAGENS / PALAVRAS / BUSSOLA 12/1/8-12 (`/mata/pip 0-4`), PESADO BACK / PESADO SIDES 12/2/8-9 (`/mata/pip 5-6`), PIP OFF 12/2/11 (`/mata/pip 7`), clip readout 12/0/15, CANCEL 12/3/12, TAKE 12/3/13, page-name key 12/3/15 (opens MENU). Keys are copies of page 9's by kind (page 9 is its template, and page 12 is page 9's: do not remove either); lights set for project `ouribank`. `corporate-show/references/ouribank-2026.md` | `smode-shows/tools/master/ouribank_deck.py <url>` (reads nothing from the master; run again at any time) |

Custom variables (`$(custom:...)`), pushed by the Smode master's REMOTE STATE (v32 since 2026-12-04; v29 from 2026-11-26) over the raw
UDP API (16759) only, each on change (the readouts at up to 30 Hz) and all again every 5 s: `smode_look`, `smode_next`,
`smode_ppt`, `smode_trans`, `smode_clip`, `smode_time`, `smode_clip_pos`, `smode_clip_len`, `smode_clip_pct`,
`smode_pip` (in disney.project "AVISO 15" / "AVISO 30" / "AVISO 50" / "AVISO 70" while that darkening is on, else `-`), `smode_pip_pos`, `smode_pip_len`, `smode_pip_pct`, `smode_project` (the project open on the master,
`casamento`; empty = not known yet), `smode_rs_ver` (`32 5/5` = all five Smode servers run the same REMOTE STATE file,
else which server runs what); and `room_phones` (ON / OFF, from room-remote). In disney.project REMOTE STATE also sends `smode_logo` (ON / OFF / `-` = no logo scene; created on NUC-01 on 2026-12-04, not on NUC-02). The Apple production's BEAT TALLY and SIDE LOGO send their own the same way: `smode_bpm`, `smode_beat`, `smode_beatlen`, `smode_beatmode`, `smode_beatclip`, `smode_dancerclip`, `smode_dl` / `smode_db` / `smode_dr` / `smode_dlf` / `smode_drf` (each dancer position ON / OFF; dlf / drf made by `apple_scroll_page.py` on 2026-12-02), `smode_bgwalls` (ALL 3 / SIDES) and `smode_bgpip` (the PIP item a background loop key fires: 13 / 14, 15 while BG BACK FULL is on; both made 2026-12-02 19:00), `smode_bgfull` (ON / OFF; made 2026-12-02 22:4x), `smode_pipitem`, `smode_logopulse`. That API never creates a variable and
rejects an empty value: every variable must exist on each Companion first (a no-value state arrives as `-`). Do
not set them by hand during a show. The master sends to NUC-01, NUC-02 and the notebook (2.0.0.10 and its NetBird
address), all listed in one place in REMOTE STATE (`rs_COMPANIONS`).

## How the pages are built

- **System pages** (SYSTEM's PHONES and LOCK ALL, LOCK, LOCKCTL, the SYSTEM names):
  `node C:/Projetos/MATA/smode-shows/tools/deck_system.mjs <companion url>`. It writes only its
  own keys, sets every surface group's start-up page to MENU (`use_last_page: false`) and LOCKCTL 6/0/1 to MENU, can
  be run again at any time, and creates the `desklock` connection when missing. Run it on both NUCs. A new production
  needs no run of it: no show page is the home page.
- **The show page**: the production's own script, which writes one page only (the wedding's page 4:
  `smode-shows/tools/master/casamento_deck.py <url> --page 4`; the upscale test's page 7: `upscale_deck.py <url>`; the Apple event's scroll page (pages 8, 10 and 11): `apple_scroll_page.py <url>`; DISNEY's page 9: `disney_deck.py <url>`; Ouribank's page 12: `ouribank_deck.py <url>`). A generated corporate deck
  (`smode-shows/tools/make_companion_xl.py`) is replayed one page at a time:
  `node scripts/replay.mjs <file.companionconfig> --url <companion> --pages <n>`.
- **Never replay a whole generated file over a NUC**: without `--pages`, `replay.mjs` clears every page the file
  names. (The old `deck_replay.sh`, which did that and removed the other pages, is gone.)
- **Making one Companion a copy of another** (how NUC-02 was built): save a full export
  (`curl -o x.companionconfig "http://<source>/int/export/full?format=json"`), create the connections with the same
  labels on the target, replace the source's emulator id with the target's in the file, `replay.mjs` it, then run
  `deck_system.mjs`. Compare afterwards by exporting both and diffing the pages (ids aside).

What `replay.mjs` does not carry: style properties that are expressions (a background colour that follows a
variable), key notes, hold groups, and anything but step 0's press actions. It also leaves Companion's default
page-up / number / down keys on pages it had to create. `deck_system.mjs` covers the system keys that need those.

## The decks lock with the desks (desklock, `tools/desk-lock`)

desklock is the workspace's desk lock on NUC-01, NUC-02, PARSEC-01 and PARSEC-05 (all on 0.5.0). On a machine with
Stream Decks it also locks the decks; its README is the reference. What matters for Companion work:

- When NUC-01's desk locks, desklock presses LOCKCTL 6/0/0 (the decks go to the empty LOCK page, so no key fires
  anything), opens the decks beside Companion and draws the logo and the PIN pad on them itself. When the lock
  ends it presses 6/0/1, which sends the decks to MENU, and Companion redraws its keys. The key positions are in
  `desklock.ini` on NUC-01 and NUC-02 (`deck_lock_press = 6/0/0`, `deck_unlock_press = 6/0/1`): if LOCKCTL moves,
  change them there too. Which page the decks unlock on is 6/0/1's action, not desklock's.
- The bottom-right key of a locked deck opens the PIN pad. A PIN typed on a deck unlocks every desk; a PIN typed
  on a keyboard unlocks that desk only.
- LOCK ALL (SYSTEM 3/3/0) must be held for 1 s (a hold group that runs while held). It sends `/desklock/lock` to
  the `desklock` connection; desklock locks the four desks and the decks.
- Companion cannot animate a picture across keys itself: measured on 5.1.2, a key with one animated element
  redraws under 5 times a second, a page of 28 animated keys 0.7 times. That is why the lock picture is drawn by
  desklock, not by a Companion page.

## House rules

- **The decks unlock and start on MENU; no show page is the home page** (Gabriel, 2026-11-30: "it should always
  unlock in the system page. then the operator can select from the menu where he wants to go"; the start-up page
  too, so a deck never comes up on an old production's page and fires that show's indices). The operator picks
  the show page from MENU. A new production adds its MENU key and changes neither 6/0/1 nor the start-up pages.
- Experiments go on a scratch page at the end, on NUC-02 or the notebook, removed afterwards. NUC-01 is the show.
- Do not press show keys to "test": they fire OSC at the Smode master and the H20. LOCK ALL locks four desks.
- Do not edit LOCK or LOCKCTL by hand, and do not insert or remove a page before page 6 without updating the
  MENU keys, the LOCKCTL keys and `desklock.ini`.
- Text follows the workspace rules: no vendor names in key text unless the key controls that device; keep the
  colour language (dark grey `2500134` background, off-white `11579568` text for looks).
- Before a change on NUC-01, save a full export (the URL above) next to your work; it is the undo.

## Things the MCP tools cannot do

Use Companion's own API through `node scripts/trpc.mjs <url> query|mutate|watch <procedure> ['<json>']`:

| Need | Procedure |
|---|---|
| Read or change a setting (protocols, decoration, grid) | `userConfig.getConfig` (query), `userConfig.setConfigKeys {values:{...}}` |
| Add a connection, set its config | `instances.connections.add {module:{type}, label, versionId}` (answers the id), `instances.connections.setConfig {connectionId, label, config}` |
| Read a connection's config | `instances.connections.watchEdit {connectionId}` (watch) |
| A hold group on a key | `controls.actionSets.add {controlId, stepId:"0"}` (creates set 1000), `.rename`, `.setRunWhileHeld`; then `add_action` with `setId: 1000` |
| A key's rendered picture | `preview.graphics.location {location:{pageNumber,row,column}, size:{width:96,height:96}}` (subscription, PNG data URL) |
| Fire a hold from a test | HTTP `POST /api/location/<p>/<r>/<c>/down`, wait, then `/up` (`/press` is a tap) |

## Smode Compose on the NUCs (editor stations; since 2026-11-25)

Gabriel (2026-11-25): "smode compose is supposed to be installed in the nucs configured to connect as editors and
operators of the parsecs". State on both NUCs:

- **Where:** `C:\Smode Compose\R15-15.12.63359d32eb\Smode.exe`, one folder per version (older ones stay for
  rollback), Start menu shortcut `Smode > Smode Compose R15-15.12.63359d32eb`. Zip and installers in
  `C:\smode_install\` (`r15-12\` zip, `CodeMeterRuntime64.msi` 8.40d, `nuc_compose_install.ps1`,
  `nuc_codemeter_install.ps1`, `nuc_compose_start.ps1`, `nuc_desk_grab.ps1`, `interactive-task.ps1`; the sources
  are in `C:\Projetos\MATA\smode_install\` on the notebook, not in a repository). No Launcher and no SmodeBoot on the NUCs: on
  a station they would start Smode at every logon and want a 10.0.0.x address. Nothing Smode starts at logon.
- **Next version:** copy the zip to `C:\smode_install\<release>\` and run
  `powershell -NoProfile -ExecutionPolicy Bypass -File C:\smode_install\nuc_compose_install.ps1 -Zip <zip>`: it
  unpacks at Idle priority beside the others, adds a shortcut and pins Smode Net (it starts nothing).
- **Smode Net binding:** `C:\ProgramData\SmodeTech\SmodeNet\SmodeNet.configuration` =
  `smodeNetLocalIp = "2.0.0.31"` / `"2.0.0.32"` (the venue NIC; "Any" could pick the NetBird tunnel). Change it if a
  NUC ever gets a 10.0.0.x leg.
- **Licence:** each NUC has a CodeMeter stick plugged in: NUC-01 container 3-8252365, NUC-02 3-8252366, each
  "SMODE TECH" with "Smode Compose - Basic" (plus Video Export 4K, Video IO, Universe), valid until 2027-11-18.
  CodeMeter Runtime 8.40d installed on both 2026-11-25 (`nuc_codemeter_install.ps1`, msiexec exit 0, no reboot):
  services `CodeMeter.exe` and `CmWebAdmin.exe` (automatic, localhost 22350/22352) and the `CodeMeterCC` tray. List
  the licences with `"C:\Program Files\CodeMeter\Runtime\bin\cmu32.exe" --list-content`.
- **Compose 15.12 does not run on the NUCs' Intel Iris Xe (2026-11-25):** it crashes about 4 s into start-up,
  as its interface client starts drawing, with an ACCESS_VIOLATION in `igvk64.dll` (Intel's Vulkan driver), called
  from the same `Smode.exe` code each time. Tried on NUC-02: Intel's OEM driver 31.0.101.3222 (2022, the one in use,
  `oem57.inf`; NUC-01 `oem60.inf`): crash at `igvk64.dll+0xA5ABD4`; the same with the Vulkan drivers hidden from the
  process (`VK_LOADER_DRIVERS_DISABLE=*`, `nuc_compose_start.ps1 -NoVulkan`); Intel 32.0.101.7088 (2026-06-17,
  staged in both driver stores, `oem4.inf` / `oem22.inf`), forced on with Gabriel's OK: crash at `igvk64.dll+0xF41AA`.
  NUC-02 was put back on 31.0.101.3222 (both NUCs equal again). Smode's requirements say "Intel, Matrox or other GPU
  are not supported"; no Smode-specific report was found online. Dumps in `%APPDATA%\Smode Compose\dumps` on NUC-02
  (read with Python `minidump`). `C:\smode_install\nuc_gpu_driver.ps1` shows the driver and switches between the
  staged packages (`-Version <x>`, newdev.dll forced update, no reboot was asked; the screen blanks a few seconds and
  Companion's GPU helper process restarts). Start Compose for a test in the console session with
  `interactive-task.ps1 -Name compose-start-once -File C:\smode_install\nuc_compose_start.ps1`.
- **What "editor" and "operator" mean in Smode:** no such roles or rights exist. A Compose connects to a running
  Smode Live engine from its NETWORK menu (remote connection) and then edits that engine's project and fires its
  cues like a seat at that server; its viewport comes back as NDI and is off while the server is On Air. The only
  brake is the UI Lock (Preferences > Application, optional password; whether it binds a remote editor is not
  documented). No topology change in the project is needed for a remote connection.
- **The NUCs cannot reach Smode Net (read 2026-11-25 on 15.12):** the servers' Smode (TCP/UDP 5186, UDP 1664)
  and Launchers (1911) listen on `10.0.0.1x` only: `smodeNetLocalIp` in SmodeNet.configuration wins over the
  engine's `listeningAddress 0.0.0.0`. The 10.0.0.0/24 network is the CRS518's `bridge` (sfp28-1..5 = the parsecs'
  25G links, 10.0.0.1/24); the NUCs sit on 2.0.0.x behind sfp28-16. From NUC-02, TCP 5186 to 2.0.0.15, 2.0.0.11 and
  10.0.0.15: no connect. Ways in (none applied, all Gabriel's call): a second NIC per NUC (USB / Thunderbolt) on a
  free CRS518 port (sfp28-6..12, 14) added to `bridge`, 10.0.0.31 / .32 static without gateway, then
  SmodeNet.configuration pinned to it (the documented same-subnet setup; discovery works); or routing through the
  CRS (needs a route back to the NUCs on every parsec's 25G NIC, Windows answers from 10.0.0.1x only by that NIC;
  no discovery across it; CPU-routed on the CRS). Rebinding the servers to "Any" made the Launchers flap (2026-11-05).
- **On hold since 2026-11-26** (Gabriel: "lets put a hold on compose now"): nothing more on the NUCs for Compose
  (no Launcher, no driver change, no support note) until he comes back to it; what is installed stays.
- **On the notebook (since 2026-11-27):** Compose 15.12 in `C:\Smode Compose\R15-15.12.63359d32eb\` (unpacked
  from `smode_install\r15-12\`, same layout as the NUCs), Start menu shortcut per user (`Smode > Smode Compose
  R15-15.12.63359d32eb`), Windows graphics preference set to the RTX 3060 (`HKCU\Software\Microsoft\DirectX\
  UserGpuPreferences`, `GpuPreference=2;`). It starts and runs on the RTX (first start 2026-11-27 09:24; user data
  in `%APPDATA%\Smode Compose`). Licence: NUC-01's stick 3-8252365 was plugged into the notebook that day, so NUC-01
  has no Compose licence while it is there. SmodeNet.configuration on the notebook is `void` (Any; written by the
  Net Configurator 2026-11-27 09:44): the notebook moves between networks; pin it to 2.0.0.10 only for a session
  against the servers. Nothing starts at logon. Compose has "Connect to Smode Server custom address" (NETWORK menu):
  type the server's address and port 5186, no discovery needed.
- **Smode Launcher on the notebook (2026-11-27), controller only:** 15.11 (the parsecs' Launcher version) unpacked
  with 7-Zip from `smode_install\Smode Launcher-R15-15.11.9960fb0d46-win64.exe` to `C:\Smode Launcher\R15-15.11.
  9960fb0d46\` (bundled CodeMeter and vcredist installers removed), Start menu shortcut `Smode > Smode Launcher
  R15-15.11.9960fb0d46`. Not installed: no SmodeBoot service, no `C:\Smode` version store, nothing at logon. It starts
  and listens on 0.0.0.0:1911 but finds only itself: the Launcher has no add-by-address (its binaries create peers
  only from discovery alive packets; the docs describe discovery only), and the parsecs' Launchers broadcast on
  10.0.0.x, which does not cross the router (the smode-remote NAT only carries unicast). It will list the parsecs
  only from a 10.0.0.x address on the same L2 (a second NIC on a free CRS port in `bridge`); until then use
  parsec05's Launcher.
- **Open (2026-11-25):** Compose has not run on either NUC yet (the crash above; Smode lists Intel GPUs as
  unsupported). The parsecs run Live 15.12 since 2026-11-25 18:20, the same build as the NUCs' Compose. A Compose
  session on NUC-01 shares the desk with the decks: try NUC-02 first.

## Updating Companion on a NUC

Done on NUC-02 on 2026-11-19 (5.0.5 to 5.1.2): download the installer from Bitfocus on the NUC itself (ask Gabriel
first), check its signature (Bitfocus AS), copy `%APPDATA%\companion` aside, stop Companion's processes by id, run
the installer with `/S`, start Companion again in the desktop session, check the version and the pages. The
installer and the backup of that update are in `C:\companion_install` on NUC-02. Keep both NUCs on the same version.
After a Companion update, audit the tools first (`docs/COMPANION-API.md`).
