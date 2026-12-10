# 2026-12-10-skill-manager-test-skills

Dummy fixtures for Skill Manager self-tests. They are not real skills and are safe to delete.

Each folder under `skills/` is a test fixture named `sm-test-*`. Every fixture responds only to the exact phrase `SM-TEST-TOKEN-REQUEST`, so it cannot fire during real work.

- `skills/sm-test-alpha` also holds `scripts/hello.sh` (executable) and `references/note.md`, to test nested files and the executable bit.
- `skills/sm-test-beta` … `skills/sm-test-zeta` hold only `SKILL.md`.

Commit 3 marker: root README only, for the Skill Manager upgrade-check test (step 3.7).
