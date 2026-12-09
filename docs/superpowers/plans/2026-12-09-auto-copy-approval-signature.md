# Auto-copy approval signatures for Thepwatana work permits

> **For agentic workers:** execute this plan task-by-task and keep the existing page/API architecture.

## Goal

When a permit has a signature in `การอนุญาตทำงาน (ผู้อนุมัติ)`, render that same approval record automatically in both `การตรวจสอบ ก่อนเริ่มงาน` and `การตรวจสอบ ระหว่างทำงาน` for every permit. Preserve explicit legacy inspection stamps and keep `หลังเสร็จงาน` independent.

## Scope

- Modify only the Thepwatana review and print renderers plus regression tests.
- Do not change Apps Script writes, API payloads, stored schema, permissions, or approval capture.
- Use the approval record's existing name/time/signature as the source of truth.

## Tasks

1. **Write the failing regression contract** in `test/workdone.test.js` for separate approval/before/during/after columns, automatic approval fallback, and preservation of the legacy safety approval path.
   - Run `node test/run.js` and confirm the new contract fails because the current renderer still uses the merged column.

2. **Update the review renderer** in `docs/assets/js/pages/view.js`.
   - Replace the merged inspection column with approval, before, during, after, and note columns.
   - Derive before/during from the completed approval record only when no explicit legacy stamp exists.
   - Keep pending approvals blank or marked pending, and leave after-work editing/self-signing unchanged.
   - Run the focused/full test suite and confirm the feature contract passes.

3. **Update the printable renderer** in `docs/assets/js/pages/print.js` with the same four-column/fallback behavior and run the full suite.

4. **Verify and publish**.
   - Run `git diff --check` and `node test/run.js`.
   - Commit the focused changes and push the feature branch.
   - Merge through the existing GitHub workflow only after the user-authorized publish step, then verify the live Thepwatana print page.

## Verification baseline

The unrelated `track_list` workflow failures from the source project may remain; report them separately. The new renderer regression must pass, syntax and transport checks must remain green, and live output must show the approval signature in both before/during columns.
