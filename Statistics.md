How full is the storage, when will it be full, and how are the backups doing? BorgStudio shows it for all repositories
at once and for each one in detail.

## All repositories

**All repositories** above the repository list – BorgStudio starts there:

![The overview of all repositories](images/dashboard.png)

- **Stored in total**, what **deduplication and compression save**, the **success rate** of the last 30 days and which
  storage is **full first** (orange when it is within 90 days).
- **Repositories, problems first** – each with a state, its last backup, its storage bar and when it will be full.
  Clicking one opens it.
- **Activity of all jobs** – the last 12 weeks, a square per day: green all worked, yellow with warnings, red failed or
  skipped, dark no backup. Hover a day to see it.

### The state

| | Scheduled jobs | Jobs started by hand |
|---|---|---|
| 🟢 | the last scheduled time has a successful backup | – |
| 🟡 | the last scheduled backup is missing or failed; never backed up | the last run failed |
| 🔴 | the last two scheduled backups are missing; no backup for longer than the job's overdue days | overdue days passed |

Each repository also shows three lines: **Backups**, **Integrity check** (OK, thoroughly checked, errors, overdue,
could not run, never checked – which counts as a warning once something was backed up) and **Restore test**.

A scheduled backup gets an hour to finish before its time counts as missed. Storage almost full is yellow, full is red.
Jobs started by hand only are grey (*backed up by hand only*).

## Storage of a repository

The **Overview** tab of a repository shows its storage:

![A repository's storage](images/main-overview.png)

- The bar splits the disk: **this repository** (blue), **other data** on the same disk (yellow), **free** (dark).
- How fast it grows and **when it will probably be full**, e.g. *Grows by about 11 GB a week → full probably late April
  2027 (between March and June)*.
- What deduplication and compression save.
- **Measure** measures right away; BorgStudio also measures after every backup.

How it is measured:

| Repository | Measured |
|---|---|
| Local folder | the disk's free space |
| SSH server, key may run more than borg | `df` on the server |
| SSH server or Storage Box with a key restricted to borg (the default) | the repository's size against the **capacity** you enter (repository editor → Advanced, e.g. 1000 GB for a 1 TB Storage Box) |

### The forecast

BorgStudio keeps one measurement per day (two years). The forecast is the linear trend of the last 90 days, with a
range from how much the measurements scatter. Until there are measurements on a few days, it is estimated from what the
backups of the last 30 days added minus what clean-ups freed (said below it). Further than ten years ahead is *not
foreseeable*; storage that does not grow has no date.

## Statistics tab

The **Statistics** tab of a repository:

![The statistics of a repository](images/statistics.png)

- **Storage over time** with the forecast as a dashed line up to the disk size or capacity (red).
- **What deduplication and compression save**: all archives in their original size, what the repository takes up, the
  ratios.
- **Backups**, for all jobs or one: success rate (30 days), last successful backup, average duration and newly stored
  data – and a column per backup (blue worked, yellow warnings, red failed).
- **Activity** of the repository's jobs over 12 weeks.

Hover a chart to see its values.
