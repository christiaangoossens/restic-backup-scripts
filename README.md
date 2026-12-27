# Restic Helper Scripts
Helper scripts to use restic more easily on Linux x86, x64 and ARM (such as Truenas Scale or generic Debian/Ubuntu/Arch etc.).
The scripts need GNU tools (`stat`, `sort -V`, `mv -T`) and download a Linux restic binary, so BSD is not supported.

## How to use
Simple steps:

1. Install `git`
2. Run `git clone https://github.com/christiaangoossens/restic-backup-scripts.git`
3. Go to the `restic-backup-scripts` directory using `cd restic-backup-scripts`
4. Copy `.env.example` to `.env` and fill in your repository path and password for the repository. Alternatively, you can also set `RESTIC_PASSWORD_FILE` in the .env file to use password files instead (or `RESTIC_PASSWORD_COMMAND`). Any restic env vars are supported.
5. Call `./restic` with your arguments to use restic directly with the env. For example `./restic version` should give you the current version.
6. Profit!

### Multiple env files
The scripts also support passing either `-e=PATH` or `--env-file=PATH` as commands to set the env var to a different path.

## Convenience scripts
#### ./init
Initializes the repository that you configured in .env.

#### ./backup
Automatically runs the backup and cleanup as configured. Use .env file to configure paths to be included and retention policy. `BACKUP_DIRECTORIES` is split on commas only, so spaces in names are kept (do not put a space after the comma). An empty `BACKUP_DIRECTORIES` is an error. If all retention values are `0` and `BACKUP_KEEP_WITHIN` is empty, nothing is forgotten.

#### ./restore-all
Automatically restores the last snapshot to the configured directories, **overwriting files there**. Asks for confirmation first, unless you pass `--yes`. Tries all directories and exits with `1` if any failed. Use .env file to configure paths to be included/restored.

#### ./cleanup
Automatically runs the backup retention policy as configured. Use .env file to configure paths to be included and retention policy.

#### ./file-tree
Gives a file tree of the latest snapshot, only showing files and their sizes

#### ./update
Update the scripts to the latest version.

## Exit codes
Every script exits with `0` only if everything succeeded, so cron or a monitoring script can trust `$?`:

```bash
#!/bin/bash
/path/to/restic-backup-scripts/backup
status=$?

if [ $status -eq 0 ]; then
    echo "Backup OK"
else
    echo "Backup problem, exit code $status" >&2
fi

exit $status
```

When a restic command fails, its own [exit code](https://restic.readthedocs.io/en/stable/075_scripting.html) is passed on. For example `./backup` exits with `3` if a snapshot was made but some source files could not be read. In that case no cleanup is run. `./restore-all` exits with `1` if any location failed to restore.

## Common commands
#### ./restic prune
Manually prune the repository if you have `BACKUP_PRUNE` set to `false`. Make this a regular cron task, probably monthly.

#### ./restic check --read-data-subset=2%
Check the repository structure and read back a part of the data. Make this a regular cron task, probably monthly.

#### ./restic snapshots
View existing snapshots on your repository.

#### ./restic self-update
Update restic binary automatically in `/tmp/restic`.

#### ./restic stats
Show statistics on your repository, such as total size and file count.

## The restic binary
The scripts keep restic in `/tmp/restic`, so they work on systems that do not allow permanent installs. If it is missing, the latest release is downloaded and verified against the release's `SHA256SUMS`. An existing `/tmp/restic` is only used if it is a regular file (no symlink), owned by the current user or root and not writable by others. Otherwise it is replaced with a fresh download, or the script stops with an error if that is not possible. Restic 0.16 or newer is needed for `--retry-lock`, so an older existing binary is replaced as well. If `/tmp` is mounted `noexec` (as on TrueNAS), set `BACKUP_RESTIC_PATH` in your env file to another location, for example `/root/bin/restic`. The same checks apply there.

## Append-only backups
You might have append-only backups running from one machine using these scripts, while having the `./cleanup` command run from another machine. For this, configure all backup retentions to `0` on the `sending` machine and run `./backup` and configure the correct retentions on the `admin` machine and run `./cleanup` there. Please review the [safety considerations documentation](https://github.com/restic/restic/blob/master/doc/060_forget.rst#security-considerations-in-append-only-mode) for more info.

## Single-goal backups
If you use one repository per 'goal' (so, if you don't backup from multiple computers to the exact same repository), you should probably set `BACKUP_GROUP_BY` to an empty string. This makes sure that Restic always uses the last backup as the parent, even if you change hostnames or add/remove directories.
