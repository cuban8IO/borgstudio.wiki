BorgStudio can tell you how your backups went – those started by hand, in the background and by the task scheduler.
**Tools → Notifications…**:

![The notification settings](images/notifications.png)

## Channels

Each channel is switched on by itself, reports the events ticked for it and has a **Test** button that sends a test
message right away (also before the channel is switched on).

- **System notification** – Windows' notification center, macOS' notification center, on Linux `notify-send` (or
  `gdbus`). On Windows BorgStudio puts a *BorgStudio* shortcut into your start menu: Windows only shows notifications of
  apps that have one.
- **E-mail** over SMTP: server, port, encryption (*automatic*, STARTTLS, SSL/TLS or none for the local network), user
  name and password (empty: no login), sender, one or more recipients.
- **Webhook** – an HTTP POST:
  - *JSON* – BorgStudio's own format with all details (event, job, repository, the run's sizes and duration), for
    scripts and home automation;
  - *ntfy* – the topic's URL, e.g. `https://ntfy.sh/my-backups`;
  - *Discord*, *Slack* – the channel's webhook URL;
  - *Gotify* – your server's `/message` URL, the app token in the header `X-Gotify-Key`.

  An optional extra header carries a token (e.g. `Authorization: Bearer …`).

The SMTP password and the webhook's token are kept like passphrases: in the vault with a [PIN](Security) (scheduled
runs read them with their key), otherwise in the system keychain. They never go to `settings.json` and are part of an
[export](Moving-to-Another-Computer).

## Events

| Event | When |
|---|---|
| Failures | a backup failed – also a scheduled one that could not start |
| Skipped runs | a run did not start (e.g. the repository asks for its passphrase every time) |
| Warnings | borg finished with warnings (files it could not read) |
| Working again | the first good backup after a problem |
| Every success | every backup that worked |
| Storage almost full / full | see below |
| Overdue jobs | a job has not backed up for longer than its days (set in the job editor) |
| Check errors | an [integrity check](Repositories#integrity-check) found errors or could not run, or a [restore test](Backup-Jobs#restore-test) failed |

**Report the same problem of a job only once** (on by default) leaves out a problem that comes back unchanged until the
job works again – which is then reported as *working again*.

A single job can be left out in its editor (**Send notifications for this job**).

## Storage almost full and full

After every backup BorgStudio measures the repository's storage (see [Statistics](Statistics)).

- *Almost full*: less free than the repository's threshold (repository editor → Advanced, 10 % by default; 0 = never).
- *Full*, each rule switchable: less than 1 % free; less free than the last backups newly stored (the next one would
  hardly fit); a backup failed for lack of space (until a backup works again).

Each level is reported once, when it gets worse.

## Daily check and summary

Once a day (**Daily check at**, 08:00 by default) BorgStudio reports overdue jobs and – to channels with **Also send
the daily summary** – a summary: the backups since the last check, the storage of each repository and the overdue
jobs. On quiet days the summary comes only if **Send the summary also when everything went well** is on.

With the task scheduler the check is an entry of its own (`BorgStudio --daily-check`, made up for when the computer
was off); in the background BorgStudio runs it itself.

Sending problems never fail a backup; they go to `logs/notifications.log`.
