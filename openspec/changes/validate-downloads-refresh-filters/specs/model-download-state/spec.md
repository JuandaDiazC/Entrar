## ADDED Requirements

### Requirement: Download state must be validated before marking a model installed
The system SHALL validate the local model artifact before reporting a model as already downloaded or installed. If the file is missing, truncated, or otherwise incomplete, the model MUST be treated as not installed.

#### Scenario: Partial download is not treated as installed
- WHEN a model download completes incompletely or the local file is incomplete
- AND the user refreshes installed models
- THEN the model is shown as not installed
- AND the user can start a new pull for that model

#### Scenario: Deleted model is cleared from installed state
- WHEN a downloaded model is removed from disk through the Downloads interface or externally
- AND refresh runs
- THEN the model no longer appears as already downloaded
- AND the app allows another download attempt

### Requirement: Refresh must re-scan downloaded model state
The system SHALL re-evaluate installed and downloaded state for all supported providers when refresh is invoked.

#### Scenario: Refresh updates stale model status
- WHEN the user presses the refresh shortcut
- AND one or more previously downloaded models are no longer present on disk
- THEN the refreshed model list no longer marks those models as installed
- AND the UI reflects the current local state rather than cached state
