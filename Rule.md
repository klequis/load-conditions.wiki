## Load Conditions

- `activeTransactionId` must be set.
- `RuleEdit.RuleEdit` must be set.
- `RuleEdit.RuleEdit.dirty` must be `true` || `false`.

## Outline

- Events
  - `_handleSaveClick`
  - `_handleCancelClick`

- Renders
  - `<RuleId />`
  - `<RuleToolbar />`
  - `<RuleNew />` || `<RuleExisting />` || `<ShowRuleIds />`