# How It Works

The script runs in 12 clearly logged steps. Every step is non-destructive
until step 11 — the actual write-back to `/etc/apt/`.

---

## Step 1 — Copy to working area

```
/etc/apt/sources.list          →  ~/apt-sources-fix/sources.list
/etc/apt/sources.list.d/*      →  ~/apt-sources-fix/sources.list.d/
```

All analysis and corrections happen on this copy. The original files in
`/etc/apt/` are not touched until step 11.

**Why:** Lets you inspect the corrected files before they are applied,
and gives a safe rollback point.

---

## Step 2 — Read active files

The script reads all files with extensions `.list` or `.sources` from the
working area into memory. Files with other extensions (`.bak`, `.save`, etc.)
are loaded too for step 3 but are not parsed as APT sources.

---

## Step 3 — Neutralize backup files

Files with extensions `.bak`, `.save`, `.orig`, `.disabled`, `.old`,
`.backup` are moved from `sources.list.d/` to a `neutralized_backups/`
subfolder inside the working area.

At step 11, these files are also **deleted from the real
`/etc/apt/sources.list.d/`** using `sudo rm`, so they no longer clutter
the directory.

The originals are preserved in `~/apt-sources-backup/neutralized_backups/`.

---

## Step 4 — Detect cross-file duplicates

For every active file, the script extracts the list of repository URIs:

- For `.list` files: parses each `deb` line and extracts the URI field
- For `.sources` files: parses each DEB822 block and extracts the `URIs:` field

URIs are then cross-referenced across files. A URI appearing in more than
one **distinct** file is flagged as a duplicate.

**Important:** A single `.sources` file often contains multiple blocks
with the same base URI (e.g. `debian.sources` has `deb.debian.org` in
the `stable`, `stable-updates`, and `stable-security` blocks). These are
deduplicated per-file before the cross-file comparison, so they do not
generate false positives.

---

## Step 5 — Check main sources.list vs .sources

If `/etc/apt/sources.list` contains active (non-commented) entries that
are already present in a `.sources` file in `sources.list.d/`, those
entries in `sources.list` are marked for commenting out.

This handles the case where `modernize-sources` created a `debian.sources`
or `ubuntu.sources` but forgot to empty `sources.list`.

---

## Step 6 — Resolve duplicates

For each duplicate URI, the script applies a priority rule:

```
.sources  >  .list  >  sources.list (main)
```

The lower-priority file has its matching `deb` lines **commented out**
(prefixed with `# [fix_apt_sources: duplicado]`). Lines are never deleted.

This means every change is fully reversible by editing the file and
removing the comment prefix.

---

## Step 7 — Add missing `Architectures:` / `arch=`

For each active file, every repository URI is checked against the built-in
`NO_I386_PATTERNS` list of ~20 third-party repositories known not to
support i386.

**For `.sources` files (DEB822):**
If a matching block does not already have an `Architectures:` field,
one is inserted immediately after the `Types:` line:

```ini
Types: deb
Architectures: amd64        ← inserted here
URIs: https://dl.google.com/linux/chrome/deb
Suites: stable
Components: main
```

**For `.list` files:**
If a matching `deb` line does not already have `arch=` in its options,
the option is added:

```
# Before:
deb [signed-by=/etc/apt/keyrings/google.gpg] https://dl.google.com/linux/chrome/deb stable main

# After:
deb [arch=amd64 signed-by=/etc/apt/keyrings/google.gpg] https://dl.google.com/linux/chrome/deb stable main
```

---

## Step 8 — Summary

A numbered list of every change is printed. In `--dry-run` mode the
script stops here without writing anything.

---

## Step 9 — System backup

Before writing anything to `/etc/apt/`, a full backup is taken:

```
~/apt-sources-backup/YYYYMMDD_HHMMSS/
├── sources.list
└── sources.list.d/
    └── (all files)
```

Skippable with `--no-backup`.

---

## Step 10 — Write corrected files to working area

The in-memory corrected content is written back to the `~/apt-sources-fix/`
working directory. This is the last chance to inspect files before they
go to the system.

---

## Step 11 — Return files to /etc/apt/

Each corrected `.list` and `.sources` file is copied back to
`/etc/apt/sources.list.d/` using `sudo cp --preserve=mode,ownership`.
Permissions are set to `644`.

Neutralized backup files are removed from `/etc/apt/sources.list.d/`
using `sudo rm`.

---

## Step 12 — Verification

`apt-get update` is run and its output is captured and classified:

| Condition | Result shown |
|-----------|-------------|
| Exit code 0, no warnings | ✅ Clean |
| `W:` / `Notice:` / `Ignoring` / `Skipping` | ⚠️ Minor warnings |
| `binary-i386` / `doesn't support architecture` | ⚠️ Arch issue — repo not in pattern list |
| Exit code ≠ 0 or `E:` lines | ❌ Error |

---

*Next: [Third-Party Repositories](Third-Party-Repositories)*
