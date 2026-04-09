# Embedded Project Handoff Example

*Placeholder — a complete worked example of an embedded firmware handoff package.*

This will demonstrate:
- A STM32-based firmware project using arm-gcc + OpenOCD + CMake
- Complete Snapshot Identity fields
- Toolchain health (arm-gcc, cmake, make, openocd, st-flash)
- Command provenance for `cmake --build`, `openocd -f board/stm32.cfg`, flash command
- Hardware dependency fields (board version, peripheral wiring required for smoke test)
- Gap report with missing JTAG programmer configuration gap
- Minimum validation checklist (build passes, binary size within flash limits, LED blink on hardware)
- Pitfalls section (linker script version mismatch, clock configuration for different board revisions)
- Language context
- Note on `baseline_status: intentionally broken` — the handoff is for debugging a hardware fault
