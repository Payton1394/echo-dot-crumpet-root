# NAND backup and recovery — verified findings and outstanding work

## Successful read-only capture

On 2026-11-28, the MTK XFlash Download Agent completed a read at offset `0x0`, length `0x1f580000`, yielding exactly **525,860,864 bytes (501.5 MiB)**. The process exited with code 0 and logged a valid framed DA completion status. Its first 16 MiB matched an earlier independently obtained 16 MiB read.

SHA-256 of local main-area output:

```text
816b3c3aaef008cd4039c68dbb67e1a12127132b6b4caf5c4ced0b161701243e
```

**The binary dump is intentionally not included**. It may contain account information, device credentials, encryption material, and proprietary firmware.

The NAND controller reported:

```text
NAND Pagesize:   0x1000
NAND Blocksize:  0x40000
NAND Sparesize:  0x100
NAND Total size: 0x20000000
NAND Avail:      0x1f580000
NAND ID:         c2dc90a25703000000000000
```

The reported total exceeds the available read range by **`0xaa0000` (10.625 MiB)**. The cause has not been established; it could reflect controller reservations, addressing choices, or other behavior. **Do not infer a physical bad-block list from this difference.**

## What has NOT been backed up or proven

- Whether NAND pages were returned after ECC correction or logical bad-block remapping.
- Spare/OOB contents (256 bytes per 4,096-byte main page).
- Original physical factory bad-block marker locations.
- DA-reserved or inaccessible main-data regions beyond `0x1f580000`.
- Whether both original and replacement NAND chips can be reconstructed from this file.
- Full-image repeatability: only the first 16 MiB has been checked against an independent capture.
- A tested write/restore procedure or a recoverable boot chain.

Even a clean 501.5 MiB main-area read is **not** equivalent to a byte-for-byte raw NAND backup.

## Conservative next steps

1. Preserve the original NAND image **offline and privately**, verify its SHA-256, and store redundant copies.
2. Independently reread the same complete range and compare the whole-file digest, taking care not to overwrite the first dump.
3. Investigate physical page/OOB and bad-block APIs on this exact NAND/DA combination, beginning with read-only validation.
4. Characterize `0x1f580000` versus `0x20000000` addressing without assuming that all logical regions are visible or safely writable.
5. Determine a reliable, validated recovery path **before any persistent flash writes**.
6. Only afterward research persistent root, SSH, and disabling the Alexa services.

## Public reporting and privacy

Avoid committing `*.bin` NAND images, RAM dumps, device-specific logs containing serial numbers or hardware identifiers, extracted credentials, authentication tokens, or Amazon proprietary firmware. Prefer sanitized trace excerpts and hashes.

**Current experimental work used only read-only NAND commands.**
