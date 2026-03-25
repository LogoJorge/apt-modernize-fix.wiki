# The Problem

## Background

`apt modernize-sources` is a command introduced in recent versions of APT to
migrate the legacy one-line-per-repo `.list` format to the newer
multi-field **DEB822** `.sources` format.

The DEB822 format is genuinely better: it supports comments per-field,
multi-value entries, and explicit architecture filtering. The problem is
not the format itself — it is the conversion tool, which consistently
leaves three distinct issues behind.

---

## Issue 1 — Duplicate Repositories

### What happens

When `apt modernize-sources` converts a `.list` file, it:

1. Creates a new `.sources` file in `/etc/apt/sources.list.d/`
2. Leaves the original `.list` file in place, **without emptying or removing it**

APT scans all files in `/etc/apt/sources.list.d/` regardless of format. The
result is that the same repository URI appears in two different files and APT
processes it twice on every `apt update`.

### Symptoms

```
W: Target Packages (main/binary-amd64/Packages) is configured multiple times
   in /etc/apt/sources.list.d/brave-browser-release.list:1 and
   /etc/apt/sources.list.d/brave-browser-release.sources:1
```

### Root cause

The conversion tool does not implement idempotent cleanup. It only creates,
never removes or neutralizes the source it converted from.

---

## Issue 2 — Backup Files in the Active APT Directory

### What happens

`apt modernize-sources` saves backups of converted files with extensions
like `.bak`, `.save`, or `.orig` — directly inside
`/etc/apt/sources.list.d/`.

APT's directory scanner ignores files with unknown extensions, so these
files are not directly parsed. However they:

- Create confusion when inspecting the directory manually
- Can be accidentally re-activated if renamed
- Are indistinguishable from active sources at a glance
- Accumulate across multiple runs of `modernize-sources`

### Symptoms

Running `ls /etc/apt/sources.list.d/` shows files like:

```
brave-browser-release.list.bak
freedownloadmanager.list.bak
google-chrome.list.bak
```

---

## Issue 3 — Missing `Architectures:` on Third-Party Repos

### What happens

When i386 support is enabled on the system (required by WineHQ, Steam,
32-bit compatibility layers, etc.), APT tries to fetch package lists for
**every enabled architecture** from **every configured repository**.

Third-party repositories such as Chrome, Firefox, Brave, Docker, VSCode,
and others only publish `amd64` packages. They do not host i386 package
lists at all.

The correct way to handle this is to mark those repositories with
`arch=amd64` (`.list` format) or `Architectures: amd64` (DEB822 format).

`apt modernize-sources` converts the `.list` line:

```
deb [arch=amd64 signed-by=...] https://dl.google.com/linux/chrome/deb stable main
```

into a `.sources` block — **but drops the `arch=amd64` restriction**:

```ini
Types: deb
URIs: https://dl.google.com/linux/chrome/deb
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/google-chrome.gpg
# ← Architectures: amd64 is missing
```

### Symptoms

Every `apt update` prints a wall of notices like:

```
N: Skipping acquire of configured file 'main/binary-i386/Packages' as
   repository 'https://dl.google.com/linux/chrome/deb stable InRelease'
   doesn't support architecture 'i386'

N: Skipping acquire of configured file 'main/binary-i386/Packages' as
   repository 'https://packages.mozilla.org/apt mozilla InRelease'
   doesn't support architecture 'i386'
```

These are `Notice:` level messages, not errors, so APT exits successfully
and package managers show no visible warning. The notices are easy to miss
but they indicate that APT is wasting time making HTTP requests that will
always fail.

---

## Issue 4 — sources.list Not Emptied

### What happens

On systems where `/etc/apt/sources.list` contained the main distribution
repositories, `modernize-sources` may create an equivalent `debian.sources`
or `ubuntu.sources` in `sources.list.d/` — but leave the original
`sources.list` with its active entries intact.

This produces the same duplicate-URI situation as Issue 1 but for the
core distribution repositories themselves.

---

## Why This Matters

These issues are not cosmetic. On a system with i386 enabled:

- Every `apt update` contacts repositories unnecessarily for i386 lists
- `apt upgrade` may resolve packages inconsistently if the same repo
  appears twice with different priorities
- The noise in `apt update` output makes it harder to spot real errors

On systems used for development or server administration, a clean and
unambiguous APT sources configuration is important for reproducibility
and auditability.

---

*Next: [Installation](Installation)*
