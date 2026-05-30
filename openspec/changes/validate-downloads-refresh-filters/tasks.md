## 1. Download State Validation

- [x] 1.1 Trace the current installed/downloaded status flow in the TUI and provider layer so the validation point is explicit.
- [x] 1.2 Add or extend a reusable validation check that confirms a downloaded model still exists and is complete before it is marked installed.
- [x] 1.3 Update refresh and delete paths so they re-run the validation check and clear stale installed state.
- [x] 1.4 Preserve a recoverable path for partial or deleted models so the user can start a fresh pull after refresh.

## 2. Filter Reset Shortcut

- [x] 2.1 Add a shared reset-filters action that restores every filter field and selection to defaults.
- [x] 2.2 Wire `Ctrl+F` into the normal-mode and filter-popup event handlers so the reset action works from the main table and the popup.
- [x] 2.3 Update the filter popup legend and help screen text to advertise `Ctrl+F` as the reset-all-filters shortcut.

## 3. Verification

- [x] 3.1 Add or update tests covering stale download state, deleted models, and refresh-driven revalidation.
- [x] 3.2 Add or update tests covering `Ctrl+F` clearing all filters and restoring the full model list.
- [x] 3.3 Run the relevant build or test commands to confirm the change compiles and the new behavior is exercised.
