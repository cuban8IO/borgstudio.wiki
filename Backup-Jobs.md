A backup job describes one backup: which folders go into which repository, what is left out and how it is
compressed. A repository can have several jobs (for example *Documents* and *Photos*).

![Backup jobs](images/main-jobs.png)

Each job shows its folders, what it keeps when cleaning up, and the outcome of its last run.

## Creating and editing a job

**New job…** or **Edit** opens the editor:

![The backup job editor](images/job-editor.png)

- **Name** – also the start of the archive names: `<job>-<computer>-<date and time>`, e.g.
  `Documents-laptop-2026-11-09T20:00:00`. Only archives with this computer's name are cleaned up by the job.
- **Folders to back up** – one or more folders. A folder that no longer exists is pointed out. Instead of folders a job
  can back up a **removable drive** (see below).
- **Leave out**
  - *Caches and temporary files* (Temp, browser caches, `~/.cache`)
  - *Build output and dependencies of software projects* (`node_modules`, `bin/Debug`, `obj`, `.venv`)
  - *Recycle bins*
  - *Folders marked as cache* (containing a `CACHEDIR.TAG` file)
  - file extensions (e.g. `.iso, .tmp, .log`), single folders, and your own
    [borg patterns](https://borgbackup.readthedocs.io/en/stable/usage/help.html#borg-help-patterns)
- **Compression** – `zstd,3` by default; `lz4` is faster, higher zstd levels are smaller.
- **Clean up after each backup** – see [Cleaning up](Cleaning-Up).
- **Commands** – run before and after the backup (see below).
- **Restore test** – see below.

The editor estimates how much data the job covers.

## Running a backup

Select the job and click **Back up now**. While borg runs, BorgStudio shows

- what it reads and how much is new (*deduplicated*),
- the upload speed, the elapsed and the remaining time.

**Cancel** stops borg cleanly. borg keeps a *checkpoint*: the next run does not upload the same data again.

Files borg could not read (for example because another program has them open) are listed as **warnings**; the backup
itself still succeeds.

After a successful backup the archive appears in the **Archives** tab, and – if switched on – old archives of the job
are cleaned up.

While an archive of the repository is [mounted](Mounting-Archives), a backup first asks to unmount it: borg needs the
repository's lock.

### Running tasks

The status bar shows what runs and how long it will still take – click it for the list: backups (with clean-up, check
and restore test), checks, restores, exports, searches, comparisons, downloads, queued runs and those held back by a
condition, and runs the system's task scheduler started. Each has **Show** and, where possible, **Cancel**. The windows
of longer work (archive browser, search, versions, comparison, export) leave the main window usable.

![The running tasks](images/tasks.png)

## A removable drive as the source

A job can back up a **USB stick, an external disk or a memory card** instead of folders – always the drive you chose,
under whatever letter or mount point it appears. BorgStudio recognizes it by its UUID or serial number (a drive without
one gets a hidden `.borgstudio-id` file) and runs borg in the drive's root folder, so archives hold `DCIM/…` whatever
the letter is.

- Back up **the whole drive** or chosen folders on it; system folders such as `System Volume Information` or
  `.Spotlight-V100` are always left out.
- **Ask *Back up now?* when the drive is attached** – while BorgStudio is open.
- **Eject after automatic runs**, once after the last job.
- Not attached: a backup by hand says so; a scheduled run waits for the drive and is *skipped* if it does not come.

## Commands before and after

**Commands** runs your own command before and after the backup – to dump a database, stop a VM or container, or mount
something. Choose the shell (Windows: PowerShell, cmd or WSL; Linux: sh or bash; macOS: sh, bash or zsh); several lines
are fine.

- A failed command **before** stops the backup (default) or lets it go ahead with a warning.
- The command **after** runs only after a backup that worked (default) or always – then also after a failed or
  cancelled one.
- Environment: `BORGSTUDIO_JOB`, `BORGSTUDIO_JOB_ID`, `BORGSTUDIO_REPOSITORY`, `BORGSTUDIO_SCHEDULED`; after the backup
  also `BORGSTUDIO_OUTCOME` and `BORGSTUDIO_ARCHIVE`.
- The output goes to `logs/hooks.log`; its last line appears with the run.

## Restore test

A backup is only as good as its restore. Per job, **Restore test** can

- **restore a sample** of random files into a temporary folder (removed afterwards),
- **restore a sample and compare it** byte by byte with the sources that have not changed since, or
- **read the whole archive** without writing anything.

Restore tests run together with the repository's [automatic checks](Repositories#integrity-check), when they are
switched on under **Tools → Settings → Restore test** ([Settings](Settings-and-Updates#restore-test)); **Test restore**
in the jobs tab runs one now. The job shows its last test; the archive list marks the tested archive
(**↺ restore test OK**). A failed test is critical in the overview and reported as *check errors*.

## Scheduled backups

A job can run by itself – every few minutes or hours, daily, on weekdays or monthly, also only under conditions such
as mains power: see [Schedules](Schedules). In the editor,
**Send notifications for this job** and **Report when there was no successful backup for … days** belong to
[Notifications](Notifications); **May be started by the incoming webhook** to the [Incoming webhook](Incoming-Webhook).
