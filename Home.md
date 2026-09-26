# MiniGM

A small, movable, scalable GM panel for **WoW 3.3.5a on AzerothCore** — HUD buttons for the GM commands you actually use, a 1,306-location teleport directory, playerbot controls, and (since 1.2.0) a guard that makes it hard to wreck your own character by accident.

**[Latest release](https://github.com/ntorres38/MiniGM/releases/latest)** · `/mgm` in game · GPLv3

![The MiniGM panel (1.2.0)](images/hud-panel-1.2.0.png)

## Pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | Requirements, the release zip, the two ways a source install goes wrong |
| [User Guide](User-Guide) | Every button and window, tab by tab |
| [Commands](Commands) | Exactly what MiniGM sends to the server — and what it never sends |
| [Self-Bot Guard](Self-Bot-Guard) | What `maintenance`/`autogear` really do, and the 1.2.0 confirm window |
| [Teleport Data](Teleport-Data) | Where the 1,306 locations come from, repairs made, validation |
| [Architecture](Architecture) | How it works, 3.3.5a API traps |
| [Version History](Version-History) | Every release with notes and a line-by-line code diff |
| [Attribution](Attribution) | MangAdmin → TrinityAdmin → AzerothAdmin → MiniGM lineage |

## Quick install

1. Download `MiniGM-Addon-<version>.zip` from the [latest release](https://github.com/ntorres38/MiniGM/releases/latest) — the one with **Addon** in the name, not "Source code".
2. Drag the `MiniGM` folder inside it into `Interface\AddOns\`.
3. Restart the client. Type `/mgm`.

## Safety model (1.2.0)

Anything MiniGM could do to **your own** character opens one confirm window that lists every permanent change and sends nothing until you type `Accept` (case sensitive). A wrong word keeps the window open with a red error — nothing fails silently. `autogear reset` and `bis` are never sent by MiniGM at all: both destroy every equipped item first.
