# TrainX installation guide

For the IT person who installs and looks after TrainX on one Windows PC. TrainX Setup does every step on screen: you never type a password on a command line, and the people who use TrainX never see the database or its connection.

1. [Before you start](#before-you-start)
2. [Which file do I download](#which-file-do-i-download)
3. [Check the download before you run it](#check-the-download-before-you-run-it)
4. [The Windows SmartScreen warning](#the-windows-smartscreen-warning)
5. [Install TrainX](#install-trainx)
6. [The first sign-in](#the-first-sign-in)
7. [What is installed where](#what-is-installed-where)
8. [Update TrainX](#update-trainx)
9. [Repair TrainX](#repair-trainx)
10. [Remove TrainX](#remove-trainx)
11. [Backup and restore](#backup-and-restore)
12. [When TrainX does not start](#when-trainx-does-not-start)
13. [When TrainX Setup stops with an error](#when-trainx-setup-stops-with-an-error)
14. [What a release contains](#what-a-release-contains)

## Before you start

- Read the [system requirements](system-requirements.md). Setup checks Windows 64-bit, administrator rights and 1.5 GB of free disk itself, on its first page.
- Give each person who uses TrainX their own Windows account, and keep the administrator accounts of the PC for the IT person. The settings file of the PC holds the database password, protected by Windows for this PC; every Windows user of the PC can read it, so a shared or administrator account gives that password away. TrainX version 2 removes this.
- Choose a backup folder on another drive than Windows if the PC has one (Setup suggests `D:\TrainX-backup`), or on a drive that is copied elsewhere.
- Have the name, username and a password of at least 12 characters ready for the first TrainX administrator: the person who manages the TrainX users.

## Which file do I download

Every release on the [releases page](../../../releases/latest) has the same files. You download **one setup and its `.sha256` file**; TrainX fetches the rest itself.

### Choose by your situation

1. **Is TrainX already installed on this PC?**
   - **Yes, and the PC has internet:** download nothing. Sign in to TrainX as an administrator: when a new version is out, **Help** shows a mark, and **Help › Update** downloads, checks and installs it (see [Update TrainX](#update-trainx)).
   - **Yes, but the PC has no internet:** download the new `TrainX-Setup-<version>-offline.exe` on another PC, copy it over, run it and choose **Update**.
   - **No:** go on with question 2.
2. **Does this PC have internet while you install?**
   - **Yes, and a normal connection:** `TrainX-Setup-<version>-online.exe`. It is small and downloads PostgreSQL and TrainX during the install.
   - **No, or the network is slow, filtered or behind a proxy that blocks GitHub:** `TrainX-Setup-<version>-offline.exe`. Everything is inside the one file.
3. **Do you install more than one PC?** Take `TrainX-Setup-<version>-offline.exe` once and run it from a USB stick or a network share on each PC. It downloads nothing, so every PC gets exactly the same files.
4. **Should TrainX use a PostgreSQL that is already there** (16, 17 or 18 on this PC or on a server)? Either setup works: on its **Database** page choose *Use PostgreSQL already installed* or *Use a PostgreSQL server on the network*. The offline setup is larger only because it carries PostgreSQL; it does not install it when you choose an existing server. Either way setup keeps the PostgreSQL 18 backup tools (`pg_dump`, `pg_restore`) in the TrainX folder, because they back up every server from 16 to 18; the online setup downloads them for that, so you still see a PostgreSQL download.

| Your situation | Download |
|---|---|
| New install, PC with internet | `TrainX-Setup-<version>-online.exe` + its `.sha256` |
| New install, PC without internet or with a filtered network | `TrainX-Setup-<version>-offline.exe` + its `.sha256` |
| Several PCs | `TrainX-Setup-<version>-offline.exe` + its `.sha256`, once |
| Update, PC with internet | nothing: **Help › Update** in TrainX |
| Update, PC without internet | the new `TrainX-Setup-<version>-offline.exe` + its `.sha256` |

Both setups install the same TrainX and show the same pages.

### Every file of a release

| File | What it is | Do you download it? |
|---|---|---|
| `TrainX-Setup-<version>-online.exe` | TrainX Setup that downloads what it needs (about 60 MB) | Yes, for a new install with internet |
| `TrainX-Setup-<version>-offline.exe` | TrainX Setup with PostgreSQL 18 and TrainX inside (about 190 MB) | Yes, without internet, for several PCs, or to update a PC without internet |
| `*.sha256` | The SHA-256 checksum of the file with the same name | Yes, the one of the setup you take, to [check it](#check-the-download-before-you-run-it) |
| `TrainX-<version>.msi` | The TrainX app package | No: the setups and the in-app update install it. Never run it on its own: it does not create the database or the settings of the PC |
| `postgresql-<version>-trainx.zip` | The PostgreSQL 18 programs that Setup installs | No: the online setup downloads it, the offline setup carries it |
| `release.properties` | The version, the database version, and the size and SHA-256 of each file | No: TrainX and the online setup read it to find and check the files |
| `release.properties.sig` | The signature of `release.properties`, made with the TrainX release key | No: TrainX and the online setup refuse a release whose signature is missing or wrong |
| `guide-en.pdf`, `guide-ar.pdf` | The user guide in English and in Arabic | Only if you want it outside TrainX; it is also in TrainX under **Help › User guide** (F1) |

## Check the download before you run it

TrainX Setup is not signed with a code-signing certificate in version 1. Instead, every file of a release comes with its SHA-256 checksum, so you can check that the file is exactly the one that was published.

1. From the release page, download the setup you need and the `.sha256` file with the same name, for example `TrainX-Setup-1.0.0-offline.exe` and `TrainX-Setup-1.0.0-offline.exe.sha256`.
2. Open PowerShell in the download folder and run:

   ```powershell
   Get-FileHash .\TrainX-Setup-1.0.0-offline.exe -Algorithm SHA256
   ```

3. Compare the `Hash` it prints with the first word in the `.sha256` file (open it in Notepad). Letter case does not matter.
   - **They are the same:** the file is complete and unchanged. Go on.
   - **They differ:** do not run the file. Delete it and download it again. If they still differ, report it.

TrainX checks the same way by itself after that. The online setup checks PostgreSQL and the TrainX package it downloads, and the app checks an update before it starts the setup. A file that does not match is deleted and never run.

## The Windows SmartScreen warning

Because the setup is not signed, Windows may show **"Windows protected your PC"** when you start it. This is expected for TrainX version 1.

1. Check the SHA-256 first, as described above.
2. In the SmartScreen window, click **More info**.
3. Check that the app name is `TrainX-Setup-<version>-offline.exe` or `TrainX-Setup-<version>-online.exe`, then click **Run anyway**.
4. Windows then asks for administrator rights. TrainX Setup needs them to install the database service and the app for every user of the PC.

If your organisation blocks unsigned programs, ask the person who manages the PC policy to allow this setup by its SHA-256.

## Install TrainX

Start the setup and say **Yes** when Windows asks for administrator rights. The steps on the left show where you are; **Back** goes to an earlier page until the work starts.

### 1. Welcome

Setup checks this PC first and shows a green or red mark for each check: Windows 64-bit, **Running as administrator**, the free space on the drive (needs 1.5 GB), and whether a TrainX is already here. Read the licence terms, tick **I accept the licence terms of TrainX and PostgreSQL**, then press **Next**. Every check must be green.

- **TrainX … is here, but not from this setup:** a TrainX installed in another way. Remove it in Windows **Settings › Apps** first.
- **The data of an earlier TrainX is on this PC and can be used again:** TrainX was removed but its database was kept. The next page offers it.

### 2. Database

Where TrainX keeps its data. Choose one:

- **Install PostgreSQL 18 on this PC (recommended).** Setup installs PostgreSQL as the Windows service "TrainX PostgreSQL 18", reachable from this PC only, with passwords it generates and stores protected by Windows. Keep the **Data folder** (`C:\ProgramData\TrainX\pgdata`) and the **Port** (5432) unless another program uses them; Setup says when a port is busy and which one is free.
- **Use PostgreSQL already installed on this PC.** For a PC where PostgreSQL 16, 17 or 18 already runs. Type the **Username** and **Password** of its administrator login (usually `postgres`) and press **Test**. Setup uses that login once, to create the TrainX database and its two accounts, and does not keep it.
- **Use a PostgreSQL server on the network.** The same, with the **Server** name. Ask the database administrator to allow connections from this PC.
- **Use the TrainX database that is already here.** Shown only when an earlier TrainX left its database. Setup opens it and keeps every record.

### 3. Settings

Folders, backup and shortcuts. Users never see these.

| Field | Default | Note |
|---|---|---|
| **Install folder** | `C:\Program Files\TrainX` | The app, its Java runtime and the PostgreSQL programs |
| **Database name** | `trainx` | Change it only if the server already has a database with that name |
| **Backup folder** | `D:\TrainX-backup`, or `C:\TrainX-backup` without a D: drive | Outside the install and attachments folders |
| **Backup time** | 21:00 | The daily backup runs then; Setup also backs up before every update |
| **Attachments folder** | `C:\ProgramData\TrainX\attachments` | Every user of this PC can read and add files there |
| **Start menu shortcut**, **Desktop shortcut** | both on | |

Each folder shows a mark when you leave the field: green when Setup can write there, red with the reason when it cannot.

### 4. Administrator

**First administrator**: **Username**, **Full name**, **Password** and **Confirm password**. The password must follow the rules shown under it (at least 12 characters). This person signs in to TrainX first and adds the other users. The page appears only while the database has no TrainX user. Press **Install**.

### 5. Progress

Setup shows each step with a mark as it ends: check this PC, download and check PostgreSQL (online setup), install the PostgreSQL service, create the TrainX database and accounts, create the TrainX tables, save the settings, create the first administrator, install TrainX, and set up the daily backup. **Show details** lists what Setup is doing; **Show log** opens the setup log.

If a step fails, Setup says why and how to fix it (see [When TrainX Setup stops with an error](#when-trainx-setup-stops-with-an-error)). After the fix, press **Retry**: it continues from the failed step. To change a choice instead (the PostgreSQL login, the database name, a folder), press **Back**: Setup takes back what it made and returns to the earlier pages with your entries kept. Back is offered until the TrainX tables are created; after that only Retry or Cancel. A download continues where it stopped. If you close Setup instead, it puts the PC back to how it was.

### 6. Finish

**Finished** lists what was installed and where. **Start TrainX now** opens TrainX; **Open the installation guide** opens this page. Press **Finish**.

## The first sign-in

1. Start **TrainX** from the Start menu or the desktop.
2. TrainX checks the settings of this PC, the database and the administrator, then shows **Sign in**.
3. Sign in with the first administrator. TrainX always starts in English; each user can choose Arabic after sign-in, in the user menu › **My settings…**.
4. Add the other users in **App users**. Each gets a temporary password and changes it at the first sign-in. The [user guide](guide/en/README.md) explains the rest; it is also in TrainX under **Help › User guide** (F1).

## What is installed where

| What | Where |
|---|---|
| The TrainX app, with its own Java runtime | `<install folder>\app` (default `C:\Program Files\TrainX\app`) |
| TrainX Setup, for Update, Repair and Remove | `<install folder>\setup` |
| The backup and restore scripts | `<install folder>\backup` |
| PostgreSQL 18 programs | `<install folder>\pgsql` |
| The database files | `C:\ProgramData\TrainX\pgdata` (when Setup installs PostgreSQL) |
| Settings of this PC (`trainx.properties`), passwords protected by Windows | `C:\ProgramData\TrainX` |
| The setup log | `C:\ProgramData\TrainX\logs\setup.log` |
| The log of each user | `%LOCALAPPDATA%\TrainX\logs` |
| Attachments, backups | the folders chosen in Setup |
| The daily backup task | Task Scheduler, folder "TrainX", task "Daily backup" |
| The Windows apps entry | **Settings › Apps › Installed apps › TrainX** |

## Update TrainX

Each update brings the database changes it needs together with the app. Setup always backs up the database and the attachments first; if a step fails, it restores the backup and the old version, so TrainX keeps working.

**With internet.** TrainX looks for a newer release on GitHub after it starts. When there is one, **Help** shows a badge, and the menu shows **Update to TrainX <version>…**; **Help › Check for updates** looks again at once. Choose it, read **What is new**, and press **Install now**. TrainX downloads the online setup, checks its size and SHA-256, closes, and starts TrainX Setup in update mode; Windows asks an administrator to confirm. A user without administrator rights chooses **Cancel**: the update waits for the IT person.

**Without internet.** Download the new offline setup on another PC, [check its SHA-256](#check-the-download-before-you-run-it), copy it to the TrainX PC and run it. It finds the installed TrainX and offers **Update**.

The update steps: close TrainX on this PC (Setup waits until every user has closed it), back up, update the TrainX tables, update the TrainX app, check the database.

## Repair TrainX

Open **Settings › Apps › Installed apps › TrainX › Uninstall** (it opens TrainX Setup, not an uninstaller), or run the setup of the installed version. Choose **Repair**. Setup checks the PostgreSQL service, the TrainX tables, the settings and folders, and the daily backup, and puts back the app files and shortcuts. It never makes an empty database: if the data folder is gone, bring it or a backup back first.

Use Repair when TrainX says it cannot reach the database, when the settings file was deleted, or when the backup task is missing.

## Remove TrainX

Open **Settings › Apps › Installed apps › TrainX › Uninstall** and choose **Remove**. Then choose what to keep:

- **Remove the TrainX app**: program files, shortcuts and the Start menu entry. Always removed.
- **Take a final backup first**: recommended. The backup goes to the backup folder.
- **Remove the TrainX database and the PostgreSQL service** (or **Remove the TrainX database** with a PostgreSQL that was already there): deletes all profiles, frameworks, plans and results. It needs the word REMOVE typed to confirm, and the PostgreSQL administrator login when Setup did not install PostgreSQL.
- **Remove the attachments folder.**

Without the database option, the data stays on the PC and a later setup offers **Use the TrainX database that is already here**. Backups are always kept: Setup never deletes the backup folder.

## Backup and restore

Setup creates a daily backup of the database and the attachments at the backup time, keeps 14 days of daily backups, and backs up before every update. [Backup and restore](backup-restore.md) explains how to check a backup each week, how to restore one, and how to move TrainX to a new PC.

## When TrainX does not start

TrainX checks this PC before the sign-in window. When a check fails, it shows **TrainX can't start** with the reason, the server, the database and an incident number, and closes. The same number is in the user's log (`%LOCALAPPDATA%\TrainX\logs`).

| Reason on screen | What to do |
|---|---|
| **TrainX is not set up on this PC.** | The settings file `C:\ProgramData\TrainX\trainx.properties` is missing, damaged, or its password cannot be read on this PC. Run TrainX Setup and choose **Repair** |
| **The database server does not answer.** | Check that the Windows service "TrainX PostgreSQL 18" runs (**Services**, start it). For a network server, check the network and the server. Then **Repair** if it still fails |
| **The database server refused the TrainX username or password.** | The password of the `trainx_app` account was changed outside TrainX. Run **Repair** |
| **The database trainx does not exist on the server.** | The database was deleted or renamed. Restore the last backup ([Restore](backup-restore.md#restore)) |
| **TrainX cannot use the database trainx.** | Look at the user's log for the incident number. Run **Repair**; if it stays, send the diagnostics (below) to support |
| **TrainX has no administrator yet.** | The installation stopped before the first administrator was made. Remove TrainX without the database option, then run the setup again: it offers **Use the TrainX database that is already here** and then the **Administrator** page |

After sign-in, TrainX may warn that **the attachments folder cannot be created or written**: TrainX works, but attachments do not. Give the users of the PC rights to change files in that folder, or run **Repair**.

For support, a signed-in user chooses **Help › About TrainX › Export diagnostics…**. The zip holds the versions, the settings without any password, the start-up checks and the last logs.

## When TrainX Setup stops with an error

Setup names the problem and keeps the PC as it was. The setup log (`C:\ProgramData\TrainX\logs\setup.log`, **Show log**) has the details; it never contains a password.

| Message (beginning) | What to do |
|---|---|
| **Setup needs administrator rights.** | Start the setup again and say **Yes** when Windows asks |
| **TrainX is open on this PC. Close it for every Windows user** | Ask each user to close TrainX, or sign them out of Windows, then press **Retry** |
| **This PC already has the service "TrainX PostgreSQL 18".** | Go back and choose **Use PostgreSQL already installed on this PC** |
| **The data folder … is not empty.** | Setup never overwrites a database. Choose another folder, or **Use the TrainX database that is already here** |
| **Port … is used by another program.** | Go back and type the free port that Setup shows |
| **PostgreSQL could not create its data folder** / **PostgreSQL started but does not answer** | Look at the setup log. Antivirus software that blocks `C:\ProgramData\TrainX\pgdata` is the usual cause; allow the folder, then **Retry** |
| **This server is PostgreSQL … TrainX needs version 16, 17 or 18.** | Use another server, or choose **Install PostgreSQL 18 on this PC** |
| **This server already has the account … of another TrainX.** | Setup made nothing. Remove that TrainX first (or, if no TrainX uses the server, ask the database administrator to drop the accounts `trainx_app` and `trainx_owner`), or press **Back** and choose *Install PostgreSQL 18 on this PC* |
| **The account … exists, but its password is not the one stored on this PC.** | The password was changed outside TrainX. Ask the database administrator to set it back, or remove the account and run the setup again |
| **The database "…" exists and belongs to another program.** | Go back to **Settings** and choose another **Database name** |
| **The account of the app may create tables; this is not safe.** | The `trainx_app` account was given more rights by hand. Ask the database administrator to take them back |
| **The download from GitHub did not work.** | Check the internet connection and press **Retry**; it continues where it stopped. Or use the offline setup |
| **TrainX … is not published on GitHub, so this online setup cannot download it.** | The release of this setup is not public (yet), or was taken down. Use the offline setup of the same version, or the online setup of the latest release |
| **… is damaged or not the file of this release** | The download was changed or broken and was deleted. Press **Retry**. If it happens again, report it |
| **This online setup was built without the address of the TrainX releases.** | Use the offline setup |
| **The TrainX tables could not be created or updated** | Nothing is lost: an update restores its backup. Send the setup log to support |
| **The database belongs to a newer TrainX** | Use the setup of that version or a newer one |
| **The database does not answer.** | Start the service "TrainX PostgreSQL 18" in **Services**, then run the setup again |
| **The stored password(s) … cannot be read on this PC.** | The settings were copied from another PC, or Windows was reinstalled. Restore on this PC as [Restore on a new PC](backup-restore.md#restore-on-a-new-pc) explains |
| **The folder … is a link to another place** | Choose a real folder, not a link or junction |
| **The data folder … is missing.** (Repair) | Bring the folder or a backup back; Setup does not make an empty database |
| **The PostgreSQL programs in … are missing.** (Repair) | Remove TrainX without the database option, then run the setup again: it finds the data |
| **The backup of the database failed** | Nothing was changed. Check the free space of the backup folder, then run again |
| **The backup could not be restored. It is safe in …** | Do not delete that folder. Call support |
| **Windows did not accept the daily backup task** | Check that Task Scheduler runs, then **Repair** |
| **Windows Installer ended with code …** | The reason is in the Windows Installer log named in the message. **Retry** after fixing it |
| **Type REMOVE to confirm** / **The administrator login of PostgreSQL is needed** (Remove) | Type the word, or the PostgreSQL administrator login, to delete the database |
| **Setup does not delete …: it is a drive or holds the backups.** | Move the attachments folder out of the drive root or the backup folder first |

## What a release contains

| File | What it is |
|---|---|
| `TrainX-Setup-<version>-offline.exe` | Everything in one file: TrainX, PostgreSQL 18 and the setup. For a PC without internet |
| `TrainX-Setup-<version>-online.exe` | A small setup that downloads TrainX and PostgreSQL from the release while it installs |
| `TrainX-<version>.msi` | The TrainX app package. The setups install it; do not run it by hand |
| `postgresql-…zip` | The PostgreSQL programs that the online setup downloads |
| `release.properties` | Version, database version, sizes and SHA-256 of the files above. The app and the setup read it |
| `release.properties.sig` | Its signature. The app and the online setup use a release only when it is valid |
| `*.sha256` | One checksum file next to each file above |

Each setup shows the TrainX icon, the product name and its version under **Properties › Details**. After installation, **Settings › Apps › Installed apps** lists **TrainX** with its version, the publisher **TrainX** and the TrainX icon. **Uninstall** opens TrainX Setup, which offers Update, Repair and Remove.
