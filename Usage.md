# Usage

## Basic Commands

### Preview all changes (recommended first step)

```bash
sudo python3 fix_apt_sources.py --dry-run --verbose
```

Shows every planned change in detail without writing anything. Always run
this first on a new system.

### Apply all fixes

```bash
sudo python3 fix_apt_sources.py
```

Runs all 12 steps, creates a backup, applies corrections, and verifies
with `apt-get update`.

### Apply with full output detail

```bash
sudo python3 fix_apt_sources.py --verbose
```

---

## All Options

| Flag | Short | Description |
|------|-------|-------------|
| `--dry-run` | | Show all planned changes without modifying any file |
| `--verbose` | `-v` | Print per-file details for every change |
| `--arch ARCH` | | Override native architecture (default: auto-detected via `dpkg --print-architecture`) |
| `--no-backup` | | Skip the system backup step (not recommended) |

---

## Examples

### System with i386 enabled (WineHQ, Steam, etc.)

```bash
# Standard run — arch is auto-detected as amd64
sudo python3 fix_apt_sources.py --dry-run --verbose
sudo python3 fix_apt_sources.py
```

### ARM64 system

```bash
sudo python3 fix_apt_sources.py --arch arm64
```

### Re-run after adding new third-party repos

If you install a new third-party repository and get i386 errors, simply
re-run the script:

```bash
sudo python3 fix_apt_sources.py
```

If the new repo is not in the built-in pattern list, see
[Third-Party Repositories](Third-Party-Repositories) to add it manually.

### Skip backup (for scripted environments)

```bash
sudo python3 fix_apt_sources.py --no-backup
```

---

## Output Reference

The script uses colored output with four message levels:

| Prefix | Color | Meaning |
|--------|-------|---------|
| `[INFO]` | Cyan | Informational, no action required |
| `[OK]` | Green | Step completed successfully |
| `[WARN]` | Yellow | Something was changed or needs attention |
| `[ERR]` | Red | Fatal error — script stops |

### Final status codes

| Symbol | Meaning |
|--------|---------|
| ✅ | `apt-get update` ran cleanly — no errors or warnings |
| ⚠️ (yellow) | Minor warnings only (non-critical format notices) |
| ⚠️ (arch) | Remaining i386 errors — a repo URI needs to be added to the pattern list |
| ❌ | `apt-get update` returned errors — requires manual investigation |

---

## Files Created During a Run

```
~/apt-sources-fix/
├── sources.list                   ← working copy of /etc/apt/sources.list
└── sources.list.d/
    ├── brave-browser-release.sources   ← corrected active files
    ├── debian.sources
    ├── ...
    └── neutralized_backups/
        ├── brave-browser-release.list.bak   ← moved here, removed from /etc/apt/
        └── ...

~/apt-sources-backup/
└── 20260325_040802/               ← timestamped backup taken before applying
    ├── sources.list
    └── sources.list.d/
        └── ...
```

---

*Next: [How It Works](How-It-Works)*
