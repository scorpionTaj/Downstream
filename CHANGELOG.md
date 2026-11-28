# Changelog

All notable changes to Downstream. The newest version is first. Downstream shows this list in Settings › About and after an update.

## [1.3.4] - 2026-11-28

### Added
- Videos can prefer HDR when available, and the Add Download window reports when yt-dlp found no HDR formats.

## [1.3.3] - 2026-11-16

### Fixed
- Settings in the menu bar popover opens the Settings window in front, even when Downstream's window is closed or another app is in front. It could open behind other windows, or not show at all.

## [1.3.2] - 2026-11-16

### Added
- Settings › General › "When a download fails": choose how many times a download tries again by itself (0 to 10) and how long the first wait is. Each wait is five times longer than the one before, up to 10 minutes.
- A playlist where some items failed has a Retry button that fetches only the missing items. Its row says "18 of 20 saved", and History lists the items that couldn't be downloaded under Failed.
- When the Mac wakes from sleep, downloads that were running start again from what they have.

### Improved
- A download waiting to try again, or waiting for the network, no longer takes one of the download slots: the next download in the queue runs meanwhile.
- Subtitles that were refused are tried again 15 seconds, 2 minutes and 10 minutes after the video is saved, for playlists too, and are now put inside the video. They're saved as a separate file only if that isn't possible.
- Stalled downloads are noticed with aria2 and during conversion too, not only with yt-dlp's own downloader.
- After a crash, Downstream waits until the yt-dlp left behind is really gone before restoring its download.

### Fixed
- A disk without enough room pauses the download ("Paused · not enough disk space") instead of failing it — before it starts, as soon as the file turns out bigger than the space left, or if the disk fills up anyway. Resume once there's room.
- "Paused · the download folder isn't available" is still shown after quitting and reopening Downstream.

## [1.3.0] - 2026-11-16

### Added
- Downloads try again by themselves. A temporary failure — the site throttling ("429"), a server error, a dropped connection — is retried after 5 seconds, 30 seconds and 2 minutes; the row says "Trying again (2 of 3)…". Permanent errors still fail straight away.
- With no internet connection, a download waits ("Waiting for the network…") and carries on when the connection is back, instead of failing.
- A download that stops making progress for five minutes is restarted from where it was.
- The Mac no longer falls asleep in the middle of a download.
- Settings › General: "Continue unfinished downloads when Downstream opens". Off by default: they come back paused, as before.
- Failed downloads stay in the list after you quit, with their log, so you can still read why and retry.
- Subtitles that were refused get a second try once the video is saved. If it works they're saved as a file next to the video ("Subtitles in a separate file"). History remembers when a video has none.
- A playlist where some items fail is no longer marked failed as a whole: it's complete, and the row says how many items failed.

### Improved
- Common errors are explained in plain words with what to do — sign-in required, not available in your country, unavailable or private video, full disk, unsupported link, outdated yt-dlp. yt-dlp's own message stays in the log.
- yt-dlp waits a little longer between its own connection retries instead of retrying back to back.

### Fixed
- If the download folder is gone (a drive was unplugged), the download pauses and says so instead of failing. Resume it once the drive is back.
- A download no longer starts on a disk that's almost full; it says how much space is left.
- After a crash, a yt-dlp left running by the old session is stopped before its download is restored, so the two can't write the same file.

## [1.2.4] - 2026-11-16

### Fixed
- A video no longer fails when YouTube refuses the subtitle request ("HTTP Error 429: Too Many Requests"). It downloads without subtitles and its row says "Subtitles unavailable".

## [1.2.3] - 2026-11-06

### Improved
- The working bar — starting a download, converting, embedding, installing an update — is clearer: the whole bar is more strongly tinted and the moving shine is brighter, so it can't be mistaken for a partial bar. The shine still sweeps the full width from edge to edge.

## [1.2.2] - 2026-11-06

### Fixed
- Failed downloads are now kept in History, so the Failed filter and "Try again" work; they used to vanish when the app quit.
- Editing the link while the Add Download sheet was still fetching could start a download with the previous video's details. The stale fetch is now cancelled.
- Quitting while a download runs now waits (up to a few seconds) for yt-dlp to stop, so nothing keeps running after the app is gone and resuming can't collide with a leftover process.
- A video link that carries a `&list=` parameter downloads just that video again, not the whole playlist.
- Adding the same link into the same folder twice is refused — two downloads would write the same files. The sheet says the link is already downloading.
- "Update yt-dlp Now" waits for running downloads to finish instead of replacing yt-dlp underneath them.
- Cancelling an aria2 download now removes its partial files and control file (nothing was cleaned up before, since aria2 reports no file names).
- Cancelling a download only deletes yt-dlp's own partial files now; your own files sharing the video's name (`.nfo`, `.txt`, `.json`…) are left alone.
- An update whose release ships no checksum is refused instead of installed with only a signature check.
- A failed update says so when the old version had to be left in the Trash.
- A version heading like `1.2.2-beta` no longer breaks the "What's New" parser.
- History survives a corrupted file: two unsalvageable saves in the same second no longer destroy each other's backup.
- Relaunching after an update can no longer hang on a stalled quit, and says so when it can't relaunch.

### Improved
- Tool checks (yt-dlp, ffmpeg, aria2) run in parallel, so "Check again" is up to three times faster.
- A tool path that points to a folder is rejected instead of failing confusingly later.
- A GitHub rate limit or other HTTP error now says what happened instead of a generic network error.
- One damaged format in a video's metadata no longer hides the rest of the quality list.
- The build is warning-free and CI fails on any new warning.

## [1.2.1] - 2026-11-06

### Fixed
- Steps without a percentage (starting, converting, embedding, installing an update) now fill the whole bar with a moving shine. The old short sliding stripe looked like the bar was stuck at 25%.

## [1.2.0] - 2026-11-06

### Added
- Welcome guide the first time you open Downstream (Help › Welcome Guide shows it again).
- Choose what ⌘Q does: quit, or keep Downstream running in the menu bar to finish your downloads. "Remember my choice" saves it, and Settings › General changes it.
- Reorganized Settings: General, Downloads, Advanced and About, in the sunset design.
- Appearance (system, light or dark) and language (English, French, Arabic) in Settings › General.
- Changelog in Settings › About, and "What's New" after an update.

### Fixed
- The update progress bar now reaches the end; it could stop part-way.
- "Relaunch now" after an update now quits and reopens Downstream (it did nothing while the update window was open).

## [1.1.1] - 2026-11-06

### Fixed
- Updating from the published disk image failed its signature check.

## [1.1.0] - 2026-11-06

### Added
- Sunset redesign: colored sidebar, download cards with state chips and gradient progress, roomier screens, new icon.
- In-app updates from GitHub Releases, with a progress bar and checksum and signature checks.
- yt-dlp updates itself weekly through Homebrew.
- Failed downloads stay in History, with All, Completed and Failed tabs.
- Downloads menu, Paste Link and Download (⇧⌘V), Open Downloads Folder (⇧⌘O), ⌘1–⌘6 for each section, Help links.
- Menu bar popover: control each download, pause or resume all, recent downloads, update banner.
- French and Arabic, with right-to-left layout in Arabic.
- Designed installer disk image.

## [1.0.0] - 2026-11-06

### Added
- First release: queue with pause, resume and retry; history; presets; playlists; subtitles, SponsorBlock, cookies and aria2; menu bar mode; unfinished downloads restored after quitting.
