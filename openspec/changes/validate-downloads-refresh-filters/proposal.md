## Why

Downloaded model status can become stale when a file is partially downloaded or later deleted outside the app, which causes the UI to report the model as already available and blocks a fresh pull. The refresh action also needs a clear, reliable meaning, and the filter UI is missing a fast way to return to the full model list.

## What Changes

- Validate local model files before treating them as downloaded.
- Reconcile stale download state when a model file is missing or incomplete.
- Make the refresh command re-scan model download state instead of acting as a no-op.
- Add `Ctrl+F` as a reset-all-filters shortcut.
- Show the reset shortcut in the filter popup and help screen.

## Capabilities

### New Capabilities
- `model-download-state`: Track whether a model is actually present and complete on disk, and refresh that state when requested.
- `filter-reset-shortcut`: Reset every active filter at once and expose that action in the TUI help text.

### Modified Capabilities
- None

## Impact

Affected areas include model download tracking, the refresh keybinding flow, and the filter/help UI in the TUI. The change may also affect any code that assumes downloaded status is permanent once observed, because that state now needs to be revalidated against the filesystem.
