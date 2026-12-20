# Backup and restore

For the IT person who looks after the TrainX PC. A backup holds personal data (names, results, documents), so keep it as carefully as the PC itself.

## What TrainX Setup sets up

When TrainX Setup installs TrainX, it also creates a daily backup:

| | |
|---|---|
| Task | Windows Task Scheduler › `TrainX` › `Daily backup`, run as SYSTEM. It also starts later when the PC was off at the set time |
| Time | Chosen in TrainX Setup (default 21:00) |
| Folder | Chosen in TrainX Setup. The default is `D:\TrainX-backup`, or `C:\TrainX-backup` on a PC without a second drive. Only administrators can open it |
| What | The database (`database.dump`, made by `pg_dump`) and a copy of the attachments folder, plus `checksums.txt` and `attachments.txt` for the check before a restore |
| Kept | 14 days. Older daily backups are deleted; backups that TrainX Setup makes before an update or removal are never deleted |
| Log | `backup.log` in the backup folder: one line per run, `OK` or `FAILED` with the reason |
| Password | The database password is in `%PROGRAMDATA%\TrainX\backup.json`, encrypted for this PC (DPAPI). Only administrators can read that file. The password never appears on a command line or in a log |

Each backup is a folder named by its date and time, for example `2027-02-10_2100`.

**Copies off this PC are not part of TrainX.** A backup on the same PC does not survive a fire or a theft. Copy the backup folder to a place your organisation trusts (a NAS, an encrypted drive in another room), following your IT policy.

## Every week

1. Open `backup.log`. The last lines should say `OK` with dates from the last days.
2. If a line says `FAILED`, read the reason. The usual causes are a full disk, a changed folder, or the PostgreSQL service being stopped.

To make a backup now, open Task Scheduler, select `TrainX` › `Daily backup` and choose **Run**.

## Before an update

TrainX Setup makes its own backup before it changes the database, and puts everything back if a step fails. You need nothing extra. If the client asks for one more copy, run the daily task first.

## Check a backup

The restore script is installed with TrainX in `C:\Program Files\TrainX\backup\trainx-restore.ps1`. Open **Windows PowerShell as administrator** and run:

```powershell
& 'C:\Program Files\TrainX\backup\trainx-restore.ps1' -Backup 'D:\TrainX-backup\2027-02-10_2100' -CheckOnly
```

It changes nothing. It checks that:

- `database.dump` matches its SHA-256 in `checksums.txt`, and PostgreSQL can read it;
- every attachment in `attachments.txt` is in the backup with its size.

`CHECK OK` means the backup can be restored. Any `PROBLEM` line names what is wrong; choose another backup.

## Restore

Use this when the database or the attachments were damaged, or after a broken disk.

1. Ask everyone to close TrainX on every PC.
2. In **Windows PowerShell as administrator**:

   ```powershell
   & 'C:\Program Files\TrainX\backup\trainx-restore.ps1' -Backup 'D:\TrainX-backup\2027-02-10_2100'
   ```

3. The script checks the backup first, as above, and stops if anything is wrong.
4. It then asks you to confirm. Type `Y`.
5. It saves the present database and attachments in `before-restore_<date>` in the backup folder, so a wrong choice can be undone.
6. It puts back the database and the attachments folder, and writes `RESTORED` with the database version in `restore.log`.
7. If the backup is older than the installed TrainX, run **TrainX Setup › Repair** to bring the database up to the version of the app.
8. Open TrainX, sign in, open a profile and one of its documents.

To undo a restore, restore the `before-restore_<date>` folder the same way.

## Restore on a new PC

After a broken disk or a new PC:

1. Install TrainX with the same version as before, or a newer one, using TrainX Setup (see the [installation guide](install-guide.md)). Choose the same attachments folder if you can.
2. Copy the backup folder to the new PC.
3. Follow **Restore** above. Run **TrainX Setup › Repair** afterwards when the new TrainX is newer than the backup.
4. Sign in with an account from the backup. The administrator created during the new installation is replaced by the accounts of the backup.

## Test the restore

A backup that was never restored is a hope, not a backup. Once a quarter, and after every major version, restore the latest backup on a spare PC or a virtual machine. TrainX should open, and a profile document should open.
