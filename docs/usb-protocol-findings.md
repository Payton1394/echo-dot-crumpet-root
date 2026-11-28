# USB protocol finding: split versus combined XFlash flow-control ACK

## Method

A Linux usbmon text trace was captured on the Ubuntu host while MTKClient read 128 KiB from NAND through the loaded XFlash DA. The trace was matched by USB bus/device and URB ID to correlate submission and completion events. The observed USB device was `1:075`.

The original read successfully returned the first 65,536 bytes, then stalled. The last successful bulk IN transfer completed with `65536` bytes, beginning `424f4f54 4c4f4144 45522100` (ASCII `BOOTLOADER!\0`).

## Critical USB transactions

Times are usbmon timestamps (microseconds):

| Time | USB direction | Payload / action | Completion |
| --- | --- | --- | --- |
| 15519615 → 15526697 | bulk IN | 65,536-byte data chunk | status 0, length 65,536 |
| 15527070 → 15527153 | bulk OUT | 12-byte flow-control frame `efeeeefe 01000000 04000000` | status 0, length 12 |
| 15527276 → 16527368 | bulk OUT | 4-byte payload `00000000` | status -2, length 0 (~1 s) |
| 16527700 → 17527776 | bulk OUT | retry `00000000` | status -2, length 0 (~1 s) |
| 17527986 → 18528089 | bulk OUT | retry `00000000` | status -2, length 0 (~1 s) |

On Linux, usbmon `-115` on submission means `EINPROGRESS`; `-2` on completion means `ENOENT`, typically cancellation. Critically, the 4-byte payload did **not** complete at the USB layer.

A few `-75` (`EOVERFLOW`) reports appeared elsewhere in the capture; they were not causally associated with the stall.

## Tested workaround

The XFlash implementation built the protocol flow acknowledgment as two writes:

```python
stmp = pack("<III", self.cmd.MAGIC, self.data_type.DT_PROTOCOL_FLOW, 4)
data = pack("<I", 0)
self.usbwrite(stmp)
self.usbwrite(data)
```

The experimentally successful variant combines *the same bytes* in a **single USB bulk OUT transaction**:

```python
packet = pack(
    "<IIII",
    self.cmd.MAGIC,
    self.data_type.DT_PROTOCOL_FLOW,
    4,
    0,
)
if not self.usbwrite(packet):
    raise IOError("Combined acknowledgment failed")
```

This was enabled only for experimental runs (via a local `CRUMPET_COMBINED_ACK=1` patch), and the original source was restored after each run. It should not be generalized to other MTK devices without testing.

The local fork also contained a DA completion-response parser, whose log reported:

```text
DAXFlash - Crumpet: framed DA completion status OK
```

The exact source revision and the minimal reviewed completion-parser patch were not archived alongside this report. Treat the code fragment as evidence of the tested protocol change, **not** as a complete upstream-ready patch.

## Results and limits

After combining the acknowledgment, read-only `mtk.py ro` requests of 128 KiB, 1 MiB, 16 MiB, and `0x1f580000` bytes (501.5 MiB) completed with exit code 0 and expected file sizes. The 501.5 MiB output matched the first 16 MiB of the independently captured 16 MiB image.

This demonstrates a working main-area transfer pathway for **one observed hardware/software combination**. It does not establish whether the DA exposes ECC, raw physical NAND, OOB/spare, factory bad-block markers, or a safe restore procedure.

## Connection timing caveat

The RAM-loaded preloader enumerates as `0e8d:2000` for roughly **2.65 seconds** when not claimed. A sysfs watcher was armed in advance and started MTKClient immediately after detecting this USB ID. Running MTKClient before the patched preloader was available sometimes captured the protected `0e8d:0003` BootROM instead, causing an unrelated authentication/Kamakiri failure.

The exact boot payloads are not included here. Never substitute a guessed payload or flash a preloader to NAND just to reproduce this research.
