# Component Impact Summary (CIS)

| Component / Method | Dependency Type | Ripple Level | How It Was Found | Action |
|---|---|---|---|---|
| TradeRouteInputPanel | Call / Data | Level 0 | Source code inspection | Modify |
| Player.getColonyList() | Call / Data | Level 1 | Find All References | Retest only |
| Colony.getName() | Call / Data | Level 1 | Source code inspection | Retest only |
| Settlement.getName() | Inheritance | Level 2 | Source code inspection | Retest only |
| FreeCol.getLocale() | Configuration / Data | Level 1 | Source code inspection | Retest only |
| addSelectedStops() | Behavioural | Level 2 | Source code inspection and manual testing | Retest only |
| DestinationCellRenderer | Behavioural | Level 2 | Source code inspection and manual testing | Retest only |

## False Positive

ReportTradePanel also uses Player.getColonyList(), but it is used for trade reporting rather than the trade route destination selector. Therefore, it is not directly affected by this change.

## Possible Missing Dependency

The selection and rendering behaviour of the destination selector may depend on the order and IDs of its items. These behaviours should be retested to ensure that selecting a colony and adding it to a trade route still works correctly.