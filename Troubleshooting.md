## borg is not found

- Check that `borg --version` works in a terminal (on Windows: in your WSL distribution).
- BorgStudio looks on `PATH`, in the usual install locations (e.g. Homebrew) and, on Windows, in the default WSL
  distribution. Click **Check again** after installing.
- borg older than 1.2 and borg 2 (beta) are not supported.

## WSL does not start (Windows)

After `wsl --install` a restart is often needed. Check with `wsl -l -v` that a distribution (e.g. Ubuntu) is installed
and runs as WSL 2.

## "Host key verification failed" / the server's key changed

BorgStudio only connects to servers whose host key you confirmed. If the server was reinstalled, its key changed:
check with the server's administrator, then remove the server's line from `ssh/known_hosts` in the
[data folder](#where-borgstudio-keeps-its-files) and connect again to confirm the new key.

## The repository is locked

borg allows one writing process per repository. A backup fails with a lock error when

- an archive of the repository is [mounted](Mounting-Archives) – BorgStudio asks to unmount first,
- another computer or a `borg` command line process is using the repository,
- a crashed borg left a stale lock. If you are sure nothing else uses the repository, click **Release lock …** in the
  repository's overview (see [Releasing a lock](Repositories#releasing-a-lock)).

## Mounting does not work

- Windows: see [the one-time WSL setting](Mounting-Archives#windows-one-time-setting-in-wsl).
- macOS: macFUSE must be installed.
- "No FUSE support": install borg with FUSE support (the `borgbackup` packages of the distributions have it).

## An update failed

The old version keeps running and the status bar says why. `updates/update.log` in the data folder has the details.
You can always download the new version from the [releases page](https://github.com/cuban8IO/borgstudio/releases) and
replace the files by hand.

## Where BorgStudio keeps its files

The data folder is

| System | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\BorgStudio` |
| macOS | `~/Library/Application Support/BorgStudio` |
| Linux | `~/.local/share/BorgStudio` |

| File / folder | Contents |
|---|---|
| `repositories.json` | repositories (names and locations, never passphrases) |
| `jobs.json` | backup jobs and the outcome of their last run |
| `settings.json` | settings |
| `vault.json` | the vault (encrypted with your PIN) |
| `archives/` | cached archive lists and file lists (encrypted with the vault's key when a PIN is set up); safe to delete |
| `durations.json` | how long operations took, for the remaining-time estimates |
| `ssh/` | confirmed server host keys; temporary key files during borg calls |
| `plugins/` | external [plugins](Plugins) |
| `updates/` | a downloaded update and `update.log` |
| `logs/` | `scheduled.log` (runs without window, the daily check), `notifications.log` (what was sent, what failed) |
| `history/` | the last 100 runs of each job |
| `storage.json`, `storage-history/` | the last storage measurement and one per day, for the [forecast](Statistics) |
| `notifications/` | which problems were reported already, the daily check |

## A scheduled backup did not run

- Look at the job's last run and at `logs/scheduled.log`: a run that could not start says why (disk not connected,
  passphrase missing, vault not open for scheduled runs …).
- With the task scheduler, runs only happen while you are logged in. On Windows the tasks are in the Task Scheduler
  in the folder *BorgStudio*.
- In the background, BorgStudio must be running (icon in the notification area) and the schedules not paused.

## Notifications do not arrive

- Use **Test** next to the channel: it shows the error right there.
- On Windows the system notifications need the *BorgStudio* shortcut in the start menu, which BorgStudio creates itself;
  *Focus assist / Do not disturb* keeps them in the notification center.
- On Linux `notify-send` (package `libnotify-bin`) or `gdbus` must be installed.
- Errors of earlier sends are in `logs/notifications.log`.

## Reporting a problem

Open an [issue](https://github.com/cuban8IO/borgstudio/issues) with your system, the BorgStudio version (window
title), the borg version (status bar) and what happened. Never include passphrases, keys or the contents of
`vault.json`.
