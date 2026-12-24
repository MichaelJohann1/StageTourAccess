# StageTourAccess

StageTourAccess is a screen reader mod for Stage Tour, the rhythm game by RedOctane Games. Your
screen reader reads every menu, and you can play songs by ear: each note or pad makes its own sound
just before you need to hit it. Guitar, bass, drums, arcade pads and vocals all work.

It reads the Tour (crowd goals, bosses, the lounge and the store), song and Tour results, the level-up
screen, and the Collection and Appearance menus, where it describes how each cosmetic looks. Every
hint names the buttons of the device in your hands: keyboard, Xbox controller, guitar or drums.

StageTourAccess is closed source. This repository holds only this read me and the releases, not the
code. The changelog, the licence and the third-party licences come in the release zip.

## Installing

StageTourAccess has only been tested with the Steam version of Stage Tour, and these steps are for
that version.

1. Download `StageTourAccess-<version>.zip` from the
   [latest release](https://github.com/MichaelJohann1/StageTourAccess/releases/latest).
2. Open the game folder: in Steam, right-click Stage Tour in your library, choose Manage, then Browse
   local files. It is the folder with `StageTour.exe` in it.
3. Extract everything in the zip into that folder. Say yes if Windows asks to merge folders.
4. Start the game as usual.

On another PC store: find the game folder that holds `UnityPlayer.dll`, extract the mod files there
and start the game. It may work, but it has not been tested.

The first start after installing takes a minute or two, with no speech. The mod loader is setting
itself up and needs an internet connection for this one time. Later starts are normal.

Speech goes to your screen reader (NVDA, JAWS and others). Without one it falls back to Windows
speech.

## First steps

The first time you start the game it shows the Terms of Service. The document is pictures of text, so
your screen reader can't read it, and the I AGREE button stays locked until you scroll to the end. Hold
the Down arrow (or Down on your controller) until the mod says "end of document". Then the button
works.

If pressing Down takes you to the locked I AGREE button instead of scrolling, go back to the document,
click on it, then scroll down as normal.

Play the game's tutorials before you give up on it. Some of them get complicated, and that's normal.
Keep practising and it will come. That is what these games are about.

## Keys

- F1: help for the screen you are on. A controller's Select or View button does the same.
- F2: the mod's settings: accessibility presets (Default, Follow the Music, One Ear, Karaoke), cue timing, the held note volume, a volume for each sound, spoken stage events (lighting, moods, sing-alongs; they follow the song speed and only your Practice section), and more. Each setting's description is read after it; turn Read Descriptions off to skip them.
- F3: in a song, the crowd goals.

In the game's menus, Enter selects, 2 goes back and Escape opens your player menu. On a controller,
the game's own buttons work as usual.

## Friend codes

In Friends, choose Add Friend and select the code box. Up and Down choose a digit, and Enter or A adds
it. Backspace, or X on Xbox, erases the last digit. You can also type the number keys or paste a code
with Ctrl+V. After 8 digits you land on Send Friend Request, which reads the whole code first.

## Uninstalling

Delete `winhttp.dll` from the game folder. That turns the mod off. To remove it completely, also
delete the `BepInEx` and `dotnet` folders, `doorstop_config.ini`, `.doorstop_version`,
`UniversalSpeech.dll` and `nvdaControllerClient.dll`.

The mod's settings are in `BepInEx\config\StageTourAccess.cfg`.

## Getting help

If something doesn't work, or you're stuck, join [this Discord server](https://discord.gg/p3PZwVSJVu)
and post in the stage-tour-access-support channel.

You must attach the mod's log to your message. Without it, it is very difficult to help you.

This support is for the mod. If your question is about the game itself and Google or your AI
assistant of choice could easily answer it, I will most likely not help you with it, unless it is
directly related to the mod.

### Where the logs are

In the game folder, open `BepInEx`, then `StageTourAccess logs`. It holds the logs of your last 10
games. Each file is named after the date and time the game started, year first:
`StageTourAccess 2026-12-13 15-57-52.log` is from 13 December 2026 at 15:57.

### Sending the log

1. Close Stage Tour, so the log is complete.
2. Open the `StageTourAccess logs` folder.
3. Send the file whose date and time match the game where it happened. The newest file is the last
   game you played.
4. Attach the file to your message in the stage-tour-access-support channel (the plus button next to the message box, or drag the file in),
   and say what you were doing and what went wrong.

## Licence

StageTourAccess is closed source and will stay that way. You may download it from the official
releases and use it. You may not modify, decompile, redistribute or rehost it. The author may
withdraw it at any time. The full terms are in `LICENSE.txt` in the release zip.

The mod comes with third-party parts (BepInEx, the .NET runtime, UniversalSpeech and others), each
under its own licence. They are listed in `licenses/THIRD-PARTY-NOTICES.txt` in the release zip, with their licence
texts in the same folder.

StageTourAccess is an unofficial fan mod. It is not made or endorsed by RedOctane Games. Stage Tour
and its songs belong to their owners.

Copyright (C) 2026 Michael Johann

## Made with AI

Claude, Anthropic's AI model, wrote these with Claude Code:

- All the source code of the mod and its build scripts.
- Everything the mod says: the help, the hints, the cosmetic descriptions and the messages.
- `README.md`, `README.html`, `CHANGELOG.md`, `LICENSE.txt` and `licenses/THIRD-PARTY-NOTICES.txt`.

The other files in `licenses` are the third-party licences, unchanged; they were not written by AI.

Michael Johann directs the work, plays and tests every change by ear with a screen reader, and
decides what ships. There will be the odd mistake, so please report any you find on Discord.
