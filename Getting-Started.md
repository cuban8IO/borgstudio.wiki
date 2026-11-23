From nothing to a first backup. You need BorgStudio and borg installed ([Installation](Installation)).

## 1. Add a repository

A *repository* is where borg keeps your backups: a folder on a disk or USB drive, on a server or NAS, on a Storage Box
or at BorgBase.

1. Click **Add repository** (bottom left).
2. Choose where it is, e.g. **Local folder**, **USB or external drive**, **SSH server** or **Hetzner Storage Box** (all
   kinds: [Repositories](Repositories)).

   ![Choosing where the repository is](images/add-repository.png)

3. Fill in the fields, choose **Create a new repository** (or **Connect an existing repository**) and enter a
   passphrase. Write the passphrase down – without it the backups cannot be restored.
4. Choose where BorgStudio keeps the passphrase: in its vault, in the system keychain or nowhere (asked every
   time). See [Security](Security).
5. After creating a repository, BorgStudio offers to **export the repository key**. Do it and keep the file safe,
   separate from the passphrase.

Details for each kind of repository: [Repositories](Repositories).

## 2. Create a backup job

A *backup job* says what to back up into the repository.

1. Select the repository and open the **Backup jobs** tab.
2. Click **New job…**, give it a name (it starts the archive names, e.g. `Documents-<computer>-<date>`) and add the
   folders to back up.
3. Leave out what you do not need – caches and temporary files, recycle bins and folders marked as cache are left out
   by default.
4. Optionally switch on **cleaning up** so old archives are deleted after each backup ([Cleaning up](Cleaning-Up)).

![The backup job editor](images/job-editor.png)

## 3. Back up

Select the job and click **Back up now**. BorgStudio shows what it is reading, the upload speed, the elapsed and the
remaining time. *Cancel* stops borg cleanly; a checkpoint is kept and the next run continues from there.

![Backup jobs of a repository](images/main-jobs.png)

## 4. Look at the result

The **Archives** tab lists every backup (an *archive*) with its size and what only this archive takes up in the
repository. Double-click one to browse it, or see [Archives](Archives) and [Restoring files](Restoring-Files).

## 5. Lock it down (recommended)

Set up a PIN under **Tools → Settings**: BorgStudio then starts locked and keeps passphrases and SSH keys encrypted
in its vault. See [Security](Security).
