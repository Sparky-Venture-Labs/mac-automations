# mac-automations

Two small background jobs for macOS, built on launchd and fswatch. Each one starts at login, runs quietly, and
posts a notification when it does something.

Needs macOS on Apple Silicon and [Homebrew](https://brew.sh). The installers add Homebrew's bash and fswatch if
they're missing.

## Auto-unzip downloads

Watches `~/Downloads` for new `.zip` files, extracts each one into a folder with the same name, and deletes the zip
once it's out. If that folder name is taken, it uses `name_1`, `name_2` and so on.

Before it extracts anything, it checks that:

1. the file really is a ZIP archive, not just named like one
2. its quarantine attribute isn't flagged `0081` (files with that flag are blocked)
3. the archive passes `unzip -t`
4. it won't unpack to more than 5 GB (a zip bomb guard)

A file that fails a check is left where it is and logged, with a notification for the blocked and oversized ones.
If extraction fails, the zip is kept.

```bash
cd auto-unzip-downloads && bash install.sh
```

Log: `~/Library/Logs/AutoUnzip/auto_unzip.log`

## Screenshot organizer

Watches `~/Desktop` for new screenshots and screen recordings, renames them with a timestamp, and files them by
year and month:

```
~/Documents/Screenshots/2026/June/screenshot_2026-06-19_14-45-00.png
~/Documents/Screen Recordings/2026/June/recording_2026-06-19_14-45-00.mov
```

It only moves files macOS named "Screenshot ..." (PNG) or "Screen Recording ..." (MOV or MP4). Everything else on
the Desktop is left alone.

```bash
cd screenshot-organizer && bash install.sh
```

Log: `~/Library/Logs/ScreenshotOrganizer/organizer.log`

## What the installers put where

- The watcher script goes in `~/.local/bin/`.
- A LaunchAgent plist goes in `~/Library/LaunchAgents/` and is loaded right away.
- Logs go in `~/Library/Logs/`.

The LaunchAgent labels are `com.username.auto-unzip-downloads` and `com.username.screenshot-organizer`. Change
`LABEL` at the top of each `install.sh` if you want your own.

## Check, stop, start

```bash
# Running? A number in the first column is the PID; the second is the last exit status.
launchctl list | grep com.username

# Stop
launchctl unload ~/Library/LaunchAgents/com.username.auto-unzip-downloads.plist
launchctl unload ~/Library/LaunchAgents/com.username.screenshot-organizer.plist

# Start again
launchctl load ~/Library/LaunchAgents/com.username.auto-unzip-downloads.plist
launchctl load ~/Library/LaunchAgents/com.username.screenshot-organizer.plist
```

To remove one for good, unload it, then delete its plist and its script in `~/.local/bin/`.

## License

MIT. See [LICENSE](LICENSE).

## Work and docs

- **Open work:** the [issue list](https://github.com/Sparky-Venture-Labs/mac-automations/issues) and the [Dev Tooling board](https://github.com/orgs/Sparky-Venture-Labs/projects/9). Every open issue is on the board.
- **Docs:** The docs are this README.
- **Rules for anyone changing this repo:** [ENGINEERING.md](ENGINEERING.md), including how to keep GitHub in sync.
