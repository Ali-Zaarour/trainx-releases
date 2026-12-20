<p align="center">
  <img src="docs/images/banner.png" alt="TrainX — Assessment and scoring" width="100%">
</p>

<h1 align="center">
  <img src="docs/images/trainx-icon.png" alt="" width="44" align="center">&nbsp;TrainX
</h1>

<p align="center"><b>Assessment and scoring</b> for Windows · English and العربية</p>

<p align="center">
  <a href="../../releases/latest"><img src="docs/images/buttons/download.svg" alt="Download TrainX" height="44"></a>
  <a href="docs/install-guide.md#which-file-do-i-download"><img src="docs/images/buttons/which-file.svg" alt="Which file do I need?" height="44"></a>
  <a href="docs/install-guide.md"><img src="docs/images/buttons/install-guide.svg" alt="Installation guide" height="44"></a>
  <a href="docs/releases/"><img src="docs/images/buttons/release-notes.svg" alt="Release notes" height="44"></a>
</p>
<p align="center">
  <a href="docs/guide/en/README.md"><img src="docs/images/buttons/user-guide-en.svg" alt="User guide (English)" height="44"></a>
  <a href="docs/guide/ar/README.md"><img src="docs/images/buttons/user-guide-ar.svg" alt="دليل المستخدم (العربية)" height="44"></a>
  <a href="docs/system-requirements.md"><img src="docs/images/buttons/requirements.svg" alt="System requirements" height="44"></a>
  <a href="docs/backup-restore.md"><img src="docs/images/buttons/backup.svg" alt="Backup and restore" height="44"></a>
</p>

TrainX is an assessment application for Windows. You build a weighted framework of four levels (Domain › Dimension › Element › Specification), assign it to people as plans, enter results with measurement tools, and get a score from 0 to 100 at every level, with partial and final results, reports, comparisons and Excel import and export. It works in English and Arabic (right to left).

## What this repository is

This is the **public download place of TrainX**. It holds:

- the **releases**: the TrainX setups and the files they need, each with its SHA-256 checksum;
- the **documents**: installation guide, system requirements, backup and restore, user guides in English and Arabic, and the release notes.

It holds **no source code**. TrainX itself also reads this repository: after sign-in it checks the latest release here and offers the update on its **Help** menu. Nothing has to be configured for that, and no account or token is needed.

## Which file do I download?

Open the [latest release](../../releases/latest). You need **one setup file** and its `.sha256` file. Pick the setup by your situation:

| Your situation | Download |
|---|---|
| A new install, and the PC **has internet** | `TrainX-Setup-<version>-online.exe` (about 60 MB) |
| A new install, and the PC has **no internet** or the network is slow or filtered | `TrainX-Setup-<version>-offline.exe` (about 190 MB) |
| You install **several PCs** | `TrainX-Setup-<version>-offline.exe`, once, then copy it from a USB stick or a share |
| The PC **already has PostgreSQL** 16, 17 or 18 that TrainX should use | Either setup; choose *Use PostgreSQL already installed* on its Database page |
| TrainX is installed and the PC has internet | Nothing: sign in as an administrator and use **Help › Update** |
| TrainX is installed and the PC has no internet | The new `TrainX-Setup-<version>-offline.exe`; run it and choose **Update** |

Both setups install exactly the same TrainX and show the same pages. **You do not download the other files of a release by hand**: the online setup and the in-app update fetch `TrainX-<version>.msi`, `postgresql-…-trainx.zip` and `release.properties` themselves and check them. The [installation guide](docs/install-guide.md#which-file-do-i-download) explains every file.

Before you run the setup, **check its SHA-256** against its `.sha256` file. The setups are not code-signed in version 1, so Windows SmartScreen shows a warning; the [installation guide](docs/install-guide.md#check-the-download-before-you-run-it) shows both steps.

## System requirements

The short version: Windows 10 or 11 64-bit, administrator rights to install, and 1.5 GB of free disk space. Details: [system requirements](docs/system-requirements.md).

## Documents

| Document | For |
|---|---|
| [Installation guide](docs/install-guide.md) | The IT person: which file, install, update, repair, remove, backup and restore |
| [System requirements](docs/system-requirements.md) | Before you install |
| [Backup and restore](docs/backup-restore.md) | The IT person: the daily backup, checking and restoring it |
| [User guide (English)](docs/guide/en/README.md) | Everyone who uses TrainX. Also in TrainX: Help › User guide (F1) |
| [دليل المستخدم (العربية)](docs/guide/ar/README.md) | Everyone who uses TrainX, in Arabic. Also in TrainX: Help › User guide (F1) |
| [Release notes](docs/releases/) | What changed in each version |

## Updates

When a new version is published here, TrainX shows a mark on its **Help** menu after you sign in. An administrator starts the update from there. TrainX Setup makes a backup first, updates the database and the app, and puts everything back if a step fails. On a PC without internet, run the new offline setup by hand.
