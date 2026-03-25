# Installation

## Requirements

| Requirement | Details |
|-------------|---------|
| Python | 3.6 or later |
| Privileges | `sudo` / root |
| Dependencies | None — standard library only |
| OS | Any APT-based distribution |

No packages need to be installed. The script uses only Python's standard
library (`os`, `re`, `sys`, `shutil`, `argparse`, `subprocess`, `pathlib`,
`datetime`, `collections`).

---

## Download

### Option A — wget (simplest)

```bash
wget https://raw.githubusercontent.com/LogoJorge/apt-modernize-fix/main/fix_apt_sources.py
```

### Option B — curl

```bash
curl -O https://raw.githubusercontent.com/LogoJorge/apt-modernize-fix/main/fix_apt_sources.py
```

### Option C — Clone the full repository

```bash
git clone https://github.com/LogoJorge/apt-modernize-fix.git
cd apt-modernize-fix
```

---

## Verify Before Running

Always preview the changes before applying them:

```bash
sudo python3 fix_apt_sources.py --dry-run --verbose
```

This reads your APT configuration, analyses it, and prints every planned
change — without writing a single file to disk.

Only when the dry-run output looks correct should you run without `--dry-run`.

---

## Compatibility

Tested on:

| Distribution | Version | Result |
|-------------|---------|--------|
| SpiralLinux | Debian Sid base | ✅ |
| Debian | Sid (unstable) | ✅ |
| Ubuntu | 24.04 LTS (Noble) | ✅ |
| Ubuntu | 25.04 (Plucky) | ✅ |

Should work on any distribution that uses:
- `/etc/apt/sources.list`
- `/etc/apt/sources.list.d/`
- Standard APT `.list` or DEB822 `.sources` format

---

*Next: [Usage](Usage)*
