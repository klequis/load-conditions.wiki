## Load Conditions

No load conditions

## Outline

- if status === idle || refreshTransactions === true
  - dispatch
    - `transActionFetch`
    - `rulesFetch`
    - `setRefresh(false)`

- *tmp code*t
  - dispatch
    - `activeTransactionIdSet(activeTransactionId)`

- `useRuleEditSet(activeTransactionId)`

- Render
  - `<Transactions />` || `<RuleCreate />`