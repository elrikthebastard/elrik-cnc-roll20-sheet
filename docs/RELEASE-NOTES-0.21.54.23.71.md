# v0.21.54.23.71 TEST — Dual Class XP

Based on the current Sunday game build, v0.21.54.23.70.

## Changes
- Classes → Class Structure → Dual Class → New Class XP: current XP, +/- adjustment, next threshold and remaining XP.
- The selected new class advances upward at its own XP thresholds when the advancement state is Level 1+.
- Training and level 0 remain CK-controlled. Subtracting XP or correcting a total does not automatically remove class levels.
- Original class XP, total character XP, current and maximum HP are not changed by the new class controls.
- Existing new-class XP does not get inferred or migrated: enter the verified historical amount manually.
- Split awards manually according to the existing Dual Class rule; the general Award XP tool is unchanged.
- Updated built-in Help & Documentation.

## Testing
Run `node tests/dual-class-xp-test.cjs` to check full worker syntax and exercise the dual-class XP worker against the actual Wizard progression table. The tests mock the Roll20 worker API; live Roll20 testing is still required.

Suggested live test: use a duplicate character; enter 2,600 Wizard XP at level 1, add 1 XP, verify level 2, the next threshold (5,201 XP), and unchanged original class XP and current/maximum HP. Confirm Wizard spell slots and class actions refresh. Check training/level 0 and XP corrections.

No Roll20 community repository changes.
