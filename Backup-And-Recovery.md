# Backup and Recovery

## What Gets Backed Up

Before applying any changes to `/etc/apt/`, the script automatically creates
a full backup (unless `--no-backup` is passed).

### Backup location

```
~/apt-sources-backup/
├── 20260325_040802/              ← timestamped snapshot of /etc/apt/
│   ├── sources.list
│   └── sources.list.d/
│       ├── brave-browser-release.sources
│       ├── debian.sources
│       ├── google-chrome.sources
│       └── ...
└── neutralized_backups/          ← .bak/.save/.orig files removed from APT dir
    ├── brave-browser-release.list.bak
    ├── freedownloadmanager.list.bak
    └── google-chrome.list.bak
```

The timestamp format is `YYYYMMDD_HHMMSS`. Each run creates a new timestamped
folder, so multiple runs accumulate separate backups.

---

## Restoring a Full Backup

To completely undo all changes made by the script:

```bash
# 1. Find the timestamp you want to restore
ls ~/apt-sources-backup/

# 2. Restore sources.list
sudo cp ~/apt-sources-backup/20260325_040802/sources.list /etc/apt/sources.list

# 3. Restore all files in sources.list.d
sudo cp ~/apt-sources-backup/20260325_040802/sources.list.d/* /etc/apt/sources.list.d/

# 4. Restore neutralized backups (if you want them back)
sudo cp ~/apt-sources-backup/neutralized_backups/* /etc/apt/sources.list.d/

# 5. Verify
sudo apt-get update
```

---

## Restoring a Single File

If only one file needs to be restored:

```bash
sudo cp ~/apt-sources-backup/20260325_040802/sources.list.d/brave-browser-release.sources \
        /etc/apt/sources.list.d/brave-browser-release.sources
sudo chmod 644 /etc/apt/sources.list.d/brave-browser-release.sources
```

---

## Undoing Individual Changes (Without Full Restore)

All changes made by the script are reversible without a full restore:

### Uncommenting a duplicated entry

Duplicates are commented out with the prefix `# [fix_apt_sources: duplicado]`.
To re-enable a line:

```bash
sudo nano /etc/apt/sources.list.d/freedownloadmanager.list
# Remove the "# [fix_apt_sources: duplicado] " prefix from the line
```

### Removing an `Architectures:` field

```bash
sudo nano /etc/apt/sources.list.d/brave-browser-release.sources
# Delete the line that reads: Architectures: amd64
```

### Restoring a neutralized backup file

```bash
sudo cp ~/apt-sources-backup/neutralized_backups/google-chrome.list.bak \
        /etc/apt/sources.list.d/google-chrome.list.bak
```

---

## Working Area

In addition to the backup, the script maintains a working copy of all files at:

```
~/apt-sources-fix/
├── sources.list
└── sources.list.d/
    ├── (corrected active files)
    └── neutralized_backups/
```

This directory is overwritten on each run and reflects the state of the
last correction applied. It is useful for inspecting what the script changed
without looking at the system files directly.

---

*Next: [Troubleshooting](Troubleshooting)*
