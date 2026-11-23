**Tools → Settings** holds the language, the updates, who starts scheduled backups ([Schedules](Schedules)), the
[incoming webhook](Incoming-Webhook) and the app lock.

![The settings window](images/settings.png)

## Language

*System language*, *English* or *Deutsch*. Without a choice BorgStudio follows the system language and uses English
when that is neither. A new language takes effect after a restart – **Restart now** does it right away (a running
backup asks first, mounted archives are unmounted). Dates and numbers keep the system's format.

## Updates

BorgStudio looks for a new version at startup and once a day (*Look for a new version at startup and once a day*;
switch it off if you prefer). When there is one, a banner shows at the top:

![A new version is available](images/main-update-banner.png)

**Details…**, **Help → Check for updates** or **Check now…** open the update window:

![The update window](images/update.png)

**Update now**

1. downloads the package for your system, with progress and remaining time,
2. checks it against the checksums published with the release (`SHA256SUMS`) – a damaged download is refused,
3. closes BorgStudio the usual way (a running backup asks first, mounts are unmounted),
4. lets the new version copy itself over the old files and start again. The status bar then says
   *BorgStudio was updated to …*.

Only the files of the package are written – nothing else in BorgStudio's folder is touched. Every replaced file is
kept until the end and put back if anything goes wrong; the old version then starts again and says why. Between
closing and starting again a few seconds can pass (virus scanners check the new file).

The update window offers the **release page** instead when BorgStudio cannot update itself:

- it lives in a folder it may not write to (for example `C:\Program Files` or `/Applications` without rights),
- there is no package for the system,
- it is a local development build.

**Later** hides the banner until the next start. BorgStudio contacts only GitHub's public release list for this.

## Restore test

**Run restore tests with the automatic checks** (off by default) lets the repositories' automatic checks also restore
the newest archive of each job that has a [restore test](Backup-Jobs#restore-test). Limits: **a sample at most** (1 GB)
and **each file at most** (100 MB). Files whose source is unchanged – by **size and modification time**, or by **size
only** – are compared byte by byte.

## Lock and vault

PIN, automatic lock and vault: see [Security](Security).

## Help menu and About

The **Help** menu opens this guide and the [product page](https://borgstudio.cuban8io.net/), looks for updates and
shows **About BorgStudio**: the version, the "no warranty" note and links to the product page, this guide, the source
code, the legal notice, the privacy policy, the MIT license and – in the downloaded packages – the licenses of the
third-party software BorgStudio contains (`THIRD-PARTY-NOTICES.txt`, in a macOS bundle under `Contents/Resources`).

At the first start BorgStudio shows once that it comes without warranty; creating a new repository shows a short
reminder to test restoring, every time.
