## Context

The TUI currently derives installed/downloaded state from provider queries and a download history view, but that state can become stale when a file is partially downloaded or later deleted outside the normal flow. The refresh key already exists, but its user-facing purpose is not obvious if it does not reliably reconcile the current filesystem state. The filter UI also lacks a one-keystroke way to return to the unfiltered model list.

## Goals / Non-Goals

**Goals:**
- Ensure downloaded status only reflects models that are still present and valid.
- Make refresh re-scan and reconcile installed state instead of acting like a cosmetic redraw.
- Add a single shortcut to clear all active filters and expose it in the TUI help surfaces.
- Keep the behavior consistent across normal mode and the filter popup.

**Non-Goals:**
- Redesigning provider implementations or changing download transport protocols.
- Adding checksum-based verification if a provider does not already expose the metadata needed for it.
- Changing the general TUI layout or replacing the current filter system.

## Decisions

- Use refresh as the reconciliation point for download state.
  - The app already has a `refresh_installed()` path that updates provider-installed sets and recomputes model availability. That is the right place to fold in validation so the UI has one authoritative state refresh.
  - Alternative considered: validate only at download completion. Rejected because deletions and external file changes would still leave stale installed state behind.

- Treat uncertain download state as not installed.
  - If a model file is missing, incomplete, or cannot be validated confidently, the UI should clear installed status and allow a new pull.
  - Alternative considered: preserve the old status until a provider confirms deletion. Rejected because stale positive state is the bug being fixed and it blocks recovery.

- Add a shared reset-filters action rather than separate popup-specific behavior.
  - A single reset path should clear search text, popup range fields, multi-select filters, fit/availability/tp filters, and any related saved filter state needed to return to the full model list.
  - Alternative considered: only clear the active field inside the filter popup. Rejected because the user asked to restore all models, not just edit one input.

- Surface `Ctrl+F` in the help text and filter popup instead of introducing a new command mode.
  - This keeps the shortcut discoverable where the user is already thinking about filtering.
  - Alternative considered: put reset behind a menu entry only. Rejected because it would remain hidden in the same way the current behavior is hidden.

## Risks / Trade-offs

- [Provider validation may be approximate] -> Prefer a conservative "not installed" result when validation is uncertain, and let the user re-pull the model.
- [Resetting every filter may surprise users who only wanted to clear one field] -> Keep the shortcut wording explicit: reset all filters.
- [More frequent rescan work may add latency] -> Limit the refresh to local/provider state queries already needed to keep the UI accurate, and avoid blocking the event loop longer than necessary.
- [Provider-specific delete behavior may still vary] -> After any delete flow, always re-run the same refresh/reconciliation path so the UI state converges.

## Migration Plan

No data migration is required. Existing download history can remain on disk; the next refresh or delete reconciliation should clear any stale installed indicators. If a provider cannot validate a file, the user can trigger a fresh download after the state is re-scanned.

## Open Questions

- Should `Ctrl+F` also be accepted outside the filter popup when the user is on the main table, or only while the popup is open?
- Should refresh silently update the current view, or should it show a brief status message that validation was re-run?
- Do any provider-specific installed checks need additional file-completeness metadata beyond path existence?
