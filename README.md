# PC Random Black-Screen Investigation

A structured record of intermittent black-screen events and unexpected restarts across multiple GPUs and storage devices.

> **Status:** Ongoing. No root cause has been confirmed.

## System specifications

| Component | Details |
|---|---|
| CPU | Intel Core i5-10400F |
| Motherboard | GIGABYTE B460M DS3H AC |
| BIOS | F8c |
| GPU | ASUS Dual RTX 5060 8GB (warranty replacement unit) |
| RAM | 16GB DDR4 (2 x 8GB) |
| PSU | T-Dagger 600W |
| Current SSD | Kingston 256GB |
| Previous SSD | Samsung EVO 500GB (exact model not confirmed) |
| Additional storage | 8TB HDD |
| Operating system | Windows 10 64-bit, build 19045 |
| Monitor | Samsung SyncMaster 2333SW Plus |

## Problem summary

- The display suddenly turns completely black.
- Fans continue spinning.
- The PC sometimes restarts automatically; at other times it remains powered on without recovering the display.
- No “No Signal” message was reported during the incidents.
- It has happened during gaming, browsing, light use, and sometimes shortly after startup.
- It is not consistently associated with high temperature or heavy load.
- At least one incident occurred while in the BIOS interface.

## Important troubleshooting findings

1. The original ASUS Dual RTX 5060 8GB worked normally for several days before the issue began.
2. A test with an NVIDIA GT 710 showed the same problem.
3. The RTX 5060 was replaced under warranty with another unit; the issue continued.
4. Clean NVIDIA driver installations and different driver versions did not resolve it.
5. Changing the monitor refresh rate from 70Hz to 60Hz did not resolve it.
6. Replacing the Samsung EVO 500GB SSD with a Kingston 256GB SSD did not resolve it.
7. A black-screen incident was observed while accessing BIOS.

These results make a single defective RTX 5060 or a Windows-only explanation less likely, but they do **not** identify the faulty component.

## Windows diagnostics reported

The following were reported from Windows diagnostic records and should be checked against the original Event Viewer entries or crash dumps:

- LiveKernelEvent 193
- Kernel-Power, Event ID 41
- BugCheck, Event ID 1001
- VIDEO_TDR_FAILURE, bugcheck 0x00000116
- Referenced modules: nvlddmkm.sys, dxgkrnl.sys, watchdog.sys

These names are clues, not proof that a specific driver or component is the root cause. Kernel-Power Event 41 records an unexpected shutdown/restart; by itself it does not diagnose why it happened.

## Tests still needed

- Test with a known-good, suitable PSU.
- Test each RAM module individually and check memory stability.
- Inspect motherboard and PCIe slot/power connections.
- Review complete crash dumps with WinDbg, if available.
- Record whether the failure occurs with a minimal hardware configuration.

## Investigation log

See [Troubleshooting.md](Troubleshooting.md) for the timeline and [Evidence/README.md](Evidence/README.md) for safe evidence collection.

## Privacy

This repository is private, but avoid uploading serial numbers, account details, email addresses, Windows usernames, product keys, or unredacted diagnostic dumps. Review screenshots before sharing them. Do not upload full memory dumps publicly because they may contain personal data.

## Request for technical input

What would be the most useful next isolation test given that the issue persisted across two RTX 5060 units, a GT 710, two SSDs, and has also occurred in BIOS?
