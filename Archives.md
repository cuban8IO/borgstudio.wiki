Each backup is an *archive* in the repository. The **Archives** tab lists them, newest first.

![The archives of a repository](images/main-archives.png)

| Column | Meaning |
|---|---|
| Archive | name, and the backup job it comes from |
| Created | when the backup started |
| Duration | how long it took |
| Size | the size of the backed-up files |
| Own share | what only this archive takes up in the repository – what deleting it would free |
| Files | number of files |

Marks under an archive's name tell what was verified: **✓ checked** or **✓✓ thoroughly checked** when the last good
[integrity check](Repositories#integrity-check) covered it, **✗ check: errors** after a check found damage, and
**↺ restore test OK** (or failed) from a [restore test](Backup-Jobs#restore-test). Archives kept for good show **kept**,
and an archive's comment appears below its name.

Details are read for the newest 20 archives; **Load more details** reads the next ones. borg needs a while for
this (it reads all metadata of an archive), so BorgStudio caches the list: the tab opens at once and only asks borg
for archives it has not seen yet. **Refresh** reads the list again.

## The archive browser

**Open…** (or a double-click) opens an archive like a folder: a tree on the left, the files of the selected folder on
the right with size and date. Columns can be resized and sorted.

![The archive browser](images/archive-browser.png)

- **Search** finds files and folders in the whole archive – by part of the name (`invoice`) or with patterns
  (`*.pdf`, `report-202?.docx`), ignoring case.
- Tick files and folders and use **Restore selection…**, or **Restore whole archive…** – see
  [Restoring files](Restoring-Files).
- **Versions…** shows all versions of the selected file across the archives (see below).
- With borg in WSL, Windows drives show as `C:\…`.

Reading the file list of a large archive takes a while; BorgStudio shows the progress and keeps the list afterwards
(archives never change), so the next time it opens at once.

## Searching all archives

**Search all archives…** finds a file or folder in every archive of the repository: one row per path, with how many
different versions there are and in how many archives it is.

![Searching all archives](images/search.png)

Archives whose file list was never read have to be read by borg once. BorgStudio says how many and estimates how long
it takes; you can also search only the archives already read.

## Versions of a file

Double-click a hit (or **Versions…** in the browser) to see the versions of a file: one row per change of size or
date, with the archives in which it stayed the same counted together, and the stretches of archives it is missing
from (deleted, or not there yet). Any version can be restored – from the newest archive that has it.

## Comparing archives

What changed between two backups? Mark two archives (Ctrl/Shift) and click **Compare …** – or choose them in the
window, older and newer – or select one and click **Compare with previous** for the archive of the same job before it.
borg compares them (`borg diff`) and the window lists what is **new**, **changed** (with the data added and removed),
**deleted**, or changed in **metadata only** (permissions, owner, times – hidden by default).

![Comparing two archives](images/compare.png)

Filter by kind of change and search in the paths; closing the window stops borg.

## Managing archives

**Manage ▾** acts on the marked archives:

- **Rename …** – `borg rename`.
- **Comment …** – a note kept in the archive (e.g. “before the update”).
- **Keep** / **Don't keep** – puts `keep-` in front of the name, so the job's [clean-up](Cleaning-Up) no longer deletes
  it – on every computer. Kept archives still belong to their job.
- **Delete …** – `borg delete`, for good, after a confirmation naming them; then BorgStudio offers to free the space.
- **Export …** – see below.

## Exporting

**Manage ▾ → Export …** writes a whole archive as one file, **Export selection …** in the archive browser the selected
files and folders: **zip**, **tar.gz**, **tar.zst** or **tar** (by the file type you choose). The export shows its
progress and can be cancelled; nothing is left behind then. zip files cannot hold links, so links are left out and
counted; tar.zst needs `zstd` where borg runs.

## Mounting

**Mount** and **Mount all archives** make an archive (or all of them) a read-only folder – see
[Mounting archives](Mounting-Archives).
