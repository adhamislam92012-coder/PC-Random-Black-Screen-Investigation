# Troubleshooting Timeline

This document records observed results. An attempted test is not treated as a confirmed result unless its outcome was reported.

## Timeline

| Step | Test or change | Reported result |
|---|---|---|
| 1 | Original ASUS Dual RTX 5060 8GB | Worked normally for several days, then the issue began |
| 2 | Tested NVIDIA GT 710 | Same black-screen problem |
| 3 | Replaced RTX 5060 under warranty | Same problem with the replacement unit |
| 4 | Clean NVIDIA driver installations and different driver versions | No resolution |
| 5 | Changed monitor refresh rate from 70Hz to 60Hz | Problem continued; a restart occurred at 60Hz |
| 6 | Replaced Samsung EVO 500GB SSD with Kingston 256GB SSD | Problem continued |
| 7 | Used the PC while accessing BIOS | Black-screen incident observed |

## Symptom details

- Complete black display.
- Fans continue spinning.
- Sometimes automatic restart; sometimes the system remains powered on without display recovery.
- No “No Signal” message was reported.
- Occurs during gaming, browsing, light usage, and sometimes soon after startup.
- Not consistently tied to temperature or system load.

## Reported Windows events

The following were reported, but original event records and full dump analysis have not been independently reviewed here:

- LiveKernelEvent 193
- Kernel-Power Event ID 41
- BugCheck Event ID 1001
- VIDEO_TDR_FAILURE (0x00000116)
- References to nvlddmkm.sys, dxgkrnl.sys, and watchdog.sys

A TDR-related bugcheck indicates a graphics timeout/recovery failure was recorded. It does not, on its own, prove that the GPU is defective. Event ID 41 is evidence of an unexpected shutdown, not a root-cause diagnosis.

## Next tests to prioritize

1. **Known-good PSU substitution:** Have a qualified technician test with a known-good, compatible PSU. The current PSU has not yet been ruled out.
2. **RAM isolation:** Test one memory module at a time in the motherboard-recommended slot, then test the other module. Record the exact configuration and result.
3. **Motherboard / PCIe inspection:** Check the PCIe slot, GPU seating, power connectors, and motherboard for visible damage or connection issues. Avoid working inside the PC while it is powered.
4. **Crash dump review:** Preserve relevant minidumps and review them with WinDbg. Redact personal information before sharing any output.
5. **Minimal configuration:** If a technician can do so safely, test with only the essential components connected.

## Evidence discipline

For each new incident, record:
- Date and approximate local time.
- What the PC was doing.
- Whether fans and other lights remained on.
- Whether it restarted by itself or needed a manual restart.
- Whether the incident happened in Windows or BIOS.
- Any corresponding Event Viewer entries or dump filename.

Do not infer a failed component from a single event code or driver filename. Change one variable at a time where practical and record the result.
