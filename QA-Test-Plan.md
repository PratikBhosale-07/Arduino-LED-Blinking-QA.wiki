# QA Test Plan

## Scope
Verify LED output behaviour, timing consistency, serial initialization and serial state messages.

## Acceptance criteria
- LED responds to digital output control.
- ON/OFF interval is approximately 1000 ms each.
- Serial Monitor is readable at 9600 baud.
- Serial state text matches physical LED state.
- Behaviour remains consistent across repeated cycles.