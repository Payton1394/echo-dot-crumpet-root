# Echo Dot “Crumpet” — MT8167 NAND Access & Root Research

Experimental research on an Amazon Echo Dot “Crumpet” with MediaTek MT8167/MT8516 hardware.

> **Confirmed 2026-11-28:** Read-only retrieval of the **entire Download Agent-reported available NAND main-data area** (`0x1f580000`, **525,860,864 bytes / 501.5 MiB**) completed successfully. The first **16 MiB** matched an earlier independently captured dump, and the DA reported a successful framed completion status.
>
> **Not yet confirmed:** physical NAND OOB/spare preservation, bad-block mapping, reserved regions, reliable restore, persistent root, SSH, or disabling Alexa. **Do not flash or erase NAND based on this research.**

## Hardware

| Field | DA-reported value |
| --- | --- |
| SoC | MediaTek MT8167 / MT8516 family; code `0x8167` |
| BootROM USB | `0e8d:0003` |
| RAM-loaded preloader USB | `0e8d:2000` |
| NAND | Macronix; ID `c2dc90a25703000000000000` |
| Main NAND page | `0x1000` (4 KiB) |
| Spare/OOB per page | `0x100` (256 B) |
| NAND erase block | `0x40000` (256 KiB) |
| Reported total | `0x20000000` (512 MiB) |
| Reported available | `0x1f580000` (501.5 MiB) |

These are the DA's reported geometry and address limits—not proof of raw physical/OOB access.

## Major findings

1. A custom Kamakiri BootROM stage loads a patched preloader **into RAM**. Its `0e8d:2000` USB enumeration lasts about 2.65 seconds if not claimed, making connection timing critical.
2. Prestarting MTKClient sometimes claims the **original protected BootROM** instead. A host-side watcher that waits for `0e8d:2000` before launching MTKClient successfully avoided that race.
3. Standard split XFlash flow-control ACKs caused reads larger than 64 KiB to stall after exactly `0x10000` bytes. A USB trace showed the 12-byte ACK header completed, but the following separate 4-byte payload failed repeatedly.
4. **Sending the same 16 ACK bytes in one USB write** enabled multi-packet NAND reads. A temporary modification to the local bkerler/mtkclient `xflash_lib.py` was restored following each test.
5. Completed read-only tests at 128 KiB, 1 MiB, 16 MiB, and finally **501.5 MiB**. Each larger capture's verified prefix matched the prior capture. The Download Agent returned a successful final framed completion response.

See [USB transaction evidence](docs/usb-protocol-findings.md) and [backup/recovery limitations](docs/backup-recovery.md).

## Completed read artifacts (hashes only; NAND contents are NOT public)

All reads started at offset `0x0`.

| Length | SHA-256 | Verification |
| --- | --- | --- |
| `0x20000` (128 KiB) | `591ca1a623da798e817bb23f014aeee898b0ed3b2bc2fa30c1f15c4981f903e8` | complete; DA status OK |
| `0x100000` (1 MiB) | `77db7bebdb25df6d1bbcca92145d83ee47ad95936f4f9f04d314f52e47b19da5` | complete; first 128 KiB matched prior capture |
| `0x1000000` (16 MiB) | `fd81f45bb724f0a4f40f0383547959e2a728af5fef1de4886b90387127efcaa8` | complete; first 1 MiB matched prior capture |
| `0x1f580000` (501.5 MiB) | `816b3c3aaef008cd4039c68dbb67e1a12127132b6b4caf5c4ced0b161701243e` | complete; first 16 MiB matched prior capture |

**Clarification:** The 16 MiB script's success message incorrectly claimed that “First 16 MiB matches verified backup”; it compared only the first **1 MiB**. The later 501.5 MiB test did compare its first **16 MiB** with the 16 MiB reference.

## Reproduction status

The working setup used:
- Ubuntu Linux host and Linux `usbmon` diagnostics;
- RAM-only patched preloader boot through a custom Kamakiri launcher;
- a local checkout of [bkerler/mtkclient](https://github.com/bkerler/mtkclient);
- a custom MTK DA loader (`MTK_DA_V5.bin`);
- a temporary patch to XFlash's `DT_PROTOCOL_FLOW` acknowledgement.

Exact source revision, payload provenance, and a reviewed minimal patch are not yet archived. **Do not treat this document as a turnkey flashing/rooting guide.** No copyrighted firmware images, secrets, device serial numbers, or NAND dumps are published.

## Next investigations

- Independently reread and compare the whole 501.5 MiB region, not just a prefix.
- Determine whether the DA maps bad blocks or omits reserved physical blocks.
- Establish how to capture **raw OOB/spare bytes and factory bad-block markers**.
- Inventory NAND partitions and build/test a viable recovery path before any persistent changes.
- Only after backup/recovery is established: research persistent root, SSH, and Alexa disablement.

## Disclaimer

Single-device experimental findings, not a verified universal MT8167 implementation. NAND access is risky. **No persistent NAND writes or erases were issued in the reported tests.**
