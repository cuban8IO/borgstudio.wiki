**BorgStudio** is a desktop app for [BorgBackup](https://www.borgbackup.org/): it creates and uploads backups, cleans
up old archives, runs them on a schedule, tells you when something needs you, shows how full your storage gets, and
lets you browse, search, mount and restore archives – without the command line. It runs on Windows, macOS and Linux; on
Windows it uses borg inside WSL.

![BorgStudio's overview of all repositories](images/dashboard.png)

## Where to start

1. [Installation](Installation) – download BorgStudio and install borg.
2. [Getting started](Getting-Started) – your first repository and your first backup in five minutes.

## Using BorgStudio

| Page | What it covers |
|---|---|
| [Repositories](Repositories) | Local folders, SSH servers and Hetzner Storage Boxes; passphrases; the repository key |
| [Backup jobs](Backup-Jobs) | What to back up, what to leave out, compression, running a backup |
| [Schedules](Schedules) | Daily, weekdays, every few hours; the system's task scheduler or BorgStudio in the background |
| [Notifications](Notifications) | System notification, e-mail, webhook; full storage, overdue jobs, daily summary |
| [Statistics](Statistics) | All repositories at a glance, storage forecast, the statistics of a repository |
| [Cleaning up](Cleaning-Up) | Keeping daily/weekly/monthly archives, freeing space |
| [Archives](Archives) | The archive list, the archive browser, searching all archives, versions of a file |
| [Restoring files](Restoring-Files) | Into a folder or back to the original place |
| [Mounting archives](Mounting-Archives) | An archive as a read-only folder in Explorer, Finder or your file manager |
| [Security](Security) | App lock with a PIN, the vault, the system keychain, SSH keys |
| [Settings and updates](Settings-and-Updates) | Language, automatic lock, updates |
| [Incoming webhook](Incoming-Webhook) | Starting jobs from other programs over HTTP |
| [Moving to another computer](Moving-to-Another-Computer) | Exporting and importing all settings |
| [Troubleshooting](Troubleshooting) | Common problems and where BorgStudio keeps its files |
| [Plugins](Plugins) | Adding your own repository providers |

## Good to know

- BorgStudio uses borg's normal repositories: everything it creates also works with the `borg` command line and
  other borg tools, and existing repositories can be connected.
- Passphrases and keys never leave your computer unencrypted. Without the passphrase **and** (for keyfile
  repositories) the key, a backup cannot be restored – keep both safe.
- The UI is in English and German.
- BorgStudio is free and open source under the [MIT License](https://github.com/cuban8IO/borgstudio/blob/main/LICENSE); the
  [product page](https://borgstudio.cuban8io.net/) shows what it does at a glance.

## No warranty

BorgStudio is free and provided **without any warranty**, as far as the law allows. A backup is only as good as its
restore: [restore some files](Restoring-Files) from your backups now and then, and keep the passphrase and the
repository key safe – without them nobody can restore your data.
