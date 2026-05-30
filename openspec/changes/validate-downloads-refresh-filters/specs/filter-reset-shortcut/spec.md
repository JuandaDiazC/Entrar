## ADDED Requirements

### Requirement: Ctrl+F resets all filters
The system SHALL provide a `Ctrl+F` shortcut that resets all filter settings to their default state and makes the full model list visible again.

#### Scenario: Reset from the main table
- WHEN the user presses `Ctrl+F` in normal mode
- THEN every active filter is reset to its default state
- AND the model list shows all possible models again
- AND the current filter and search inputs are cleared

#### Scenario: Reset while the filter popup is open
- WHEN the user presses `Ctrl+F` in the filter popup
- THEN the popup's editable fields and toggles are restored to defaults
- AND the filtered model list reflects the unfiltered set

### Requirement: Filter reset shortcut must be discoverable
The system SHALL display `Ctrl+F` reset guidance in both the filter popup and the help screen.

#### Scenario: Filter popup shows reset shortcut
- WHEN the filter popup is rendered
- THEN the shortcut legend includes `Ctrl+F` for resetting all filters

#### Scenario: Help screen shows reset shortcut
- WHEN the help screen is rendered
- THEN the filter help text includes `Ctrl+F` for resetting all filters
