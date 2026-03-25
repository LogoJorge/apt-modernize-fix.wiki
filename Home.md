# apt-modernize-fix Wiki

Welcome to the documentation for **apt-modernize-fix** — a Python script that automatically repairs the damage left by `apt modernize-sources` on Debian, Ubuntu, and derivatives.

---

## Navigation

| Page | Description |
|------|-------------|
| [The Problem](The-Problem) | What `apt modernize-sources` breaks and why |
| [Installation](Installation) | How to download and run the script |
| [Usage](Usage) | All flags, options and usage examples |
| [How It Works](How-It-Works) | Step-by-step breakdown of what the script does internally |
| [Third-Party Repositories](Third-Party-Repositories) | List of repos covered and how to add your own |
| [Backup and Recovery](Backup-and-Recovery) | Where backups are stored and how to restore |
| [Troubleshooting](Troubleshooting) | Common errors and how to fix them |
| [Contributing](Contributing) | How to report issues and add new repo patterns |

---

## Quick Start

```bash
# 1. Download
wget https://raw.githubusercontent.com/LogoJorge/apt-modernize-fix/main/fix_apt_sources.py

# 2. Preview changes without touching anything
sudo python3 fix_apt_sources.py --dry-run --verbose

# 3. Apply fixes
sudo python3 fix_apt_sources.py
```

**Requirements:** Python 3.6+, sudo access, any APT-based distribution.

---

## What Gets Fixed

- ✅ Duplicate repositories left by `.list` → `.sources` conversion
- ✅ `.bak` / `.save` / `.orig` backup files sitting inside the active APT directory
- ✅ Missing `Architectures: amd64` on third-party repos (causes i386 errors)
- ✅ `sources.list` entries not emptied after `modernize-sources` created `.sources` equivalents

---

*Maintained by [LogoJorge](https://github.com/LogoJorge) — MIT License*

