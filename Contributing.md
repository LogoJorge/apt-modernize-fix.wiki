# Contributing

Contributions are welcome. The most useful contributions are new repository
patterns for the `NO_I386_PATTERNS` list, since this is the part of the
script that benefits most from real-world testing across different systems.

---

## Adding a New Repository Pattern

If you find a third-party repository that causes i386 errors after running
the script, please contribute it.

### What to include in a pull request or issue

1. **The repository URI** — visible in the `apt-get update` error message:
   ```
   N: Skipping acquire of configured file 'main/binary-i386/Packages' as
      repository 'https://new-repo.example.com/apt stable InRelease'
      doesn't support architecture 'i386'
   ```
   → URI is `https://new-repo.example.com/apt`

2. **The regex pattern** — should match the hostname:
   ```python
   r"new-repo\.example\.com"
   ```

3. **What software uses this repo** — e.g. "Signal Desktop", "1Password"

### Making the change

Edit `fix_apt_sources.py` and add the pattern to `NO_I386_PATTERNS`:

```python
NO_I386_PATTERNS = [
    # ... existing patterns ...
    r"new-repo\.example\.com",    # Signal Desktop / 1Password / etc.
]
```

Then open a pull request at:
https://github.com/LogoJorge/apt-modernize-fix/pulls

---

## Reporting Bugs

Open an issue at:
https://github.com/LogoJorge/apt-modernize-fix/issues

### Information to include

```bash
# Distribution info
cat /etc/os-release

# Full dry-run output
sudo python3 fix_apt_sources.py --dry-run --verbose

# APT sources directory listing
ls -la /etc/apt/sources.list.d/

# Current apt-get update output
sudo apt-get update 2>&1
```

---

## Code Style

The script is intentionally a single file with no external dependencies.
Please keep pull requests consistent with this approach:

- Standard library only — no `pip install` required
- Python 3.6+ compatible (no walrus operator, no `match` statements)
- Functions documented with docstrings
- ANSI color output consistent with existing helper functions (`info`, `ok`, `warn`, `err`, `step`, `detail`)
- New steps should follow the numbered step pattern in `main()`

---

## License

By contributing, you agree that your contributions will be licensed under
the same [MIT License](https://github.com/LogoJorge/apt-modernize-fix/blob/main/LICENSE)
as the rest of the project.

---

*Back to [Home](Home)*
