# TrainX system requirements

TrainX runs on one Windows PC, together with its own PostgreSQL database. TrainX Setup checks the items marked **checked** before it installs anything.

| | Required | Recommended |
|---|---|---|
| Windows | Windows 10 or Windows 11, **64-bit** (checked) | Windows 11, with updates installed |
| Rights | An administrator account to install, update, repair or remove (checked) | One Windows account per person who uses TrainX; do not share accounts |
| Disk | 1.5 GB free on the drive of the install folder (checked) | 5 GB or more, for attachments and the daily backups |
| Memory | 4 GB | 8 GB or more |
| Screen | 1024 pixels wide | 1366 × 768 or larger; 1920 × 1080 for the framework builder |
| Internet | Only for the online setup and for updates from the Help menu | — |
| Database | Nothing to prepare: Setup installs PostgreSQL 18 as the Windows service "TrainX PostgreSQL 18", reachable from this PC only. It can also use a PostgreSQL that is already installed (Setup asks for its administrator login once) | — |

## What TrainX installs

| What | Where |
|---|---|
| The TrainX app, with its own Java runtime | the install folder (default `C:\Program Files\TrainX\app`) |
| PostgreSQL 18 programs | the install folder, `pgsql` |
| The database files | `C:\ProgramData\TrainX\pgdata` (when Setup installs PostgreSQL) |
| Settings of this PC, logs, downloads | `C:\ProgramData\TrainX` |
| Attachments and backups | the folders chosen in Setup |
| A daily backup task | Windows Task Scheduler, folder "TrainX", task "Daily backup" |

Every user of the PC can start TrainX; each signs in with their own TrainX account. The settings file of the PC can be read by every Windows user of the PC, so give each person their own Windows account and keep the PC's administrator accounts to the IT person.
