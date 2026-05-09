# Orizon Packages

Official package repository for Orizon OS.

This repository is consumed directly by the in-OS `update` command through
GitHub raw files. The first package format is intentionally simple and text
based (`.opkg`) so Orizon can install components before it has a full userspace.

## Layout

```text
packages/x86_64/index.txt
packages/x86_64/*.opkg
```

## Index Format

```text
index-version 1
os Orizon OS
arch x86_64
channel main
package <name> <version> <path> <size> <sha256>
```

The package SHA-256 covers the full `.opkg` file. Each `.opkg` also contains
its own payload SHA-256 for defense in depth.
